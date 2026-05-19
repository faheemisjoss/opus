# Indexing Strategy

> Firestore composite indexes optimized for the Opus influencer discovery platform.

---

## Index Philosophy

1. **Query-Driven Indexing:** Only create indexes for queries we actually need
2. **Flat Schema Advantage:** Single collection = simpler indexes, no cross-collection queries
3. **Pre-computed Fields:** Use computed fields (`followerTier`, `usernameLower`) to avoid complex query logic
4. **Array Fields:** Use `array-contains` for categories and keywords instead of subcollections

---

## Single-Field Indexes (Automatic)

Firestore automatically creates single-field indexes for all fields. These support:
- Simple equality queries: `where('platform', '==', 'youtube')`
- Simple range queries: `where('followerCount', '>=', 100000)`
- Simple ordering: `orderBy('followerCount', 'desc')`

**Key single-field indexes used:**
| Field | Direction | Use Case |
|-------|-----------|----------|
| `platform` | ASC | Filter by platform |
| `followerCount` | DESC | Sort by popularity |
| `followerTier` | ASC | Filter by tier |
| `isVerified` | ASC | Filter verified creators |
| `isActive` | ASC | Exclude inactive profiles |
| `primaryCategory` | ASC | Filter by main category |
| `country` | ASC | Filter by country |
| `cityLower` | ASC | Filter by city |
| `indexedAt` | DESC | Recently added |
| `updatedAt` | DESC | Recently updated |
| `indexedBy` | ASC | Filter by indexer |

---

## Composite Indexes (Manual)

These must be created manually in Firebase Console or via `firestore.indexes.json`.

### Index 1: Platform + Follower Count (Descending)
**Query Pattern:** "Show me the most popular YouTube creators"

```javascript
db.collection('creators')
  .where('platform', '==', 'youtube')
  .where('isActive', '==', true)
  .orderBy('followerCount', 'desc')
  .limit(50)
```

**Index Definition:**
```
Collection: creators
Fields:
  - platform: ASC
  - isActive: ASC
  - followerCount: DESC
```

---

### Index 2: Platform + Tier + Follower Count
**Query Pattern:** "Show me micro-tier Instagram creators"

```javascript
db.collection('creators')
  .where('platform', '==', 'instagram')
  .where('followerTier', '==', 'micro')
  .where('isActive', '==', true)
  .orderBy('followerCount', 'desc')
```

**Index Definition:**
```
Collection: creators
Fields:
  - platform: ASC
  - followerTier: ASC
  - isActive: ASC
  - followerCount: DESC
```

---

### Index 3: Platform + Category + Follower Count
**Query Pattern:** "Show me TikTok food creators sorted by followers"

```javascript
db.collection('creators')
  .where('platform', '==', 'tiktok')
  .where('categories', 'array-contains', 'food')
  .where('isActive', '==', true)
  .orderBy('followerCount', 'desc')
```

**Index Definition:**
```
Collection: creators
Fields:
  - platform: ASC
  - categories: ARRAY_CONTAINS
  - isActive: ASC
  - followerCount: DESC
```

---

### Index 4: Platform + City + Follower Count
**Query Pattern:** "Show me Instagram creators from Dhaka"

```javascript
db.collection('creators')
  .where('platform', '==', 'instagram')
  .where('cityLower', '==', 'dhaka')
  .where('isActive', '==', true)
  .orderBy('followerCount', 'desc')
```

**Index Definition:**
```
Collection: creators
Fields:
  - platform: ASC
  - cityLower: ASC
  - isActive: ASC
  - followerCount: DESC
```

---

### Index 5: Platform + Verified + Follower Count
**Query Pattern:** "Show me verified YouTube creators"

```javascript
db.collection('creators')
  .where('platform', '==', 'youtube')
  .where('isVerified', '==', true)
  .where('isActive', '==', true)
  .orderBy('followerCount', 'desc')
```

**Index Definition:**
```
Collection: creators
Fields:
  - platform: ASC
  - isVerified: ASC
  - isActive: ASC
  - followerCount: DESC
```

---

### Index 6: Category + Follower Tier + Follower Count (Cross-Platform)
**Query Pattern:** "Show me all micro-tier food creators across all platforms"

```javascript
db.collection('creators')
  .where('categories', 'array-contains', 'food')
  .where('followerTier', '==', 'micro')
  .where('isActive', '==', true)
  .orderBy('followerCount', 'desc')
```

**Index Definition:**
```
Collection: creators
Fields:
  - categories: ARRAY_CONTAINS
  - followerTier: ASC
  - isActive: ASC
  - followerCount: DESC
```

---

### Index 7: Indexed By + Indexed At (My Creators)
**Query Pattern:** "Show me creators I've indexed, most recent first"

```javascript
db.collection('creators')
  .where('indexedBy', '==', userId)
  .orderBy('indexedAt', 'desc')
```

**Index Definition:**
```
Collection: creators
Fields:
  - indexedBy: ASC
  - indexedAt: DESC
```

---

### Index 8: Primary Category + Platform + Follower Count
**Query Pattern:** "Show me all creators whose primary focus is gaming on YouTube"

```javascript
db.collection('creators')
  .where('primaryCategory', '==', 'gaming')
  .where('platform', '==', 'youtube')
  .where('isActive', '==', true)
  .orderBy('followerCount', 'desc')
```

**Index Definition:**
```
Collection: creators
Fields:
  - primaryCategory: ASC
  - platform: ASC
  - isActive: ASC
  - followerCount: DESC
```

---

### Index 9: Follower Range Query (Cross-Platform)
**Query Pattern:** "Show me all creators with 50K-100K followers"

```javascript
db.collection('creators')
  .where('followerCount', '>=', 50000)
  .where('followerCount', '<=', 100000)
  .where('isActive', '==', true)
  .orderBy('followerCount', 'desc')
```

**Index Definition:**
```
Collection: creators
Fields:
  - isActive: ASC
  - followerCount: DESC
```

---

### Index 10: Keyword Search + Platform
**Query Pattern:** "Search for creators with keyword 'rafsan' on YouTube"

```javascript
db.collection('creators')
  .where('platform', '==', 'youtube')
  .where('searchKeywords', 'array-contains', 'rafsan')
  .where('isActive', '==', true)
  .orderBy('followerCount', 'desc')
```

**Index Definition:**
```
Collection: creators
Fields:
  - platform: ASC
  - searchKeywords: ARRAY_CONTAINS
  - isActive: ASC
  - followerCount: DESC
```

---

## firestore.indexes.json

```json
{
  "indexes": [
    {
      "collectionGroup": "creators",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "platform", "order": "ASCENDING" },
        { "fieldPath": "isActive", "order": "ASCENDING" },
        { "fieldPath": "followerCount", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "creators",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "platform", "order": "ASCENDING" },
        { "fieldPath": "followerTier", "order": "ASCENDING" },
        { "fieldPath": "isActive", "order": "ASCENDING" },
        { "fieldPath": "followerCount", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "creators",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "platform", "order": "ASCENDING" },
        { "fieldPath": "categories", "arrayConfig": "CONTAINS" },
        { "fieldPath": "isActive", "order": "ASCENDING" },
        { "fieldPath": "followerCount", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "creators",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "platform", "order": "ASCENDING" },
        { "fieldPath": "cityLower", "order": "ASCENDING" },
        { "fieldPath": "isActive", "order": "ASCENDING" },
        { "fieldPath": "followerCount", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "creators",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "platform", "order": "ASCENDING" },
        { "fieldPath": "isVerified", "order": "ASCENDING" },
        { "fieldPath": "isActive", "order": "ASCENDING" },
        { "fieldPath": "followerCount", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "creators",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "categories", "arrayConfig": "CONTAINS" },
        { "fieldPath": "followerTier", "order": "ASCENDING" },
        { "fieldPath": "isActive", "order": "ASCENDING" },
        { "fieldPath": "followerCount", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "creators",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "indexedBy", "order": "ASCENDING" },
        { "fieldPath": "indexedAt", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "creators",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "primaryCategory", "order": "ASCENDING" },
        { "fieldPath": "platform", "order": "ASCENDING" },
        { "fieldPath": "isActive", "order": "ASCENDING" },
        { "fieldPath": "followerCount", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "creators",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "isActive", "order": "ASCENDING" },
        { "fieldPath": "followerCount", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "creators",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "platform", "order": "ASCENDING" },
        { "fieldPath": "searchKeywords", "arrayConfig": "CONTAINS" },
        { "fieldPath": "isActive", "order": "ASCENDING" },
        { "fieldPath": "followerCount", "order": "DESCENDING" }
      ]
    }
  ],
  "fieldOverrides": []
}
```

---

## Index Deployment

### Via Firebase CLI

```bash
# Deploy indexes
firebase deploy --only firestore:indexes

# View current indexes
firebase firestore:indexes
```

### Via Firebase Console

1. Go to Firebase Console → Firestore Database → Indexes
2. Click "Add Index"
3. Select collection: `creators`
4. Add fields in order as specified above
5. Click "Create Index"

---

## Index Limitations & Considerations

### Firestore Limits
- Max 200 composite indexes per database
- Max 100 single-field index exemptions
- Index build time: minutes to hours depending on data size

### Query Limitations
- Only one `array-contains` or `array-contains-any` per query
- Only one inequality (`<`, `<=`, `>`, `>=`, `!=`) field per query
- Range queries on multiple fields require careful index planning

### Cost Considerations
- Each index increases storage costs
- More indexes = slower write operations
- Only create indexes for queries you actually use

---

## Monitoring Index Usage

```javascript
// In Firebase Console, check:
// 1. Firestore → Indexes → Status (should show "Enabled")
// 2. Firestore → Usage → Index read operations
// 3. Query Profiler for slow queries

// If a query needs an index, Firestore returns an error with a link
// to create the required index automatically
```

---

## Future Index Considerations

As the platform grows, consider:

1. **Engagement Rate Index:** For sorting by engagement
2. **Language + Platform Index:** For language-specific searches
3. **Date Range Indexes:** For "creators joined this year" queries
4. **Composite City + Category:** For hyper-local niche searches
