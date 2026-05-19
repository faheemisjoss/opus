# Creators Collection Schema

> Unified flat schema for YouTube, Instagram, and TikTok creators in the Bangladeshi market

## Collection Details

- **Collection Name:** `creators`
- **Document ID Pattern:** `{platform}_{platformUserId}`
- **Example IDs:** 
  - `youtube_UCq4cMKKbGpMc5i6MJKbCAlQ`
  - `instagram_12345678901`
  - `tiktok_6789012345678901234`

---

## Schema Definition

### Identifier Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | ✓ | Firestore document ID: `{platform}_{platformUserId}` |
| `platform` | string | ✓ | Platform discriminator: `youtube`, `instagram`, or `tiktok` |
| `platformUserId` | string | ✓ | Native platform user ID |

### Profile Fields (Common)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `username` | string | ✓ | Handle/username without @ symbol |
| `usernameLower` | string | ✓ | Lowercase username for case-insensitive search |
| `displayName` | string | ✓ | Full display name / channel name |
| `displayNameLower` | string | ✓ | Lowercase display name for search |
| `bio` | string \| null | | Profile bio/description (max 2000 chars) |
| `profileImageUrl` | string \| null | | Avatar/profile picture URL |
| `profileUrl` | string | ✓ | Full URL to creator's profile page |
| `isVerified` | boolean | | Platform verification badge (default: false) |
| `isActive` | boolean | ✓ | Profile still active/accessible (default: true) |

### Engagement Metrics (Denormalized)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `followerCount` | integer | ✓ | Total followers/subscribers |
| `followingCount` | integer \| null | | Accounts followed (N/A on YouTube) |
| `postCount` | integer \| null | | Total posts/videos published |
| `totalViews` | integer \| null | | Lifetime view count (YouTube/TikTok) |
| `totalLikes` | integer \| null | | Lifetime likes (TikTok heart count) |
| `averageViews` | number \| null | | Avg views per post (computed at scrape) |
| `engagementRate` | number \| null | | Engagement rate % (0-100, computed) |

### Follower Tier (Pre-computed)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `followerTier` | string | ✓ | Pre-computed tier for fast filtering |

**Tier Definitions:**
| Tier | Follower Range |
|------|---------------|
| `nano` | < 10,000 |
| `micro` | 10,000 - 49,999 |
| `mid` | 50,000 - 499,999 |
| `macro` | 500,000 - 999,999 |
| `mega` | 1,000,000+ |

### Location Data (Bangladesh-focused)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `country` | string | | ISO country code (default: `BD`) |
| `city` | string \| null | | City extracted from bio (Dhaka, Chittagong, etc.) |
| `cityLower` | string \| null | | Lowercase city for search |
| `language` | string | | Primary content language (default: `bn`) |

### Content Categorization

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `categories` | string[] | | Content categories/niches |
| `primaryCategory` | string \| null | | Main category for primary filtering |

**Standard Categories:**
- `food`, `travel`, `lifestyle`, `fashion`, `beauty`
- `tech`, `gaming`, `education`, `entertainment`, `comedy`
- `sports`, `fitness`, `music`, `art`, `photography`
- `business`, `finance`, `news`, `politics`, `religion`

---

## Platform-Specific Fields

### YouTube Fields (yt_*)

| Field | Type | Description |
|-------|------|-------------|
| `yt_channelId` | string \| null | YouTube channel ID (UC...) |
| `yt_customUrl` | string \| null | Custom URL handle (@username) |
| `yt_subscriberCount` | integer \| null | Subscriber count |
| `yt_videoCount` | integer \| null | Total uploaded videos |
| `yt_viewCount` | integer \| null | Total channel views |
| `yt_joinedDate` | string \| null | Channel creation date (YYYY-MM-DD) |
| `yt_country` | string \| null | YouTube-reported country |

### Instagram Fields (ig_*)

| Field | Type | Description |
|-------|------|-------------|
| `ig_userId` | string \| null | Instagram numeric user ID |
| `ig_isBusinessAccount` | boolean \| null | Business/creator account flag |
| `ig_businessCategory` | string \| null | Business category label |
| `ig_externalUrl` | string \| null | Link in bio URL |
| `ig_highlightReelCount` | integer \| null | Story highlights count |

### TikTok Fields (tt_*)

| Field | Type | Description |
|-------|------|-------------|
| `tt_userId` | string \| null | TikTok numeric user ID |
| `tt_secUid` | string \| null | Secure user ID (for API) |
| `tt_heartCount` | integer \| null | Total hearts/likes received |
| `tt_videoCount` | integer \| null | Total videos posted |
| `tt_diggCount` | integer \| null | Videos liked by user |

---

## Metadata & Audit Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `indexedAt` | timestamp | ✓ | When profile was first indexed |
| `updatedAt` | timestamp | ✓ | Last data update timestamp |
| `indexedBy` | string | ✓ | User ID who indexed this creator |
| `scrapeVersion` | integer | | Schema version (default: 1) |
| `lastScrapeStatus` | string | | `success`, `partial`, or `failed` |
| `scrapeErrorMessage` | string \| null | | Error message if scrape failed |

---

## Search Optimization Fields

| Field | Type | Description |
|-------|------|-------------|
| `searchKeywords` | string[] | Pre-computed lowercase keywords from name, username, bio |
| `searchText` | string | Concatenated lowercase searchable text |

---

## Example Documents

### YouTube Creator

```javascript
{
  // Identifiers
  id: "youtube_UCq4cMKKbGpMc5i6MJKbCAlQ",
  platform: "youtube",
  platformUserId: "UCq4cMKKbGpMc5i6MJKbCAlQ",
  
  // Profile
  username: "rafsan_the_chotobhai",
  usernameLower: "rafsan_the_chotobhai",
  displayName: "Rafsan The Chotobhai",
  displayNameLower: "rafsan the chotobhai",
  bio: "Food & Travel Vlogger from Bangladesh",
  profileImageUrl: "https://yt3.googleusercontent.com/...",
  profileUrl: "https://www.youtube.com/channel/UCq4cMKKbGpMc5i6MJKbCAlQ",
  isVerified: true,
  isActive: true,
  
  // Metrics
  followerCount: 2500000,
  followingCount: null,
  postCount: 450,
  totalViews: 850000000,
  totalLikes: null,
  averageViews: 1888888,
  engagementRate: 4.5,
  followerTier: "mega",
  
  // Location
  country: "BD",
  city: "Dhaka",
  cityLower: "dhaka",
  language: "bn",
  
  // Categories
  categories: ["food", "travel", "lifestyle"],
  primaryCategory: "food",
  
  // YouTube-specific
  yt_channelId: "UCq4cMKKbGpMc5i6MJKbCAlQ",
  yt_customUrl: "@rafsanthechotobhai",
  yt_subscriberCount: 2500000,
  yt_videoCount: 450,
  yt_viewCount: 850000000,
  yt_joinedDate: "2016-03-15",
  yt_country: "BD",
  
  // Instagram (null - not linked)
  ig_userId: null,
  ig_isBusinessAccount: null,
  ig_businessCategory: null,
  ig_externalUrl: null,
  ig_highlightReelCount: null,
  
  // TikTok (null - not linked)
  tt_userId: null,
  tt_secUid: null,
  tt_heartCount: null,
  tt_videoCount: null,
  tt_diggCount: null,
  
  // Metadata
  indexedAt: Timestamp("2026-05-19T10:30:00Z"),
  updatedAt: Timestamp("2026-05-19T10:30:00Z"),
  indexedBy: "user_abc123",
  scrapeVersion: 1,
  lastScrapeStatus: "success",
  scrapeErrorMessage: null,
  
  // Search
  searchKeywords: ["rafsan", "chotobhai", "food", "travel", "dhaka"],
  searchText: "rafsan the chotobhai rafsan_the_chotobhai food travel vlogger bangladesh"
}
```

### Instagram Creator

```javascript
{
  // Identifiers
  id: "instagram_12345678901",
  platform: "instagram",
  platformUserId: "12345678901",
  
  // Profile
  username: "sakibalhassan",
  usernameLower: "sakibalhassan",
  displayName: "Sakib Al Hassan",
  displayNameLower: "sakib al hassan",
  bio: "Bangladesh Cricket Team | All-rounder",
  profileImageUrl: "https://instagram.com/...",
  profileUrl: "https://www.instagram.com/sakibalhassan",
  isVerified: true,
  isActive: true,
  
  // Metrics
  followerCount: 9800000,
  followingCount: 125,
  postCount: 892,
  totalViews: null,
  totalLikes: null,
  averageViews: null,
  engagementRate: 3.2,
  followerTier: "mega",
  
  // Location
  country: "BD",
  city: "Dhaka",
  cityLower: "dhaka",
  language: "bn",
  
  // Categories
  categories: ["sports", "cricket", "lifestyle"],
  primaryCategory: "sports",
  
  // YouTube (null)
  yt_channelId: null,
  yt_customUrl: null,
  yt_subscriberCount: null,
  yt_videoCount: null,
  yt_viewCount: null,
  yt_joinedDate: null,
  yt_country: null,
  
  // Instagram-specific
  ig_userId: "12345678901",
  ig_isBusinessAccount: true,
  ig_businessCategory: "Athlete",
  ig_externalUrl: "https://bcb.com.bd",
  ig_highlightReelCount: 15,
  
  // TikTok (null)
  tt_userId: null,
  tt_secUid: null,
  tt_heartCount: null,
  tt_videoCount: null,
  tt_diggCount: null,
  
  // Metadata
  indexedAt: Timestamp("2026-05-19T11:00:00Z"),
  updatedAt: Timestamp("2026-05-19T11:00:00Z"),
  indexedBy: "user_abc123",
  scrapeVersion: 1,
  lastScrapeStatus: "success",
  scrapeErrorMessage: null,
  
  // Search
  searchKeywords: ["sakib", "hassan", "cricket", "bangladesh", "sports"],
  searchText: "sakib al hassan sakibalhassan cricket bangladesh team allrounder"
}
```

### TikTok Creator

```javascript
{
  // Identifiers
  id: "tiktok_6789012345678901234",
  platform: "tiktok",
  platformUserId: "6789012345678901234",
  
  // Profile
  username: "tasniafarin",
  usernameLower: "tasniafarin",
  displayName: "Tasnia Farin",
  displayNameLower: "tasnia farin",
  bio: "Actress | Content Creator | Bangladesh",
  profileImageUrl: "https://p16-sign.tiktokcdn.com/...",
  profileUrl: "https://www.tiktok.com/@tasniafarin",
  isVerified: true,
  isActive: true,
  
  // Metrics
  followerCount: 1200000,
  followingCount: 89,
  postCount: 234,
  totalViews: null,
  totalLikes: 45000000,
  averageViews: 500000,
  engagementRate: 8.5,
  followerTier: "mega",
  
  // Location
  country: "BD",
  city: "Dhaka",
  cityLower: "dhaka",
  language: "bn",
  
  // Categories
  categories: ["entertainment", "comedy", "lifestyle"],
  primaryCategory: "entertainment",
  
  // YouTube (null)
  yt_channelId: null,
  yt_customUrl: null,
  yt_subscriberCount: null,
  yt_videoCount: null,
  yt_viewCount: null,
  yt_joinedDate: null,
  yt_country: null,
  
  // Instagram (null)
  ig_userId: null,
  ig_isBusinessAccount: null,
  ig_businessCategory: null,
  ig_externalUrl: null,
  ig_highlightReelCount: null,
  
  // TikTok-specific
  tt_userId: "6789012345678901234",
  tt_secUid: "MS4wLjABAAAA...",
  tt_heartCount: 45000000,
  tt_videoCount: 234,
  tt_diggCount: 1520,
  
  // Metadata
  indexedAt: Timestamp("2026-05-19T11:30:00Z"),
  updatedAt: Timestamp("2026-05-19T11:30:00Z"),
  indexedBy: "user_abc123",
  scrapeVersion: 1,
  lastScrapeStatus: "success",
  scrapeErrorMessage: null,
  
  // Search
  searchKeywords: ["tasnia", "farin", "actress", "entertainment", "comedy"],
  searchText: "tasnia farin tasniafarin actress content creator bangladesh"
}
```

---

## TypeScript Interface

```typescript
interface Creator {
  // Identifiers
  id: string;
  platform: 'youtube' | 'instagram' | 'tiktok';
  platformUserId: string;

  // Profile
  username: string;
  usernameLower: string;
  displayName: string;
  displayNameLower: string;
  bio: string | null;
  profileImageUrl: string | null;
  profileUrl: string;
  isVerified: boolean;
  isActive: boolean;

  // Metrics
  followerCount: number;
  followingCount: number | null;
  postCount: number | null;
  totalViews: number | null;
  totalLikes: number | null;
  averageViews: number | null;
  engagementRate: number | null;
  followerTier: 'nano' | 'micro' | 'mid' | 'macro' | 'mega';

  // Location
  country: string;
  city: string | null;
  cityLower: string | null;
  language: string;

  // Categories
  categories: string[];
  primaryCategory: string | null;

  // YouTube-specific
  yt_channelId: string | null;
  yt_customUrl: string | null;
  yt_subscriberCount: number | null;
  yt_videoCount: number | null;
  yt_viewCount: number | null;
  yt_joinedDate: string | null;
  yt_country: string | null;

  // Instagram-specific
  ig_userId: string | null;
  ig_isBusinessAccount: boolean | null;
  ig_businessCategory: string | null;
  ig_externalUrl: string | null;
  ig_highlightReelCount: number | null;

  // TikTok-specific
  tt_userId: string | null;
  tt_secUid: string | null;
  tt_heartCount: number | null;
  tt_videoCount: number | null;
  tt_diggCount: number | null;

  // Metadata
  indexedAt: Timestamp;
  updatedAt: Timestamp;
  indexedBy: string;
  scrapeVersion: number;
  lastScrapeStatus: 'success' | 'partial' | 'failed';
  scrapeErrorMessage: string | null;

  // Search
  searchKeywords: string[];
  searchText: string;
}
```
