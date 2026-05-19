# Firebase Security Rules

> Firestore security rules for the Opus influencer discovery platform.

---

## Overview

These rules implement:
1. **Authentication Required:** All operations require a signed-in user
2. **Read Access:** Any authenticated user can read all creators
3. **Write Access:** Authenticated users can create/update creators they index
4. **Data Validation:** Schema validation on write operations
5. **Rate Limiting Considerations:** Documented (implemented via Firebase App Check in production)

---

## Security Rules File

**File:** `firestore.rules`

```javascript
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    
    // ============================================
    // HELPER FUNCTIONS
    // ============================================
    
    // Check if user is authenticated
    function isAuthenticated() {
      return request.auth != null;
    }
    
    // Get the current user's ID
    function userId() {
      return request.auth.uid;
    }
    
    // Check if a field exists and is not null
    function hasField(field) {
      return field in request.resource.data && request.resource.data[field] != null;
    }
    
    // Check if a field is a valid string with max length
    function isValidString(field, maxLength) {
      return hasField(field) 
        && request.resource.data[field] is string 
        && request.resource.data[field].size() <= maxLength;
    }
    
    // Check if a field is a valid integer >= 0
    function isValidPositiveInt(field) {
      return hasField(field) 
        && request.resource.data[field] is int 
        && request.resource.data[field] >= 0;
    }
    
    // Check if a field is a valid number in range
    function isValidNumberInRange(field, min, max) {
      return hasField(field) 
        && request.resource.data[field] is number 
        && request.resource.data[field] >= min 
        && request.resource.data[field] <= max;
    }
    
    // Check if a field is a valid enum value
    function isValidEnum(field, allowedValues) {
      return hasField(field) 
        && request.resource.data[field] in allowedValues;
    }
    
    // Check if a field is a valid array with max size
    function isValidArray(field, maxSize) {
      return hasField(field) 
        && request.resource.data[field] is list 
        && request.resource.data[field].size() <= maxSize;
    }
    
    // Check if field is null or valid string
    function isNullOrString(field, maxLength) {
      return !(field in request.resource.data) 
        || request.resource.data[field] == null 
        || (request.resource.data[field] is string && request.resource.data[field].size() <= maxLength);
    }
    
    // Check if field is null or valid positive int
    function isNullOrPositiveInt(field) {
      return !(field in request.resource.data) 
        || request.resource.data[field] == null 
        || (request.resource.data[field] is int && request.resource.data[field] >= 0);
    }
    
    // Check if field is null or valid boolean
    function isNullOrBool(field) {
      return !(field in request.resource.data) 
        || request.resource.data[field] == null 
        || request.resource.data[field] is bool;
    }
    
    // Validate platform enum
    function isValidPlatform() {
      return isValidEnum('platform', ['youtube', 'instagram', 'tiktok']);
    }
    
    // Validate follower tier enum
    function isValidFollowerTier() {
      return isValidEnum('followerTier', ['nano', 'micro', 'mid', 'macro', 'mega']);
    }
    
    // Validate scrape status enum
    function isValidScrapeStatus() {
      return !('lastScrapeStatus' in request.resource.data) 
        || request.resource.data.lastScrapeStatus == null
        || request.resource.data.lastScrapeStatus in ['success', 'partial', 'failed'];
    }
    
    // Validate document ID format: {platform}_{platformUserId}
    function isValidDocumentId(docId) {
      return docId.matches('^(youtube|instagram|tiktok)_[a-zA-Z0-9_-]+$');
    }
    
    // Check if this is a new document creation
    function isCreate() {
      return !exists(/databases/$(database)/documents/creators/$(request.resource.id));
    }
    
    // Check if user is the original indexer (for updates)
    function isOriginalIndexer() {
      return resource.data.indexedBy == userId();
    }
    
    // ============================================
    // CREATORS COLLECTION RULES
    // ============================================
    
    match /creators/{creatorId} {
      
      // -----------------------------------------
      // READ RULES
      // -----------------------------------------
      
      // Any authenticated user can read any creator
      allow read: if isAuthenticated();
      
      // -----------------------------------------
      // CREATE RULES
      // -----------------------------------------
      
      allow create: if isAuthenticated()
        // Document ID must match the pattern
        && isValidDocumentId(creatorId)
        
        // Required identifier fields
        && hasField('id')
        && request.resource.data.id == creatorId
        && isValidPlatform()
        && isValidString('platformUserId', 100)
        
        // Required profile fields
        && isValidString('username', 100)
        && isValidString('usernameLower', 100)
        && isValidString('displayName', 200)
        && isValidString('displayNameLower', 200)
        && isValidString('profileUrl', 500)
        && hasField('isActive') && request.resource.data.isActive is bool
        
        // Required metrics
        && isValidPositiveInt('followerCount')
        && isValidFollowerTier()
        
        // Required metadata - must be set by the creating user
        && hasField('indexedAt') && request.resource.data.indexedAt is timestamp
        && hasField('updatedAt') && request.resource.data.updatedAt is timestamp
        && hasField('indexedBy') && request.resource.data.indexedBy == userId()
        
        // Optional field validations
        && isNullOrString('bio', 2000)
        && isNullOrString('profileImageUrl', 1000)
        && isNullOrBool('isVerified')
        && isNullOrPositiveInt('followingCount')
        && isNullOrPositiveInt('postCount')
        && isNullOrPositiveInt('totalViews')
        && isNullOrPositiveInt('totalLikes')
        && isValidScrapeStatus();
      
      // -----------------------------------------
      // UPDATE RULES
      // -----------------------------------------
      
      allow update: if isAuthenticated()
        // Cannot change immutable fields
        && request.resource.data.id == resource.data.id
        && request.resource.data.platform == resource.data.platform
        && request.resource.data.platformUserId == resource.data.platformUserId
        && request.resource.data.indexedBy == resource.data.indexedBy
        && request.resource.data.indexedAt == resource.data.indexedAt
        
        // Must update the updatedAt timestamp
        && hasField('updatedAt') && request.resource.data.updatedAt is timestamp
        
        // Validate updated fields
        && isValidString('username', 100)
        && isValidString('usernameLower', 100)
        && isValidString('displayName', 200)
        && isValidString('displayNameLower', 200)
        && isValidString('profileUrl', 500)
        && hasField('isActive') && request.resource.data.isActive is bool
        && isValidPositiveInt('followerCount')
        && isValidFollowerTier()
        
        // Optional field validations
        && isNullOrString('bio', 2000)
        && isNullOrString('profileImageUrl', 1000)
        && isNullOrBool('isVerified')
        && isNullOrPositiveInt('followingCount')
        && isNullOrPositiveInt('postCount')
        && isNullOrPositiveInt('totalViews')
        && isNullOrPositiveInt('totalLikes')
        && isValidScrapeStatus();
      
      // -----------------------------------------
      // DELETE RULES
      // -----------------------------------------
      
      // Only the original indexer can delete
      allow delete: if isAuthenticated() && isOriginalIndexer();
    }
    
    // ============================================
    // USERS COLLECTION (Future)
    // ============================================
    
    match /users/{userId} {
      // Users can only read/write their own document
      allow read, write: if isAuthenticated() && request.auth.uid == userId;
    }
    
    // ============================================
    // CATCH-ALL: Deny everything else
    // ============================================
    
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

---

## Rules Explanation

### Authentication

All operations require `request.auth != null`. This means:
- Users must sign in via Firebase Authentication
- Anonymous users cannot access any data
- API keys alone are not sufficient

### Read Access

```javascript
allow read: if isAuthenticated();
```

Any authenticated user can read any creator document. This enables:
- Search functionality for all users
- Discovery dashboard access
- Creator profile viewing

### Create Access

New creator documents can only be created if:
1. User is authenticated
2. Document ID follows `{platform}_{platformUserId}` pattern
3. All required fields are present and valid
4. `indexedBy` field matches the current user's ID
5. Timestamps are valid Firestore timestamps

### Update Access

Updates are allowed if:
1. User is authenticated
2. Immutable fields (`id`, `platform`, `platformUserId`, `indexedBy`, `indexedAt`) are not changed
3. `updatedAt` timestamp is updated
4. All field validations pass

**Note:** Any authenticated user can update any creator. This is intentional for MVP to allow data corrections. Consider restricting to original indexer in production.

### Delete Access

Only the original indexer can delete a creator:
```javascript
allow delete: if isAuthenticated() && isOriginalIndexer();
```

---

## Deployment

### Via Firebase CLI

```bash
# Deploy rules
firebase deploy --only firestore:rules

# Test rules locally
firebase emulators:start --only firestore
```

### Via Firebase Console

1. Go to Firebase Console → Firestore Database → Rules
2. Paste the rules content
3. Click "Publish"

---

## Testing Security Rules

### Unit Tests with @firebase/rules-unit-testing

**File:** `tests/firestore.rules.test.js`

```javascript
const { initializeTestEnvironment, assertFails, assertSucceeds } = require('@firebase/rules-unit-testing');
const { doc, getDoc, setDoc, updateDoc, deleteDoc } = require('firebase/firestore');

let testEnv;

beforeAll(async () => {
  testEnv = await initializeTestEnvironment({
    projectId: 'opus-test',
    firestore: {
      rules: fs.readFileSync('firestore.rules', 'utf8'),
    },
  });
});

afterAll(async () => {
  await testEnv.cleanup();
});

beforeEach(async () => {
  await testEnv.clearFirestore();
});

describe('Creators Collection', () => {
  
  // Test: Unauthenticated users cannot read
  test('unauthenticated users cannot read creators', async () => {
    const unauthedDb = testEnv.unauthenticatedContext().firestore();
    const creatorRef = doc(unauthedDb, 'creators', 'youtube_test123');
    await assertFails(getDoc(creatorRef));
  });
  
  // Test: Authenticated users can read any creator
  test('authenticated users can read creators', async () => {
    const aliceDb = testEnv.authenticatedContext('alice').firestore();
    
    // First create a document as alice
    await testEnv.withSecurityRulesDisabled(async (context) => {
      const adminDb = context.firestore();
      await setDoc(doc(adminDb, 'creators', 'youtube_test123'), {
        id: 'youtube_test123',
        platform: 'youtube',
        platformUserId: 'test123',
        username: 'testuser',
        usernameLower: 'testuser',
        displayName: 'Test User',
        displayNameLower: 'test user',
        profileUrl: 'https://youtube.com/channel/test123',
        isActive: true,
        followerCount: 1000,
        followerTier: 'nano',
        indexedAt: new Date(),
        updatedAt: new Date(),
        indexedBy: 'alice',
      });
    });
    
    const creatorRef = doc(aliceDb, 'creators', 'youtube_test123');
    await assertSucceeds(getDoc(creatorRef));
  });
  
  // Test: Users can create creators with valid data
  test('authenticated users can create creators', async () => {
    const aliceDb = testEnv.authenticatedContext('alice').firestore();
    const creatorRef = doc(aliceDb, 'creators', 'instagram_456');
    
    await assertSucceeds(setDoc(creatorRef, {
      id: 'instagram_456',
      platform: 'instagram',
      platformUserId: '456',
      username: 'testcreator',
      usernameLower: 'testcreator',
      displayName: 'Test Creator',
      displayNameLower: 'test creator',
      profileUrl: 'https://instagram.com/testcreator',
      isActive: true,
      followerCount: 50000,
      followerTier: 'micro',
      indexedAt: new Date(),
      updatedAt: new Date(),
      indexedBy: 'alice',
    }));
  });
  
  // Test: Cannot create with mismatched indexedBy
  test('cannot create with different indexedBy', async () => {
    const aliceDb = testEnv.authenticatedContext('alice').firestore();
    const creatorRef = doc(aliceDb, 'creators', 'tiktok_789');
    
    await assertFails(setDoc(creatorRef, {
      id: 'tiktok_789',
      platform: 'tiktok',
      platformUserId: '789',
      username: 'faker',
      usernameLower: 'faker',
      displayName: 'Faker',
      displayNameLower: 'faker',
      profileUrl: 'https://tiktok.com/@faker',
      isActive: true,
      followerCount: 100,
      followerTier: 'nano',
      indexedAt: new Date(),
      updatedAt: new Date(),
      indexedBy: 'bob', // Different from alice
    }));
  });
  
  // Test: Cannot change immutable fields on update
  test('cannot change platform on update', async () => {
    // Setup: Create document as alice
    await testEnv.withSecurityRulesDisabled(async (context) => {
      const adminDb = context.firestore();
      await setDoc(doc(adminDb, 'creators', 'youtube_immutable'), {
        id: 'youtube_immutable',
        platform: 'youtube',
        platformUserId: 'immutable',
        username: 'immutableuser',
        usernameLower: 'immutableuser',
        displayName: 'Immutable User',
        displayNameLower: 'immutable user',
        profileUrl: 'https://youtube.com/channel/immutable',
        isActive: true,
        followerCount: 1000,
        followerTier: 'nano',
        indexedAt: new Date(),
        updatedAt: new Date(),
        indexedBy: 'alice',
      });
    });
    
    const aliceDb = testEnv.authenticatedContext('alice').firestore();
    const creatorRef = doc(aliceDb, 'creators', 'youtube_immutable');
    
    await assertFails(updateDoc(creatorRef, {
      platform: 'instagram', // Cannot change platform
      updatedAt: new Date(),
    }));
  });
  
  // Test: Only original indexer can delete
  test('only original indexer can delete', async () => {
    // Setup: Create document indexed by alice
    await testEnv.withSecurityRulesDisabled(async (context) => {
      const adminDb = context.firestore();
      await setDoc(doc(adminDb, 'creators', 'youtube_deleteme'), {
        id: 'youtube_deleteme',
        platform: 'youtube',
        platformUserId: 'deleteme',
        username: 'deleteme',
        usernameLower: 'deleteme',
        displayName: 'Delete Me',
        displayNameLower: 'delete me',
        profileUrl: 'https://youtube.com/channel/deleteme',
        isActive: true,
        followerCount: 100,
        followerTier: 'nano',
        indexedAt: new Date(),
        updatedAt: new Date(),
        indexedBy: 'alice',
      });
    });
    
    // Bob cannot delete alice's document
    const bobDb = testEnv.authenticatedContext('bob').firestore();
    await assertFails(deleteDoc(doc(bobDb, 'creators', 'youtube_deleteme')));
    
    // Alice can delete her own document
    const aliceDb = testEnv.authenticatedContext('alice').firestore();
    await assertSucceeds(deleteDoc(doc(aliceDb, 'creators', 'youtube_deleteme')));
  });
});
```

---

## Security Considerations for Production

### 1. Rate Limiting
Firestore rules don't support rate limiting. Implement via:
- Firebase App Check
- Cloud Functions with rate limiting middleware
- Client-side throttling

### 2. Data Size Limits
Current rules validate string lengths. Consider also:
- Maximum document size (1MB Firestore limit)
- Maximum array sizes
- Bandwidth quotas

### 3. Admin Access
For admin operations, use:
- Firebase Admin SDK (bypasses security rules)
- Cloud Functions with elevated privileges

### 4. Audit Logging
Consider Cloud Functions triggers for:
- Logging all create/update/delete operations
- Tracking suspicious activity
- Usage analytics

### 5. Future Enhancements
- Role-based access control (RBAC)
- Team/organization-based permissions
- Premium user tiers with different access levels
