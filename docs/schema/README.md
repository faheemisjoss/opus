# Opus - Firebase Schema Documentation

This directory contains the complete database schema design for the Bangladeshi Influencer Discovery Platform.

## Overview

Opus uses a **strictly flat NoSQL schema** optimized for:
- Maximum query performance
- Ultra-low compute overhead
- No JOIN operations
- Simple GROUP BY and UNION-style aggregations

## Files

| File | Description |
|------|-------------|
| `creators-schema.json` | Unified flat schema for all platforms (YouTube, Instagram, TikTok) |
| `field-definitions.md` | Detailed field documentation, data types, and validation rules |
| `indexing-strategy.md` | Firestore composite indexes for common query patterns |
| `security-rules.md` | Firebase security rules template |
| `sample-queries.md` | Example queries demonstrating GROUP BY and UNION patterns |

## Design Principles

1. **Single Collection Architecture**: All creators across all platforms live in one `creators` collection with a `platform` discriminator field.

2. **Complete Denormalization**: Every document is self-contained with all fields needed for display, filtering, and aggregation.

3. **No References**: Zero foreign keys, no lookups, no client-side joins.

4. **Write-Heavy, Read-Light**: We accept data duplication at write-time for instant read-time performance.

## Collection Structure

```
firestore/
└── creators/           # Single flat collection
    ├── {creatorId_1}   # YouTube creator document
    ├── {creatorId_2}   # Instagram creator document
    └── {creatorId_3}   # TikTok creator document
```

Each document contains all platform-specific and common fields in a single flat structure.
