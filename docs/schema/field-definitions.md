# Field Definitions & Data Types

> Complete reference for all fields in the `creators` collection with validation rules and business logic.

---

## Data Type Reference

| Type | Firestore Type | Description |
|------|----------------|-------------|
| `string` | `string` | UTF-8 text, max 1MB |
| `integer` | `number` | 64-bit signed integer |
| `number` | `number` | 64-bit IEEE 754 floating point |
| `boolean` | `boolean` | `true` or `false` |
| `timestamp` | `timestamp` | Firestore Timestamp object |
| `string[]` | `array` | Array of strings |
| `null` | `null` | Explicit null value |

---

## Field Definitions by Category

### 1. Identifier Fields

#### `id`
- **Type:** `string`
- **Required:** Yes
- **Format:** `{platform}_{platformUserId}`
- **Indexed:** Primary key (automatic)
- **Validation:** Must match pattern `^(youtube|instagram|tiktok)_[a-zA-Z0-9_-]+$`
- **Example:** `youtube_UCq4cMKKbGpMc5i6MJKbCAlQ`
- **Notes:** This is the Firestore document ID. Ensures uniqueness per platform+user combination.

#### `platform`
- **Type:** `string` (enum)
- **Required:** Yes
- **Allowed Values:** `youtube`, `instagram`, `tiktok`
- **Indexed:** Yes (single-field, ascending)
- **Validation:** Must be one of the three allowed values
- **Notes:** Primary discriminator for UNION-style queries and platform filtering.

#### `platformUserId`
- **Type:** `string`
- **Required:** Yes
- **Indexed:** Yes (composite with `platform`)
- **Validation:** Non-empty string, platform-specific format
- **Platform Formats:**
  - YouTube: Channel ID starting with `UC` (24 chars)
  - Instagram: Numeric user ID (up to 20 digits)
  - TikTok: Numeric user ID (up to 20 digits)

---

### 2. Profile Fields

#### `username`
- **Type:** `string`
- **Required:** Yes
- **Max Length:** 100 characters
- **Validation:** Alphanumeric, underscores, periods allowed. No @ prefix.
- **Example:** `rafsan_the_chotobhai`

#### `usernameLower`
- **Type:** `string`
- **Required:** Yes
- **Indexed:** Yes (for case-insensitive search)
- **Derived From:** `username.toLowerCase()`
- **Notes:** Always compute this at write time, never query-time.

#### `displayName`
- **Type:** `string`
- **Required:** Yes
- **Max Length:** 200 characters
- **Validation:** Non-empty, trimmed whitespace
- **Example:** `Rafsan The Chotobhai`

#### `displayNameLower`
- **Type:** `string`
- **Required:** Yes
- **Indexed:** Yes (for case-insensitive search)
- **Derived From:** `displayName.toLowerCase()`

#### `bio`
- **Type:** `string | null`
- **Required:** No
- **Max Length:** 2000 characters
- **Default:** `null`
- **Notes:** Truncate at scrape time if longer. May contain emojis and special characters.

#### `profileImageUrl`
- **Type:** `string | null`
- **Required:** No
- **Validation:** Valid HTTPS URL or null
- **Notes:** May expire. Consider caching strategy in future phases.

#### `profileUrl`
- **Type:** `string`
- **Required:** Yes
- **Validation:** Valid HTTPS URL matching platform domain
- **Platform Patterns:**
  - YouTube: `https://www.youtube.com/channel/{id}` or `https://www.youtube.com/@{handle}`
  - Instagram: `https://www.instagram.com/{username}`
  - TikTok: `https://www.tiktok.com/@{username}`

#### `isVerified`
- **Type:** `boolean`
- **Required:** No
- **Default:** `false`
- **Indexed:** Yes (for filtering verified creators)
- **Notes:** Platform verification badge status (blue checkmark equivalent).

#### `isActive`
- **Type:** `boolean`
- **Required:** Yes
- **Default:** `true`
- **Indexed:** Yes (to exclude deactivated/deleted profiles)
- **Notes:** Set to `false` if scrape returns 404 or account suspended.

---

### 3. Engagement Metrics

#### `followerCount`
- **Type:** `integer`
- **Required:** Yes
- **Minimum:** 0
- **Indexed:** Yes (descending, for sorting by popularity)
- **Notes:** 
  - YouTube: subscriber count
  - Instagram: follower count
  - TikTok: follower count

#### `followingCount`
- **Type:** `integer | null`
- **Required:** No
- **Minimum:** 0
- **Default:** `null`
- **Notes:** Not available on YouTube. Set to null for YouTube creators.

#### `postCount`
- **Type:** `integer | null`
- **Required:** No
- **Minimum:** 0
- **Notes:**
  - YouTube: video count
  - Instagram: post count (may be hidden)
  - TikTok: video count

#### `totalViews`
- **Type:** `integer | null`
- **Required:** No
- **Minimum:** 0
- **Notes:** 
  - YouTube: total channel views
  - TikTok: may not be directly available
  - Instagram: null (not publicly exposed)

#### `totalLikes`
- **Type:** `integer | null`
- **Required:** No
- **Minimum:** 0
- **Notes:** Primarily for TikTok (heart count). Null for other platforms.

#### `averageViews`
- **Type:** `number | null`
- **Required:** No
- **Minimum:** 0
- **Precision:** 2 decimal places
- **Computed:** `totalViews / postCount` (calculated at scrape time)
- **Notes:** Provides quick insight without needing post-level data.

#### `engagementRate`
- **Type:** `number | null`
- **Required:** No
- **Range:** 0.00 - 100.00
- **Precision:** 2 decimal places
- **Notes:** Estimated engagement rate. Calculation varies by platform. Store as percentage (e.g., 4.5 means 4.5%).

---

### 4. Follower Tier

#### `followerTier`
- **Type:** `string` (enum)
- **Required:** Yes
- **Allowed Values:** `nano`, `micro`, `mid`, `macro`, `mega`
- **Indexed:** Yes (for tier-based filtering)
- **Computed From:** `followerCount`

**Tier Calculation Logic:**

```javascript
function calculateFollowerTier(followerCount) {
  if (followerCount < 10000) return 'nano';
  if (followerCount < 50000) return 'micro';
  if (followerCount < 500000) return 'mid';
  if (followerCount < 1000000) return 'macro';
  return 'mega';
}
```

**Tier Ranges:**
| Tier | Min Followers | Max Followers | Typical Use Case |
|------|--------------|---------------|------------------|
| `nano` | 0 | 9,999 | Hyper-local campaigns, niche products |
| `micro` | 10,000 | 49,999 | SME campaigns, authentic engagement |
| `mid` | 50,000 | 499,999 | Regional campaigns, brand awareness |
| `macro` | 500,000 | 999,999 | National campaigns, mass reach |
| `mega` | 1,000,000+ | ∞ | Celebrity endorsements, major brands |

---

### 5. Location Data

#### `country`
- **Type:** `string`
- **Required:** No
- **Default:** `BD` (Bangladesh)
- **Format:** ISO 3166-1 alpha-2 country code
- **Indexed:** Yes
- **Notes:** Since platform is Bangladesh-focused, default to BD. Can be overridden if creator explicitly states otherwise.

#### `city`
- **Type:** `string | null`
- **Required:** No
- **Default:** `null`
- **Notes:** Extracted from bio text or profile if available. Common values: Dhaka, Chittagong, Sylhet, Khulna, Rajshahi, etc.

#### `cityLower`
- **Type:** `string | null`
- **Required:** No
- **Indexed:** Yes (for case-insensitive city filtering)
- **Derived From:** `city?.toLowerCase()`

#### `language`
- **Type:** `string`
- **Required:** No
- **Default:** `bn` (Bangla)
- **Format:** ISO 639-1 language code
- **Common Values:** `bn` (Bangla), `en` (English), `bn-en` (Bilingual)

---

### 6. Content Categorization

#### `categories`
- **Type:** `string[]`
- **Required:** No
- **Default:** `[]`
- **Indexed:** Yes (array-contains queries)
- **Max Items:** 5 categories
- **Validation:** All values must be from standard category list

**Standard Categories:**
```javascript
const VALID_CATEGORIES = [
  // Lifestyle
  'food', 'travel', 'lifestyle', 'fashion', 'beauty',
  // Tech & Gaming
  'tech', 'gaming', 'education',
  // Entertainment
  'entertainment', 'comedy', 'drama', 'music', 'dance',
  // Sports & Fitness
  'sports', 'fitness', 'cricket',
  // Creative
  'art', 'photography', 'diy', 'crafts',
  // Professional
  'business', 'finance', 'career', 'motivation',
  // Other
  'news', 'politics', 'religion', 'parenting', 'pets', 'automotive'
];
```

#### `primaryCategory`
- **Type:** `string | null`
- **Required:** No
- **Indexed:** Yes (for primary category filtering)
- **Validation:** Must be one of the standard categories or null
- **Notes:** The main content focus. Should be one of the values in `categories` array.

---

### 7. Platform-Specific Fields

#### YouTube Fields (yt_*)

| Field | Type | Description |
|-------|------|-------------|
| `yt_channelId` | `string \| null` | YouTube channel ID (starts with UC, 24 chars) |
| `yt_customUrl` | `string \| null` | Custom URL handle (e.g., `@rafsanthechotobhai`) |
| `yt_subscriberCount` | `integer \| null` | Subscriber count (same as `followerCount`) |
| `yt_videoCount` | `integer \| null` | Total uploaded videos |
| `yt_viewCount` | `integer \| null` | Lifetime channel views |
| `yt_joinedDate` | `string \| null` | Channel creation date (YYYY-MM-DD format) |
| `yt_country` | `string \| null` | Country reported by YouTube |

#### Instagram Fields (ig_*)

| Field | Type | Description |
|-------|------|-------------|
| `ig_userId` | `string \| null` | Instagram numeric user ID |
| `ig_isBusinessAccount` | `boolean \| null` | Business/Creator account flag |
| `ig_businessCategory` | `string \| null` | Business category (e.g., "Athlete", "Food Blogger") |
| `ig_externalUrl` | `string \| null` | Link in bio |
| `ig_highlightReelCount` | `integer \| null` | Number of story highlights |

#### TikTok Fields (tt_*)

| Field | Type | Description |
|-------|------|-------------|
| `tt_userId` | `string \| null` | TikTok numeric user ID |
| `tt_secUid` | `string \| null` | Secure UID (used in TikTok's internal API) |
| `tt_heartCount` | `integer \| null` | Total hearts/likes received across all videos |
| `tt_videoCount` | `integer \| null` | Total videos posted |
| `tt_diggCount` | `integer \| null` | Videos liked by this user |

---

### 8. Metadata & Audit Fields

#### `indexedAt`
- **Type:** `timestamp`
- **Required:** Yes
- **Indexed:** Yes (descending, for "recently added" queries)
- **Notes:** Set once when document is first created. Never update.

#### `updatedAt`
- **Type:** `timestamp`
- **Required:** Yes
- **Indexed:** Yes (descending, for "recently updated" queries)
- **Notes:** Update on every write operation.

#### `indexedBy`
- **Type:** `string`
- **Required:** Yes
- **Format:** Firebase Auth UID
- **Indexed:** Yes (for "my indexed creators" queries)
- **Notes:** The user who first indexed this creator.

#### `scrapeVersion`
- **Type:** `integer`
- **Required:** No
- **Default:** `1`
- **Notes:** Schema version for future migrations. Increment when schema changes.

#### `lastScrapeStatus`
- **Type:** `string` (enum)
- **Required:** No
- **Allowed Values:** `success`, `partial`, `failed`
- **Default:** `success`
- **Notes:**
  - `success`: All fields scraped successfully
  - `partial`: Some fields missing but core data obtained
  - `failed`: Scrape failed, data may be stale

#### `scrapeErrorMessage`
- **Type:** `string | null`
- **Required:** No
- **Max Length:** 500 characters
- **Default:** `null`
- **Notes:** Error message if `lastScrapeStatus` is `failed` or `partial`.

---

### 9. Search Optimization Fields

#### `searchKeywords`
- **Type:** `string[]`
- **Required:** No
- **Default:** `[]`
- **Indexed:** Yes (array-contains for keyword search)
- **Max Items:** 20 keywords
- **Notes:** Pre-computed lowercase keywords extracted from displayName, username, bio, city, and categories.

**Keyword Extraction Logic:**
```javascript
function extractSearchKeywords(creator) {
  const keywords = new Set();
  
  // Add username parts
  creator.username.toLowerCase().split(/[_.-]/).forEach(k => keywords.add(k));
  
  // Add display name words
  creator.displayName.toLowerCase().split(/\s+/).forEach(k => keywords.add(k));
  
  // Add city
  if (creator.city) keywords.add(creator.city.toLowerCase());
  
  // Add categories
  creator.categories.forEach(c => keywords.add(c.toLowerCase()));
  
  // Add primary category
  if (creator.primaryCategory) keywords.add(creator.primaryCategory.toLowerCase());
  
  // Filter out short/common words
  return Array.from(keywords).filter(k => k.length > 2);
}
```

#### `searchText`
- **Type:** `string`
- **Required:** No
- **Max Length:** 500 characters
- **Indexed:** No (use `searchKeywords` for queries)
- **Notes:** Concatenated lowercase text for potential future full-text search integration.

**Search Text Generation:**
```javascript
function generateSearchText(creator) {
  const parts = [
    creator.displayName,
    creator.username,
    creator.bio?.substring(0, 200) || '',
    creator.city || '',
    creator.categories.join(' ')
  ];
  return parts.join(' ').toLowerCase().substring(0, 500);
}
```

---

## Validation Rules Summary

| Field | Rule |
|-------|------|
| `id` | Must match `{platform}_{platformUserId}` |
| `platform` | Must be `youtube`, `instagram`, or `tiktok` |
| `followerCount` | Must be >= 0 |
| `followerTier` | Must match `followerCount` using tier calculation |
| `engagementRate` | Must be between 0 and 100 |
| `categories` | Max 5 items, all from standard list |
| `profileUrl` | Must be valid HTTPS URL for the platform |
| `country` | Must be valid ISO 3166-1 alpha-2 code |
| `language` | Must be valid ISO 639-1 code |

---

## Null vs Missing Fields

**Important:** In Firestore, there's a difference between a field set to `null` and a missing field.

**Our Convention:**
- **Required fields:** Must always be present with a valid value
- **Optional fields:** Should be explicitly set to `null` if no value is available (not omitted)

This ensures consistent query behavior since Firestore handles missing fields differently from null fields in inequality queries.
