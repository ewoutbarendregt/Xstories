# X Stories - Technical Specification

## 1. Overview

X Stories is a Progressive Web Application (PWA) that automatically organizes bookmarked tweets from X (Twitter) into evolving narrative stories. The system uses AI to categorize tweets by topic, generate thought leadership narratives, and track how topics evolve over time through versioned story updates.

**Core Value Proposition**: Transform a collection of bookmarked tweets into an intelligent, continuously updating knowledge base that demonstrates thought leadership and tracks the evolution of ideas over time.

## 2. Core Concepts

### 2.1 Categories
- **Definition**: AI-generated topic groupings based on tweet content
- Categories are created when at least 3 tweets share similar themes
- Each category has:
  - Auto-generated name (user-editable)
  - Structured definition in YAML/JSON format (user-editable)
  - Collection of associated tweets (can belong to multiple categories)
  - Series of story versions tracking narrative evolution

### 2.2 Story Versions
- **Definition**: Narrative summaries that demonstrate thought leadership on a category's topic
- Generated using AI from all tweets in a category
- Each version captures the state of understanding at a point in time
- All versions are preserved (read-only) to track topic evolution
- Stories include:
  - Objective analysis of the topic
  - Identified trends and patterns
  - Conclusions drawn from the content
  - Predictions about future developments
  - Inline links to specific tweets
  - Chronological tweet list at the end

### 2.3 Multi-Category Assignment
- Tweets can belong to multiple categories simultaneously
- Each tweet contributes to the narrative of every matching category
- Matching requires >80% confidence threshold

## 3. System Architecture

### 3.1 Technology Stack
- **Frontend**: Progressive Web Application (PWA)
- **Backend**: Google Cloud Run (serverless, auto-scaling)
- **Database**: Cloud Firestore (real-time NoSQL)
- **Image Storage**: Google Cloud Storage
- **LLM**: Google Gemini (Flash/Pro - use cheapest appropriate model)
- **Authentication**: Google Sign-In

### 3.2 Data Storage Structure

**Firestore Collections**:
```
/users/{userId}
  /tweets/{tweetId}
    - content: string
    - author: string
    - date: timestamp
    - url: string
    - engagementStats: object
    - threadContext: object
    - imageUrls: array
    - videoUrls: array
    - bookmarkedAt: timestamp
    - categories: array (references)

  /categories/{categoryId}
    - name: string
    - definition: object (YAML/JSON structure)
    - createdAt: timestamp
    - lastUpdatedAt: timestamp
    - tweetCount: number
    - status: enum (active, archived)
    - splitSuggestions: array (optional)

  /storyVersions/{versionId}
    - categoryId: reference
    - content: string (narrative)
    - generatedAt: timestamp
    - tweetIds: array
    - tweetCount: number
    - changeDescription: string
    - generationType: enum (fresh, continuous, manual)
    - userSuggestion: string (optional)

  /jobs/{jobId}
    - type: enum (sync, categorize, generateStory, reeval)
    - status: enum (pending, processing, complete, failed, cancelled)
    - progress: number (0-100)
    - total: number
    - error: string (optional)
    - createdAt: timestamp

  /costTracking/{month}
    - geminiApiCost: number
    - computeCost: number
    - storageCost: number
    - totalCost: number
    - spendingCap: number (configurable)
```

**Cloud Storage Structure**:
```
/user-images/{userId}/{tweetId}/{imageFile}
```

### 3.3 Real-Time Synchronization
- Firestore real-time listeners for multi-device sync
- Progress tracking via Firestore documents (`/jobs` collection)
- Updates propagate across all user devices automatically
- PWA subscribes to relevant document changes

## 4. Core Features

### 4.1 Initial Bootstrap Process

**User Flow**:
1. User logs in with Google Sign-In
2. System displays instructions to upload Twitter Data Export
3. User requests data export from Twitter (Settings → Download archive)
4. User receives email from Twitter with ZIP file (~24 hours)
5. User uploads ZIP file to PWA
6. System extracts `bookmarks.js` file
7. System processes all bookmarked tweets:
   - Parse tweet content and metadata
   - Store in Firestore
   - Download and store images locally (up to 100MB total)
   - Store video links (no local storage)
8. System performs initial categorization:
   - Analyze all tweets for themes
   - Create up to 15 categories (minimum 3 tweets per category)
   - Generate category names and definitions
   - Assign tweets to categories (multi-assignment allowed)
   - Tweets not matching any category are ignored
9. System generates initial story versions:
   - Create first story for each category
   - Process all categories in parallel
   - Show real-time progress: "Processing... X% complete"
10. User can cancel long-running operations

**Category Creation Logic**:
- Analyze all bookmarked tweets using Gemini
- Identify clusters of 3+ similar tweets
- Maximum 15 categories to avoid over-fragmentation
- Generate structured category definition (YAML/JSON):
  ```yaml
  name: "AI Safety Research"
  description: "Discussions about AI alignment, safety measures, and risk mitigation"
  themes:
    - AI alignment
    - Safety measures
    - Risk mitigation
    - Existential risk
  keywords:
    - "AI safety"
    - "alignment"
    - "AGI risk"
  ```

### 4.2 Manual Sync for New Bookmarks

**Process**:
1. User clicks "Sync" button in PWA
2. User provides new bookmarked tweets (via Twitter export)
3. System processes new tweets sequentially:
   - Parse and store tweet data
   - Download images (respect 100MB limit)
   - Show progress: "Processing... X% complete"
4. For each new tweet:
   - Check against all existing category definitions
   - Assign to categories with >80% confidence match
   - If tweet matches no categories, ignore it
5. For categories with new tweets:
   - Trigger story regeneration (see 4.3)

### 4.3 Story Generation & Versioning

**Two-Version Generation System**:

When a category receives new tweets, the system generates TWO candidate story versions:

1. **Fresh Version**: Generated from scratch using all tweets in the category
   - Ignores previous narrative structure
   - May introduce new angles or reorganize themes
   - Ensures narrative stays relevant as content grows

2. **Continuous Version**: Builds on the previous version
   - LLM is provided with the previous story
   - Updates narrative to incorporate new tweets
   - Maintains narrative continuity and flow

**User Selection**:
- Display both versions side-by-side
- User chooses which version to commit to the timeline
- Committed version becomes the new "current" story
- If user doesn't choose within reasonable time, default to continuous version (TBD: time threshold)

**Story Content Requirements**:
- **Tone**: Objective analysis demonstrating thought leadership
- **Structure**:
  - Opening synthesis of the topic
  - Identified trends and patterns
  - Analysis of how thinking has evolved (references to previous versions)
  - Conclusions drawn from the content
  - Predictions about future developments
  - Inline links to specific tweets as supporting evidence
  - Chronological list of all tweets at the end (most recent first)
- **Format**: Markdown with embedded links

**Generation Characteristics**:
- Async background processing
- Progress tracking via Firestore jobs
- All-or-nothing: if generation fails, no partial version is saved
- User must manually retry on failure

### 4.4 Manual Story Regeneration

**User-Initiated Regeneration**:
- User can manually trigger story regeneration at any time
- User provides optional suggestion/prompt:
  - Example: "Focus more on technical implications"
  - Example: "Emphasize contradictions in the discourse"
- System generates new version based on ALL tweets with suggestion in mind
- Suggestion text is NOT saved separately (just influences generation)
- New version is committed directly (no two-version selection)

### 4.5 Category Management

**User Capabilities**:

1. **Edit Category Name**: Direct inline editing
2. **Edit Category Definition**:
   - Edit YAML/JSON structure
   - Validation ensures LLM can parse for matching
   - After saving, system prompts: "Re-evaluate all tweets against new definition?"
   - If confirmed, re-match all tweets with updated definition
   - May result in tweets being added/removed from category
   - Triggers story regeneration if tweet set changes

3. **Add/Remove Tweets Manually**:
   - Override AI categorization
   - Manual additions ignore 80% confidence threshold
   - Triggers story regeneration

4. **Delete Category**:
   - Soft delete (archive)
   - All story versions preserved
   - Can be restored later

5. **Merge Categories**:
   - Select 2+ categories to merge
   - User specifies resulting category name
   - Tweet sets are combined
   - Story version histories preserved separately under original category names
   - New merged category starts fresh story from combined tweets

6. **Split Category**:
   - System detects potential sub-themes using LLM
   - Displays split suggestion in category view: "This category may benefit from splitting into: [Theme A], [Theme B]"
   - User decides whether to accept suggestion
   - If accepted:
     - Create new categories for sub-themes
     - Redistribute tweets
     - Original category's story history preserved under original name
     - New categories start with fresh stories

### 4.6 Category Display & Navigation

**Overview Page**:
- Paginated list of categories
- Sorted by recency (last story update)
- Each category card shows:
  - Category name
  - Tweet count
  - Last updated timestamp
  - Brief preview of latest story (first 2 lines)
  - Split suggestion indicator (if applicable)

**Category Detail View**:
- Current story displayed prominently
- Timeline slider for accessing previous versions:
  - Each version labeled with date/time
  - Brief description of what changed (e.g., "+5 tweets added")
  - Slider updates main story view
- Chronological tweet list below story (most recent first)
- Tweet cards show: author, date, engagement stats, content preview

**Story Version Timeline Slider**:
- Horizontal timeline with version markers
- Clicking/dragging moves between versions
- Smooth transitions between versions
- Metadata shown: date, tweet count at that point, change description

### 4.7 Archived Categories

**Archival Triggers**:
- User manually archives a category
- System detects stale category (no new tweets in 6+ months) - suggests archival
- Category drops below 3 tweets after unbookmarking

**Archived Category Behavior**:
- Hidden by default from main overview
- Toggle button: "Show Archived" reveals archived categories
- Can be reactivated if new matching tweets arrive
- All story versions preserved and accessible

### 4.8 Tweet Unbookmarking

**Process**:
1. User removes bookmark from Twitter
2. During next sync, system detects removal
3. System removes tweet from all associated categories
4. For affected categories:
   - If category drops below 3 tweets → archive category
   - Otherwise → trigger story regeneration (removes unbookmarked tweet from narrative)
5. User confirmation required before regeneration

**Deleted Tweets**:
- If tweet is deleted by author on Twitter, system retains the stored content
- Story is NOT updated (deletion doesn't trigger regeneration)
- Tweet shows as "unavailable" when trying to view link

**Edited Tweets**:
- If tweet is edited on Twitter (X Premium feature), system re-fetches content during sync
- Updated content replaces old content
- Triggers story regeneration to incorporate edits

### 4.9 Image & Storage Management

**Image Storage**:
- Images from tweets stored in Cloud Storage
- Maximum 100MB total per user
- FIFO cleanup policy when limit approached:
  - Oldest images deleted first
  - Notification when approaching limit (at 80MB)
- Video content: links only (no local storage)

**Offline Behavior**:
- PWA works offline for viewing cached content
- Tweet links won't resolve without internet
- Sync operations require internet connectivity

### 4.10 Cost Monitoring & Management

**Cost Tracking**:
- Track three cost categories:
  - Gemini API calls (categorization, matching, story generation)
  - Cloud Run compute time
  - Cloud Storage (Firestore + images)
- Real-time cost calculation stored in `/costTracking` collection
- Aggregated by month

**User Controls**:
- Configurable spending cap (per user)
- Push notification when reaching percentage thresholds:
  - 50% of cap
  - 80% of cap
  - 100% of cap (operations paused)
- When cap reached:
  - Story generation paused
  - Sync operations allowed (but no categorization)
  - User can increase cap or wait for next month

**Cost Display**:
- Dashboard showing current month spending
- Breakdown by category (API, compute, storage)
- Projection based on current usage rate

## 5. Technical Implementation Details

### 5.1 LLM Integration (Google Gemini)

**Model Selection Strategy**:
- **Gemini 1.5 Flash**:
  - Initial categorization (bootstrap)
  - Category matching for new tweets
  - Category split detection
- **Gemini 1.5 Pro**:
  - Story generation (requires higher quality)
  - Story regeneration with user suggestions
  - Complex category definition analysis

**Prompt Engineering**:

**Initial Categorization Prompt**:
```
You are analyzing a collection of bookmarked tweets to identify major themes and topics.

Tweets:
[JSON array of tweets with content, author, date]

Task:
1. Identify 5-15 distinct categories that group these tweets by topic
2. Ensure each category has at least 3 tweets
3. For each category, generate:
   - A clear, concise name
   - A structured definition in this YAML format:
     ```yaml
     name: "Category Name"
     description: "Clear description of what this category covers"
     themes:
       - Theme 1
       - Theme 2
     keywords:
       - Keyword 1
       - Keyword 2
     ```
4. Assign tweets to categories (tweets can belong to multiple categories)

Output as JSON:
{
  "categories": [...],
  "assignments": [{"tweetId": "...", "categoryIds": [...], "confidence": 0.95}, ...]
}
```

**Category Matching Prompt**:
```
You are determining if a new tweet matches existing categories.

New Tweet:
[Tweet content and metadata]

Existing Categories:
[Array of category definitions in YAML]

Task:
For each category, calculate confidence (0-1) that this tweet belongs.
Only include matches with confidence > 0.8.

Output as JSON:
{
  "matches": [{"categoryId": "...", "confidence": 0.92, "reasoning": "..."}, ...]
}
```

**Story Generation Prompt (Fresh)**:
```
You are a thought leader writing an analytical narrative about a topic based on collected insights.

Category: [Category name and definition]

Tweets: [Chronologically ordered tweets with metadata]

Task:
Write a thought leadership narrative that:
1. Synthesizes the main themes and ideas
2. Identifies trends and patterns in the discourse
3. Analyzes how thinking has evolved over time
4. Draws meaningful conclusions
5. Makes predictions about future developments
6. Uses inline markdown links to reference specific tweets as evidence
7. Maintains an objective, analytical tone

Format:
- Markdown with embedded links: [key phrase](tweet_url)
- 3-5 paragraphs of narrative
- Conclude with "## Referenced Tweets" section (empty - will be populated by system)

Output the markdown narrative only.
```

**Story Generation Prompt (Continuous)**:
```
You are updating a thought leadership narrative with new insights.

Category: [Category name and definition]

Previous Story Version:
[Last committed story]

New Tweets Since Last Version:
[Tweets added since last version]

All Tweets in Category:
[Complete tweet list for reference]

Task:
Update the narrative to incorporate the new tweets while maintaining continuity.
Preserve the existing structure and flow, but integrate new insights.
Note how the discourse has evolved since the previous version.

[Same formatting requirements as fresh version]

Output the updated markdown narrative only.
```

**Story Generation Prompt (Manual with Suggestion)**:
```
You are regenerating a thought leadership narrative with specific guidance.

Category: [Category name and definition]

All Tweets: [Complete tweet list]

User Guidance: "[User's suggestion]"

Task:
Write a thought leadership narrative following the user's guidance while maintaining analytical quality.

[Same formatting requirements as fresh version]

Output the markdown narrative only.
```

### 5.2 Cloud Run Backend

**Endpoints**:

```
POST /api/auth/google
- Authenticate with Google Sign-In
- Create/retrieve user document in Firestore
- Return session token

POST /api/sync/upload
- Accept Twitter export ZIP file
- Extract bookmarks.js
- Create job document for tracking
- Process tweets asynchronously
- Return job ID

GET /api/sync/status/{jobId}
- Return job progress and status
- Client polls or uses Firestore listener

POST /api/categories/bootstrap
- Trigger initial categorization
- Create job for tracking
- Return job ID

POST /api/categories/{categoryId}/update-definition
- Validate new definition YAML/JSON
- Update Firestore
- Optionally trigger re-evaluation

POST /api/categories/{categoryId}/re-evaluate
- Re-match all tweets against updated definition
- Trigger story regeneration if assignments change
- Return job ID

POST /api/categories/{categoryId}/split
- Accept split suggestion (new category names and tweet assignments)
- Create new categories
- Preserve original category history
- Generate initial stories for new categories
- Return job ID

POST /api/categories/merge
- Accept array of category IDs to merge
- Create merged category
- Preserve individual histories
- Generate initial story for merged category
- Return job ID

POST /api/stories/generate/{categoryId}
- Generate fresh and continuous versions
- Store both as pending versions
- Return both version IDs

POST /api/stories/commit
- User selects which version to commit
- Mark as current version
- Return success

POST /api/stories/regenerate/{categoryId}
- Accept optional user suggestion
- Generate new story with suggestion
- Commit directly
- Return version ID

GET /api/costs/current
- Return current month cost breakdown
- Include spending cap and percentage used

POST /api/costs/update-cap
- Update user's spending cap
- Return updated settings
```

**Background Jobs**:
- All long-running operations processed as background jobs
- Job document tracks progress in Firestore
- Frontend subscribes to job document for real-time updates
- Jobs can be cancelled by updating job status to 'cancelled'

**Error Handling**:
- All API calls return standardized error format:
  ```json
  {
    "error": "error_code",
    "message": "Human-readable message",
    "details": {...}
  }
  ```
- Failed jobs store error in job document
- User must manually retry failed operations

### 5.3 Rate Limiting & Scaling

**Gemini API Rate Limits**:
- Implement exponential backoff for rate limit errors
- Queue requests during high load
- Priority system:
  1. User-initiated actions (manual regeneration)
  2. Story generation
  3. Category matching
  4. Background re-evaluation

**Cloud Run Scaling**:
- Auto-scale based on request volume
- Initially configured for single user (min instances: 0)
- Can scale to handle multiple concurrent users
- Timeout: 10 minutes for long-running jobs

### 5.4 Data Migration & Backup

**User Data Export**:
- Endpoint: `GET /api/export/all`
- Returns ZIP file containing:
  - All tweets (JSON)
  - All categories (JSON with definitions)
  - All story versions (JSON)
  - Downloaded images
- User can download for local backup

**Data Import** (future feature):
- Accept previously exported ZIP
- Restore to same or different account
- Useful for account migration

## 6. User Flows

### 6.1 First-Time User Flow

```
1. Visit PWA URL → Login page
2. Click "Sign in with Google"
3. Authorize application
4. Welcome screen with instructions:
   "Welcome to X Stories! To get started:
   1. Request your Twitter data export (Settings → Download archive)
   2. Wait for email from Twitter (~24 hours)
   3. Upload the ZIP file here"
5. User uploads ZIP file
6. Processing screen:
   - "Extracting tweets... 100% complete"
   - "Creating categories... 45% complete"
   - "Generating stories... 3/12 complete"
   - [Cancel button available]
7. Complete! → Overview page with categories
```

### 6.2 Regular Sync Flow

```
1. User opens PWA (any time after initial setup)
2. Clicks "Sync New Bookmarks" button
3. Uploads new Twitter export
4. Processing screen:
   - "Processing new tweets... 12/20 complete"
   - "Matching to categories..."
   - "Generating story updates... 2/5 complete"
5. For categories with updates:
   - Side-by-side view of fresh vs. continuous versions
   - User selects preferred version
   - Story timeline updated
6. Return to overview (updated categories show at top)
```

### 6.3 Category Exploration Flow

```
1. User clicks category card from overview
2. Category detail page loads:
   - Current story displayed
   - Timeline slider at top
   - Tweet list at bottom
3. User drags timeline slider
   - Story smoothly transitions to selected version
   - Metadata shows: "Version 4 - Feb 15, 2024 - Added 8 tweets"
4. User scrolls to tweet list
   - Clicks tweet card → opens Twitter in new tab
5. User clicks "Edit Category" button
   - Modal with YAML editor
   - Makes changes → Save
   - Prompt: "Re-evaluate all tweets? This will regenerate the story."
   - Confirms → Processing
6. User sees "Regenerate Story" button
   - Clicks → Text input appears for suggestion
   - Enters: "Focus on environmental impact"
   - Confirms → Processing
   - New version appears in timeline
```

### 6.4 Category Management Flow

```
1. User notices split suggestion badge on category card
2. Clicks category → Detail page shows:
   "This category could be split into:
   - AI Safety Research (42 tweets)
   - AI Capabilities (38 tweets)"
3. User clicks "Accept Split"
4. Processing:
   - New categories created
   - Tweets redistributed
   - Stories generated for new categories
5. Original "AI Research" category archived
   - History preserved
   - Accessible via "Show Archived" toggle
```

## 7. Edge Cases & Special Scenarios

### 7.1 Initial Bootstrap with <100 Tweets
- If user has fewer than 45 tweets (15 categories × 3 minimum), system creates fewer categories
- Minimum 1 category (if at least 3 tweets total)
- If <3 tweets total: error message with instructions to bookmark more content

### 7.2 No Category Matches for New Tweets
- New tweets that don't match any category (below 80% threshold) are silently ignored
- User can manually add ignored tweets to categories via category management
- Future enhancement: "Unmatched Tweets" section for manual review

### 7.3 Rapid Consecutive Syncs
- If user syncs while previous sync still processing:
  - Queue new sync to start after current completes
  - Show notification: "Sync queued - will process after current sync"

### 7.4 Spending Cap Reached Mid-Operation
- If cap reached during story generation:
  - Complete current story generation (don't leave partial)
  - Pause subsequent generations
  - Show notification with option to increase cap

### 7.5 Very Large Tweet Collections
- If user has >1000 tweets at bootstrap:
  - Warn about processing time and costs
  - Option to process most recent N tweets only
  - Or proceed with full processing (with estimated cost)

### 7.6 Category with Very Few Updates
- Category with only 3 tweets that never grows:
  - Story still generated (from 3 tweets)
  - No evolution narrative (only 1 version exists)
  - Not archived unless explicitly stale (6+ months)

### 7.7 Network Interruption During Sync
- Background job continues on server
- Client reconnects and resumes progress tracking via Firestore listener
- If upload interrupted: user must restart upload

### 7.8 Thread Context Handling
- If multiple tweets from same thread are bookmarked:
  - Store thread context in metadata
  - Story generation prompt includes thread relationships
  - Could reference as "in a thread about X, author argues..."

## 8. Future Enhancements (Out of Scope for V1)

### 8.1 Option C Sync (Bookmarklet)
- JavaScript bookmarklet for faster ongoing syncs
- User runs while viewing Twitter bookmarks page
- Scrapes visible tweets and sends to API

### 8.2 Search & Filtering
- Full-text search across stories and tweets
- Filter categories by tweet count, recency, status
- Search within specific category

### 8.3 Story Diff View
- Highlight changes between story versions
- Show added/removed sections
- Track how specific insights evolved

### 8.4 Multi-Language Support
- Detect primary language per category
- Generate stories in matching language
- Support for mixed-language tweet collections

### 8.5 Collaborative Features
- Share categories with other users
- Collaborative story curation
- Community-driven category definitions

### 8.6 Export Formats
- PDF export of stories
- Email digest of weekly updates
- RSS feed for category updates

### 8.7 Advanced Analytics
- Identify most influential tweets (referenced frequently in stories)
- Track topic emergence over time
- Visualize category relationships

### 8.8 Automatic Periodic Sync
- Option for daily/weekly automatic syncs
- Requires OAuth integration with Twitter API (cost consideration)

## 9. Success Metrics

### 9.1 User Engagement
- Daily active usage (viewing stories)
- Average time spent per session
- Number of manual story regenerations (indicates value)
- Category management actions (edits, splits, merges)

### 9.2 System Performance
- Average bootstrap time (target: <5 minutes for 100 tweets)
- Story generation time (target: <30 seconds per story)
- API error rate (target: <1%)
- Cost per user per month (target: <$5 for moderate usage)

### 9.3 AI Quality
- User acceptance rate of dual-version stories (fresh vs. continuous)
- Manual override frequency for category assignments
- Split suggestion acceptance rate

## 10. Development Phases

### Phase 1: MVP (Core Features)
- [ ] Authentication (Google Sign-In)
- [ ] Twitter export upload and parsing
- [ ] Initial categorization (bootstrap)
- [ ] Story generation (fresh only)
- [ ] Category overview and detail views
- [ ] Basic cost tracking

### Phase 2: Versioning & Updates
- [ ] Story version timeline
- [ ] Manual sync for new tweets
- [ ] Dual-version generation (fresh + continuous)
- [ ] Story regeneration with suggestions
- [ ] Category definition editing

### Phase 3: Advanced Management
- [ ] Category splitting
- [ ] Category merging
- [ ] Archive functionality
- [ ] Image storage with cleanup
- [ ] Tweet unbookmarking handling

### Phase 4: Polish & Optimization
- [ ] Cost monitoring notifications
- [ ] Spending caps
- [ ] Progress indicators and cancellation
- [ ] Error handling and retry flows
- [ ] Performance optimization

### Phase 5: Future Enhancements
- [ ] Search and filtering
- [ ] Story diff views
- [ ] Multi-language support
- [ ] Data export/import

---

## Appendix A: Category Definition Schema

```yaml
# Category Definition Format (YAML)
name: string                    # Human-readable category name
description: string             # Clear explanation of category scope
themes:                         # List of sub-themes
  - string
  - string
keywords:                       # Key terms for matching
  - string
  - string
examples:                       # Example tweet IDs (optional)
  - string
exclusions:                     # What this category is NOT about (optional)
  - string
related_categories:             # IDs of related categories (optional)
  - string
```

## Appendix B: Story Version Metadata Schema

```json
{
  "versionId": "uuid",
  "categoryId": "uuid",
  "generatedAt": "2024-12-29T10:30:00Z",
  "tweetCount": 42,
  "tweetIds": ["id1", "id2", ...],
  "generationType": "fresh|continuous|manual",
  "userSuggestion": "Optional user prompt for manual regeneration",
  "changeDescription": "Added 5 new tweets about AI regulation",
  "isCommitted": true,
  "status": "pending|committed|superseded"
}
```

## Appendix C: Cost Estimation

**Assumptions** (initial bootstrap with 100 tweets):
- Gemini 1.5 Flash: $0.01 per 1K tokens (input), $0.03 per 1K tokens (output)
- Gemini 1.5 Pro: $0.30 per 1K tokens (input), $1.20 per 1K tokens (output)
- Cloud Run: $0.00002400 per vCPU-second
- Firestore: $0.18 per GB stored, $0.06 per 100K reads, $0.18 per 100K writes
- Cloud Storage: $0.020 per GB-month

**Initial Bootstrap**:
- Categorization (Flash): ~100K input tokens, ~10K output = $1.30
- 15 story generations (Pro): ~150K input tokens, ~30K output = $81.00
- Firestore writes: ~200 documents = $0.00036
- Storage: ~50MB images = $0.001
- **Total: ~$82**

**Monthly Ongoing** (assuming 20 new tweets/month):
- Category matching (Flash): ~10K tokens = $0.10
- 5 story regenerations (Pro): ~50K input, ~10K output = $27.00
- Firestore operations: ~$0.01
- **Total: ~$27/month**

**Considerations**:
- Dual-version generation doubles story generation costs
- Manual regenerations add variable costs
- These are estimates; actual costs depend on usage patterns
- Recommended initial spending cap: $50/month

---

*Last Updated: 2024-12-29*
*Version: 1.0 - Complete Specification*
