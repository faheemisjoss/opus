# Sample Queries

> Firestore query patterns for the Opus influencer discovery platform demonstrating GROUP BY and UNION-style aggregations on the flat schema.

---

## Table of Contents

1. [Basic Queries](#basic-queries)
2. [Platform-Specific Queries](#platform-specific-queries)
3. [UNION-Style Cross-Platform Queries](#union-style-cross-platform-queries)
4. [GROUP BY-Style Aggregation Queries](#group-by-style-aggregation-queries)
5. [Search & Filter Combinations](#search--filter-combinations)
6. [Pagination Patterns](#pagination-patterns)
7. [Real-World Dashboard Queries](#real-world-dashboard-queries)

---

## Basic Queries

### Get a Single Creator by ID

```javascript
import { doc, getDoc } from 'firebase/firestore';

async function getCreatorById(creatorId) {
  // creatorId format: "youtube_UCxxxx" or "instagram_123456"
  const docRef = doc(db, 'creators', creatorId);
  const docSnap = await getDoc(docRef);
  
  if (docSnap.exists()) {
    return { id: docSnap.id, ...docSnap.data() };
  }
  return null;
}

// Usage
const creator = await getCreatorById('youtube_UCq4cMKKbGpMc5i6MJKbCAlQ');
```

### Get All Active Creators

```javascript
import { collection, query, where, getDocs } from 'firebase/firestore';

async function getAllActiveCreators() {
  const q = query(
    collection(db, 'creators'),
    where('isActive', '==', true)
  );
  
  const snapshot = await getDocs(q);
  return snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
}
```

### Get Top Creators by Follower Count

```javascript
import { collection, query, where, orderBy, limit, getDocs } from 'firebase/firestore';

async function getTopCreators(limitCount = 50) {
  const q = query(
    collection(db, 'creators'),
    where('isActive', '==', true),
    orderBy('followerCount', 'desc'),
    limit(limitCount)
  );
  
  const snapshot = await getDocs(q);
  return snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
}
```

---

## Platform-Specific Queries

### Get All YouTube Creators

```javascript
async function getYouTubeCreators() {
  const q = query(
    collection(db, 'creators'),
    where('platform', '==', 'youtube'),
    where('isActive', '==', true),
    orderBy('followerCount', 'desc')
  );
  
  const snapshot = await getDocs(q);
  return snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
}
```

### Get Instagram Creators by Tier

```javascript
async function getInstagramCreatorsByTier(tier) {
  // tier: 'nano', 'micro', 'mid', 'macro', 'mega'
  const q = query(
    collection(db, 'creators'),
    where('platform', '==', 'instagram'),
    where('followerTier', '==', tier),
    where('isActive', '==', true),
    orderBy('followerCount', 'desc')
  );
  
  const snapshot = await getDocs(q);
  return snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
}

// Usage
const microInfluencers = await getInstagramCreatorsByTier('micro');
```

### Get Verified TikTok Creators

```javascript
async function getVerifiedTikTokCreators() {
  const q = query(
    collection(db, 'creators'),
    where('platform', '==', 'tiktok'),
    where('isVerified', '==', true),
    where('isActive', '==', true),
    orderBy('followerCount', 'desc')
  );
  
  const snapshot = await getDocs(q);
  return snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
}
```

---

## UNION-Style Cross-Platform Queries

Since Firestore doesn't support SQL-style UNION, we implement UNION patterns by:
1. Running separate queries per platform
2. Merging results client-side
3. Re-sorting the combined results

### UNION: Top Creators Across All Platforms

```javascript
async function getTopCreatorsAllPlatforms(limitPerPlatform = 20) {
  const platforms = ['youtube', 'instagram', 'tiktok'];
  
  // Run queries in parallel (simulating UNION ALL)
  const queries = platforms.map(platform => 
    query(
      collection(db, 'creators'),
      where('platform', '==', platform),
      where('isActive', '==', true),
      orderBy('followerCount', 'desc'),
      limit(limitPerPlatform)
    )
  );
  
  const snapshots = await Promise.all(queries.map(q => getDocs(q)));
  
  // Merge results (UNION ALL behavior)
  const allCreators = snapshots.flatMap(snapshot => 
    snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }))
  );
  
  // Re-sort combined results by follower count
  allCreators.sort((a, b) => b.followerCount - a.followerCount);
  
  return allCreators;
}
```

### UNION: Food Creators Across Platforms

```javascript
async function getFoodCreatorsAllPlatforms() {
  const platforms = ['youtube', 'instagram', 'tiktok'];
  
  const queries = platforms.map(platform => 
    query(
      collection(db, 'creators'),
      where('platform', '==', platform),
      where('categories', 'array-contains', 'food'),
      where('isActive', '==', true),
      orderBy('followerCount', 'desc'),
      limit(50)
    )
  );
  
  const snapshots = await Promise.all(queries.map(q => getDocs(q)));
  
  const allCreators = snapshots.flatMap(snapshot => 
    snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }))
  );
  
  // Sort by follower count descending
  allCreators.sort((a, b) => b.followerCount - a.followerCount);
  
  return allCreators;
}
```

### UNION: Dhaka Creators Across Platforms

```javascript
async function getDhakaCreatorsAllPlatforms() {
  const platforms = ['youtube', 'instagram', 'tiktok'];
  
  const queries = platforms.map(platform => 
    query(
      collection(db, 'creators'),
      where('platform', '==', platform),
      where('cityLower', '==', 'dhaka'),
      where('isActive', '==', true),
      orderBy('followerCount', 'desc'),
      limit(100)
    )
  );
  
  const snapshots = await Promise.all(queries.map(q => getDocs(q)));
  
  const allCreators = snapshots.flatMap(snapshot => 
    snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }))
  );
  
  allCreators.sort((a, b) => b.followerCount - a.followerCount);
  
  return allCreators;
}
```

---

## GROUP BY-Style Aggregation Queries

Firestore doesn't have native GROUP BY. We implement it by:
1. Fetching data with appropriate filters
2. Grouping client-side using JavaScript
3. Computing aggregates per group

### GROUP BY Platform: Count Creators

```javascript
async function countCreatorsByPlatform() {
  const platforms = ['youtube', 'instagram', 'tiktok'];
  const counts = {};
  
  // Use count() aggregation for efficiency (Firestore v9.9+)
  for (const platform of platforms) {
    const q = query(
      collection(db, 'creators'),
      where('platform', '==', platform),
      where('isActive', '==', true)
    );
    
    const countSnapshot = await getCountFromServer(q);
    counts[platform] = countSnapshot.data().count;
  }
  
  return counts;
  // Returns: { youtube: 150, instagram: 230, tiktok: 89 }
}
```

### GROUP BY Tier: Distribution Analysis

```javascript
async function getFollowerTierDistribution(platform = null) {
  const tiers = ['nano', 'micro', 'mid', 'macro', 'mega'];
  const distribution = {};
  
  for (const tier of tiers) {
    let q;
    if (platform) {
      q = query(
        collection(db, 'creators'),
        where('platform', '==', platform),
        where('followerTier', '==', tier),
        where('isActive', '==', true)
      );
    } else {
      q = query(
        collection(db, 'creators'),
        where('followerTier', '==', tier),
        where('isActive', '==', true)
      );
    }
    
    const countSnapshot = await getCountFromServer(q);
    distribution[tier] = countSnapshot.data().count;
  }
  
  return distribution;
  // Returns: { nano: 45, micro: 120, mid: 80, macro: 25, mega: 12 }
}
```

### GROUP BY Category: Popular Niches

```javascript
async function getCreatorCountByCategory() {
  const categories = [
    'food', 'travel', 'lifestyle', 'fashion', 'beauty',
    'tech', 'gaming', 'education', 'entertainment', 'comedy',
    'sports', 'fitness', 'music'
  ];
  
  const categoryCounts = {};
  
  for (const category of categories) {
    const q = query(
      collection(db, 'creators'),
      where('categories', 'array-contains', category),
      where('isActive', '==', true)
    );
    
    const countSnapshot = await getCountFromServer(q);
    categoryCounts[category] = countSnapshot.data().count;
  }
  
  // Sort by count descending
  const sorted = Object.entries(categoryCounts)
    .sort(([,a], [,b]) => b - a)
    .reduce((obj, [key, val]) => ({ ...obj, [key]: val }), {});
  
  return sorted;
  // Returns: { food: 89, lifestyle: 76, entertainment: 65, ... }
}
```

### GROUP BY Platform + Tier: Cross-Tabulation

```javascript
async function getPlatformTierMatrix() {
  const platforms = ['youtube', 'instagram', 'tiktok'];
  const tiers = ['nano', 'micro', 'mid', 'macro', 'mega'];
  
  const matrix = {};
  
  for (const platform of platforms) {
    matrix[platform] = {};
    
    for (const tier of tiers) {
      const q = query(
        collection(db, 'creators'),
        where('platform', '==', platform),
        where('followerTier', '==', tier),
        where('isActive', '==', true)
      );
      
      const countSnapshot = await getCountFromServer(q);
      matrix[platform][tier] = countSnapshot.data().count;
    }
  }
  
  return matrix;
  /* Returns:
  {
    youtube: { nano: 20, micro: 45, mid: 30, macro: 10, mega: 5 },
    instagram: { nano: 35, micro: 80, mid: 55, macro: 15, mega: 8 },
    tiktok: { nano: 15, micro: 40, mid: 20, macro: 5, mega: 2 }
  }
  */
}
```

### GROUP BY City: Geographic Distribution

```javascript
async function getCreatorsByCity(platform = null) {
  // First, get all unique cities
  let q;
  if (platform) {
    q = query(
      collection(db, 'creators'),
      where('platform', '==', platform),
      where('isActive', '==', true)
    );
  } else {
    q = query(
      collection(db, 'creators'),
      where('isActive', '==', true)
    );
  }
  
  const snapshot = await getDocs(q);
  
  // Group by city client-side
  const cityGroups = {};
  
  snapshot.docs.forEach(doc => {
    const data = doc.data();
    const city = data.city || 'Unknown';
    
    if (!cityGroups[city]) {
      cityGroups[city] = {
        count: 0,
        totalFollowers: 0,
        creators: []
      };
    }
    
    cityGroups[city].count++;
    cityGroups[city].totalFollowers += data.followerCount;
    cityGroups[city].creators.push({ id: doc.id, ...data });
  });
  
  // Calculate averages
  Object.keys(cityGroups).forEach(city => {
    cityGroups[city].avgFollowers = Math.round(
      cityGroups[city].totalFollowers / cityGroups[city].count
    );
  });
  
  return cityGroups;
}
```

---

## Search & Filter Combinations

### Keyword Search

```javascript
async function searchCreatorsByKeyword(keyword, platform = null) {
  const keywordLower = keyword.toLowerCase();
  
  let q;
  if (platform) {
    q = query(
      collection(db, 'creators'),
      where('platform', '==', platform),
      where('searchKeywords', 'array-contains', keywordLower),
      where('isActive', '==', true),
      orderBy('followerCount', 'desc'),
      limit(50)
    );
  } else {
    // Cross-platform search using UNION pattern
    const platforms = ['youtube', 'instagram', 'tiktok'];
    const queries = platforms.map(p => 
      query(
        collection(db, 'creators'),
        where('platform', '==', p),
        where('searchKeywords', 'array-contains', keywordLower),
        where('isActive', '==', true),
        orderBy('followerCount', 'desc'),
        limit(20)
      )
    );
    
    const snapshots = await Promise.all(queries.map(q => getDocs(q)));
    const allCreators = snapshots.flatMap(snapshot => 
      snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }))
    );
    
    allCreators.sort((a, b) => b.followerCount - a.followerCount);
    return allCreators;
  }
  
  const snapshot = await getDocs(q);
  return snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
}

// Usage
const rafsanResults = await searchCreatorsByKeyword('rafsan');
const foodYoutubers = await searchCreatorsByKeyword('food', 'youtube');
```

### Multi-Filter Search

```javascript
async function advancedSearch({
  platform = null,
  category = null,
  tier = null,
  city = null,
  verified = null,
  minFollowers = null,
  maxFollowers = null,
  sortBy = 'followerCount',
  sortOrder = 'desc',
  limitCount = 50
}) {
  // Build query constraints dynamically
  const constraints = [where('isActive', '==', true)];
  
  if (platform) {
    constraints.push(where('platform', '==', platform));
  }
  
  if (category) {
    constraints.push(where('categories', 'array-contains', category));
  }
  
  if (tier) {
    constraints.push(where('followerTier', '==', tier));
  }
  
  if (city) {
    constraints.push(where('cityLower', '==', city.toLowerCase()));
  }
  
  if (verified !== null) {
    constraints.push(where('isVerified', '==', verified));
  }
  
  // Note: Firestore only allows one inequality filter per query
  // If both min and max are provided, filter one client-side
  if (minFollowers !== null && maxFollowers === null) {
    constraints.push(where('followerCount', '>=', minFollowers));
  } else if (maxFollowers !== null && minFollowers === null) {
    constraints.push(where('followerCount', '<=', maxFollowers));
  }
  
  // Add ordering and limit
  constraints.push(orderBy(sortBy, sortOrder));
  constraints.push(limit(limitCount));
  
  const q = query(collection(db, 'creators'), ...constraints);
  const snapshot = await getDocs(q);
  
  let results = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
  
  // Client-side filtering for range queries
  if (minFollowers !== null && maxFollowers !== null) {
    results = results.filter(c => 
      c.followerCount >= minFollowers && c.followerCount <= maxFollowers
    );
  }
  
  return results;
}

// Usage examples
const microFoodYoutubers = await advancedSearch({
  platform: 'youtube',
  category: 'food',
  tier: 'micro'
});

const dhakaVerifiedCreators = await advancedSearch({
  city: 'dhaka',
  verified: true,
  minFollowers: 100000
});
```

---

## Pagination Patterns

### Cursor-Based Pagination

```javascript
async function getCreatorsPaginated(pageSize = 20, lastDoc = null) {
  let q;
  
  if (lastDoc) {
    q = query(
      collection(db, 'creators'),
      where('isActive', '==', true),
      orderBy('followerCount', 'desc'),
      startAfter(lastDoc),
      limit(pageSize)
    );
  } else {
    q = query(
      collection(db, 'creators'),
      where('isActive', '==', true),
      orderBy('followerCount', 'desc'),
      limit(pageSize)
    );
  }
  
  const snapshot = await getDocs(q);
  const creators = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
  
  // Get the last document for next page cursor
  const lastVisible = snapshot.docs[snapshot.docs.length - 1];
  
  return {
    creators,
    lastDoc: lastVisible,
    hasMore: snapshot.docs.length === pageSize
  };
}

// Usage
let page1 = await getCreatorsPaginated(20);
let page2 = await getCreatorsPaginated(20, page1.lastDoc);
let page3 = await getCreatorsPaginated(20, page2.lastDoc);
```

### Platform-Filtered Pagination

```javascript
async function getCreatorsByPlatformPaginated(platform, pageSize = 20, lastDoc = null) {
  let q;
  
  const baseConstraints = [
    where('platform', '==', platform),
    where('isActive', '==', true),
    orderBy('followerCount', 'desc')
  ];
  
  if (lastDoc) {
    q = query(
      collection(db, 'creators'),
      ...baseConstraints,
      startAfter(lastDoc),
      limit(pageSize)
    );
  } else {
    q = query(
      collection(db, 'creators'),
      ...baseConstraints,
      limit(pageSize)
    );
  }
  
  const snapshot = await getDocs(q);
  const creators = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
  const lastVisible = snapshot.docs[snapshot.docs.length - 1];
  
  return {
    creators,
    lastDoc: lastVisible,
    hasMore: snapshot.docs.length === pageSize
  };
}
```

---

## Real-World Dashboard Queries

### Dashboard Stats: Overview Metrics

```javascript
async function getDashboardStats() {
  const platforms = ['youtube', 'instagram', 'tiktok'];
  const tiers = ['nano', 'micro', 'mid', 'macro', 'mega'];
  
  // Total counts by platform
  const platformCounts = {};
  for (const platform of platforms) {
    const q = query(
      collection(db, 'creators'),
      where('platform', '==', platform),
      where('isActive', '==', true)
    );
    const countSnap = await getCountFromServer(q);
    platformCounts[platform] = countSnap.data().count;
  }
  
  // Total count
  const totalCount = Object.values(platformCounts).reduce((a, b) => a + b, 0);
  
  // Verified count
  const verifiedQuery = query(
    collection(db, 'creators'),
    where('isVerified', '==', true),
    where('isActive', '==', true)
  );
  const verifiedSnap = await getCountFromServer(verifiedQuery);
  const verifiedCount = verifiedSnap.data().count;
  
  // Recently indexed (last 7 days)
  const weekAgo = new Date();
  weekAgo.setDate(weekAgo.getDate() - 7);
  
  const recentQuery = query(
    collection(db, 'creators'),
    where('indexedAt', '>=', weekAgo),
    where('isActive', '==', true)
  );
  const recentSnap = await getCountFromServer(recentQuery);
  const recentlyIndexed = recentSnap.data().count;
  
  return {
    totalCreators: totalCount,
    byPlatform: platformCounts,
    verifiedCreators: verifiedCount,
    indexedThisWeek: recentlyIndexed
  };
}
```

### Discover Page: Featured Creators

```javascript
async function getFeaturedCreators() {
  // Get top verified creators from each platform
  const platforms = ['youtube', 'instagram', 'tiktok'];
  const featured = {};
  
  for (const platform of platforms) {
    const q = query(
      collection(db, 'creators'),
      where('platform', '==', platform),
      where('isVerified', '==', true),
      where('isActive', '==', true),
      orderBy('followerCount', 'desc'),
      limit(5)
    );
    
    const snapshot = await getDocs(q);
    featured[platform] = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
  }
  
  return featured;
}
```

### My Indexed Creators

```javascript
async function getMyIndexedCreators(userId, pageSize = 20, lastDoc = null) {
  let q;
  
  const baseConstraints = [
    where('indexedBy', '==', userId),
    orderBy('indexedAt', 'desc')
  ];
  
  if (lastDoc) {
    q = query(
      collection(db, 'creators'),
      ...baseConstraints,
      startAfter(lastDoc),
      limit(pageSize)
    );
  } else {
    q = query(
      collection(db, 'creators'),
      ...baseConstraints,
      limit(pageSize)
    );
  }
  
  const snapshot = await getDocs(q);
  const creators = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
  const lastVisible = snapshot.docs[snapshot.docs.length - 1];
  
  return {
    creators,
    lastDoc: lastVisible,
    hasMore: snapshot.docs.length === pageSize
  };
}
```

### Category Leaderboards

```javascript
async function getCategoryLeaderboard(category, limitCount = 10) {
  const platforms = ['youtube', 'instagram', 'tiktok'];
  const leaderboard = {};
  
  for (const platform of platforms) {
    const q = query(
      collection(db, 'creators'),
      where('platform', '==', platform),
      where('primaryCategory', '==', category),
      where('isActive', '==', true),
      orderBy('followerCount', 'desc'),
      limit(limitCount)
    );
    
    const snapshot = await getDocs(q);
    leaderboard[platform] = snapshot.docs.map((doc, index) => ({
      rank: index + 1,
      id: doc.id,
      ...doc.data()
    }));
  }
  
  return leaderboard;
}

// Usage
const foodLeaderboard = await getCategoryLeaderboard('food');
```

---

## Query Utility Functions

### Complete Query Builder

```javascript
// Reusable query builder for the frontend

class CreatorQueryBuilder {
  constructor(db) {
    this.db = db;
    this.constraints = [where('isActive', '==', true)];
    this.orderField = 'followerCount';
    this.orderDirection = 'desc';
    this.pageSize = 20;
    this.cursor = null;
  }
  
  platform(platform) {
    if (platform) {
      this.constraints.push(where('platform', '==', platform));
    }
    return this;
  }
  
  tier(tier) {
    if (tier) {
      this.constraints.push(where('followerTier', '==', tier));
    }
    return this;
  }
  
  category(category) {
    if (category) {
      this.constraints.push(where('categories', 'array-contains', category));
    }
    return this;
  }
  
  city(city) {
    if (city) {
      this.constraints.push(where('cityLower', '==', city.toLowerCase()));
    }
    return this;
  }
  
  verified(isVerified = true) {
    this.constraints.push(where('isVerified', '==', isVerified));
    return this;
  }
  
  keyword(keyword) {
    if (keyword) {
      this.constraints.push(where('searchKeywords', 'array-contains', keyword.toLowerCase()));
    }
    return this;
  }
  
  minFollowers(count) {
    if (count) {
      this.constraints.push(where('followerCount', '>=', count));
    }
    return this;
  }
  
  orderBy(field, direction = 'desc') {
    this.orderField = field;
    this.orderDirection = direction;
    return this;
  }
  
  limit(size) {
    this.pageSize = size;
    return this;
  }
  
  startAfter(lastDoc) {
    this.cursor = lastDoc;
    return this;
  }
  
  async execute() {
    const queryConstraints = [
      ...this.constraints,
      orderBy(this.orderField, this.orderDirection),
      limit(this.pageSize)
    ];
    
    if (this.cursor) {
      queryConstraints.push(startAfter(this.cursor));
    }
    
    const q = query(collection(this.db, 'creators'), ...queryConstraints);
    const snapshot = await getDocs(q);
    
    const creators = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
    const lastVisible = snapshot.docs[snapshot.docs.length - 1];
    
    return {
      creators,
      lastDoc: lastVisible,
      hasMore: snapshot.docs.length === this.pageSize
    };
  }
}

// Usage
const builder = new CreatorQueryBuilder(db);
const results = await builder
  .platform('instagram')
  .category('food')
  .tier('micro')
  .city('dhaka')
  .verified()
  .orderBy('followerCount', 'desc')
  .limit(20)
  .execute();
```

---

## Performance Tips

1. **Use Composite Indexes:** Ensure all multi-field queries have corresponding indexes
2. **Limit Results:** Always use `limit()` to prevent fetching too much data
3. **Use Counts Wisely:** `getCountFromServer()` is cheaper than fetching documents just to count
4. **Parallel Queries:** Use `Promise.all()` for independent queries
5. **Cache Results:** Implement client-side caching for frequently accessed data
6. **Avoid Over-Fetching:** Only select fields you need using field masks (future Firestore feature)
