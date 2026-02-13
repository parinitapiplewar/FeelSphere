# Design Document: FeelSphere

## Overview

FeelSphere is an AI-powered emotional wellness platform that uses interactive storytelling to help Indian youth process emotions through culturally familiar narratives. The system architecture consists of three primary layers:

1. **Presentation Layer**: Responsive web/mobile interface with persona-driven UI components
2. **Application Layer**: Story generation engine, emotional pattern detection, safety filtering, and analytics
3. **Data Layer**: Encrypted cloud storage (Firestore) with anonymous user profiles and aggregated metrics

The platform's core innovation lies in its indirect emotional detection approach - instead of asking "Are you depressed?", it asks "Does your chest feel tight?" or "Do you feel heavy?". This bodily-state input, combined with contextual questions and interaction patterns, feeds into an AI model that generates personalized therapeutic narratives featuring culturally rooted personas (grandmother, sibling mentor, neutral guide).

The system applies transactional analysis principles within story structures to help users recognize and shift away from victim-only narratives toward balanced emotional roles. All user data remains anonymous, with institutional dashboards providing only aggregated trend insights.

## Architecture

### System Components

```mermaid
graph TB
    subgraph "Presentation Layer"
        UI[Web/Mobile UI]
        PersonaUI[Persona Interface]
        ChaiUI[Chai Room Interface]
        DashUI[Institution Dashboard]
    end
    
    subgraph "Application Layer"
        API[API Gateway]
        Auth[Anonymous Auth Service]
        StoryEngine[Story Generation Engine]
        EmotionDetector[Emotion Pattern Detector]
        SafetyFilter[Safety & Crisis Filter]
        Analytics[Analytics Engine]
        Moderator[Content Moderator]
    end
    
    subgraph "AI Services"
        Gemini[Gemini AI Model]
        NLP[Sentiment Analyzer]
        PatternRecog[Pattern Recognition]
    end
    
    subgraph "Data Layer"
        Firestore[(Firestore DB)]
        Cache[Redis Cache]
        Storage[Cloud Storage]
    end
    
    UI --> API
    PersonaUI --> API
    ChaiUI --> API
    DashUI --> API
    
    API --> Auth
    API --> StoryEngine
    API --> EmotionDetector
    API --> SafetyFilter
    API --> Analytics
    API --> Moderator
    
    StoryEngine --> Gemini
    EmotionDetector --> NLP
    EmotionDetector --> PatternRecog
    SafetyFilter --> NLP
    Moderator --> NLP
    
    Auth --> Firestore
    StoryEngine --> Firestore
    EmotionDetector --> Firestore
    Analytics --> Firestore
    Moderator --> Firestore
    
    StoryEngine --> Cache
    Analytics --> Cache
```

### Data Flow

**User Story Session Flow:**
1. User provides contextual and bodily-state responses
2. Emotion Pattern Detector analyzes inputs using NLP and pattern recognition
3. Safety Filter screens for crisis indicators
4. If crisis detected: Display safety resources and pause flow
5. If safe: Story Engine generates personalized narrative using Gemini
6. User interacts with story branches and makes choices
7. Reflection prompts capture user insights
8. Emotional journey data stored encrypted in Firestore

**Institutional Analytics Flow:**
1. Analytics Engine aggregates anonymous user data
2. Pattern Recognition identifies emotional trends and role distributions
3. Trend Dashboard presents visualizations without individual identifiers
4. Institution Users export anonymized reports

## Components and Interfaces

### 1. Anonymous Authentication Service

**Purpose**: Generate and manage anonymous user identifiers without collecting PII.

**Interface**:
```typescript
interface AnonymousAuthService {
  // Generate a new anonymous user ID
  createAnonymousUser(): Promise<AnonymousUser>
  
  // Retrieve user session by anonymous ID
  getUser(anonymousId: string): Promise<AnonymousUser | null>
  
  // Validate anonymous session token
  validateSession(token: string): Promise<boolean>
  
  // Delete user and all associated data
  deleteUser(anonymousId: string): Promise<void>
}

interface AnonymousUser {
  anonymousId: string
  sessionToken: string
  createdAt: Date
  lastActive: Date
  preferences: UserPreferences
}

interface UserPreferences {
  selectedPersona: 'grandmother' | 'sibling' | 'neutral'
  languagePreference: string
  accessibilitySettings: AccessibilitySettings
}
```

### 2. Emotion Pattern Detector

**Purpose**: Analyze user inputs to detect emotional patterns without clinical labeling.

**Interface**:
```typescript
interface EmotionPatternDetector {
  // Analyze contextual and bodily-state inputs
  analyzeInputs(inputs: UserInputs): Promise<EmotionalPattern>
  
  // Extract sentiment from text descriptions
  extractSentiment(text: string): Promise<SentimentAnalysis>
  
  // Detect drama triangle role patterns
  detectRolePatterns(narrative: string): Promise<RolePattern>
  
  // Track emotional trajectory over time
  trackEmotionalJourney(userId: string): Promise<EmotionalJourney>
}

interface UserInputs {
  contextualResponses: string[]
  bodilyStateDescriptions: string[]
  interactionTiming: InteractionMetrics
  previousChoices: StoryChoice[]
}

interface EmotionalPattern {
  primaryTheme: string
  intensityLevel: number // 1-10 scale
  bodilyManifestations: string[]
  contextualTriggers: string[]
  suggestedNarrativeThemes: string[]
}

interface SentimentAnalysis {
  emotionalTone: string[]
  valence: number // -1 to 1
  arousal: number // 0 to 1
  dominance: number // 0 to 1
}

interface RolePattern {
  currentRole: 'victim' | 'rescuer' | 'persecutor' | 'balanced'
  roleHistory: RoleShift[]
  balanceScore: number // 0-100
}

interface InteractionMetrics {
  responseTime: number[]
  pauseDuration: number[]
  engagementLevel: number
}
```

### 3. Story Generation Engine

**Purpose**: Create personalized interactive narratives using AI that embed therapeutic patterns.

**Interface**:
```typescript
interface StoryGenerationEngine {
  // Generate a new story based on emotional pattern
  generateStory(pattern: EmotionalPattern, persona: Persona): Promise<Story>
  
  // Generate next story branch based on user choice
  generateBranch(storyId: string, choice: StoryChoice): Promise<StoryBranch>
  
  // Create reflection prompts for story completion
  generateReflectionPrompts(story: Story): Promise<ReflectionPrompt[]>
  
  // Adapt narrative complexity based on engagement
  adaptComplexity(userId: string, currentStory: Story): Promise<Story>
}

interface Story {
  storyId: string
  title: string
  narrative: string
  persona: Persona
  branches: StoryBranch[]
  emotionalThemes: string[]
  therapeuticPatterns: TherapeuticPattern[]
  culturalElements: CulturalElement[]
}

interface StoryBranch {
  branchId: string
  prompt: string
  choices: Choice[]
  narrativeContinuation: string
  emotionalImpact: string
}

interface Choice {
  choiceId: string
  text: string
  roleImplication: 'victim' | 'rescuer' | 'persecutor' | 'balanced'
  emotionalDirection: string
}

interface Persona {
  type: 'grandmother' | 'sibling' | 'neutral'
  name: string
  voiceTone: string
  culturalContext: string
  guidanceStyle: string
}

interface TherapeuticPattern {
  patternType: 'transactional_analysis' | 'reframing' | 'validation'
  application: string
  expectedOutcome: string
}
```

### 4. Safety Filter and Crisis Detection

**Purpose**: Screen content for harmful patterns and detect crisis indicators requiring intervention.

**Interface**:
```typescript
interface SafetyFilter {
  // Screen user input for crisis indicators
  screenInput(text: string): Promise<SafetyAssessment>
  
  // Screen generated story content for harmful elements
  screenStoryContent(story: Story): Promise<ContentSafety>
  
  // Get appropriate crisis resources based on detected issue
  getCrisisResources(assessment: SafetyAssessment): Promise<CrisisResource[]>
  
  // Log crisis incident while maintaining anonymity
  logCrisisIncident(userId: string, assessment: SafetyAssessment): Promise<void>
}

interface SafetyAssessment {
  isCrisis: boolean
  crisisType: 'self_harm' | 'suicidal_ideation' | 'severe_distress' | 'none'
  severityLevel: number // 1-10
  recommendedAction: 'immediate_intervention' | 'resources' | 'continue'
  detectedPhrases: string[]
}

interface ContentSafety {
  isSafe: boolean
  concerns: string[]
  modifications: string[]
}

interface CrisisResource {
  resourceType: 'helpline' | 'text_support' | 'emergency_contact'
  name: string
  contactInfo: string
  description: string
  culturallyRelevant: boolean
}
```

### 5. Chai Room (Peer Storytelling) Service

**Purpose**: Manage anonymous peer storytelling spaces with content moderation.

**Interface**:
```typescript
interface ChaiRoomService {
  // Get available themed storytelling rooms
  getAvailableRooms(): Promise<ChaiRoom[]>
  
  // Submit a story to a room (with moderation)
  submitStory(roomId: string, story: PeerStory): Promise<SubmissionResult>
  
  // Get stories from a room
  getRoomStories(roomId: string, limit: number): Promise<PeerStory[]>
  
  // Submit supportive response to a story
  respondToStory(storyId: string, response: string): Promise<ResponseResult>
  
  // Report inappropriate content
  reportContent(storyId: string, reason: string): Promise<void>
}

interface ChaiRoom {
  roomId: string
  theme: string
  description: string
  emotionalFocus: string[]
  activeStories: number
  culturalContext: string
}

interface PeerStory {
  storyId: string
  roomId: string
  content: string
  timestamp: Date
  supportiveResponses: number
  emotionalThemes: string[]
  moderationStatus: 'pending' | 'approved' | 'rejected'
}

interface SubmissionResult {
  success: boolean
  storyId?: string
  moderationStatus: 'pending' | 'approved' | 'rejected'
  message: string
}
```

### 6. Analytics and Trend Dashboard

**Purpose**: Provide aggregated emotional trend insights for institutional users.

**Interface**:
```typescript
interface AnalyticsEngine {
  // Get aggregated emotional trends for a time period
  getEmotionalTrends(institutionId: string, timeRange: TimeRange): Promise<TrendData>
  
  // Get drama triangle role distribution
  getRoleDistribution(institutionId: string): Promise<RoleDistribution>
  
  // Get engagement metrics
  getEngagementMetrics(institutionId: string): Promise<EngagementMetrics>
  
  // Export anonymized report
  exportReport(institutionId: string, format: 'pdf' | 'csv'): Promise<Report>
  
  // Get crisis detection statistics
  getCrisisStatistics(institutionId: string): Promise<CrisisStatistics>
}

interface TrendData {
  emotionalThemes: ThemePrevalence[]
  trajectoryChanges: TrajectoryData[]
  vocabularyGrowth: VocabularyMetrics
  copingStrategyAdoption: StrategyMetrics
}

interface ThemePrevalence {
  theme: string
  prevalence: number // percentage
  trend: 'increasing' | 'decreasing' | 'stable'
  timeSeriesData: DataPoint[]
}

interface RoleDistribution {
  victim: number
  rescuer: number
  persecutor: number
  balanced: number
  shiftPatterns: RoleShiftPattern[]
}

interface EngagementMetrics {
  activeUsers: number
  averageSessionDuration: number
  storyCompletionRate: number
  reflectionEngagementRate: number
  chaiRoomParticipation: number
  returnUserRate: number
}

interface CrisisStatistics {
  totalIncidents: number
  incidentTypes: Record<string, number>
  responseTime: number
  resourceAccessRate: number
}
```

## Data Models

### User Profile (Anonymous)

```typescript
interface UserProfile {
  anonymousId: string // Primary key
  sessionToken: string // Encrypted
  createdAt: Date
  lastActive: Date
  preferences: UserPreferences
  emotionalJourney: EmotionalJourneyData
  engagementHistory: EngagementRecord[]
  // NO PII: no name, email, phone, location
}

interface EmotionalJourneyData {
  sessions: SessionRecord[]
  rolePatternHistory: RolePattern[]
  emotionalVocabularyGrowth: string[]
  copingStrategies: string[]
  overallTrajectory: TrajectoryPoint[]
}

interface SessionRecord {
  sessionId: string
  timestamp: Date
  emotionalPattern: EmotionalPattern
  storyId: string
  choicesMade: StoryChoice[]
  reflections: string[]
  completionStatus: 'completed' | 'partial' | 'abandoned'
}
```

### Story Data

```typescript
interface StoryData {
  storyId: string // Primary key
  userId: string // Foreign key to UserProfile
  generatedAt: Date
  persona: Persona
  narrative: string
  branches: StoryBranch[]
  userChoices: StoryChoice[]
  emotionalThemes: string[]
  therapeuticPatterns: TherapeuticPattern[]
  completionStatus: 'in_progress' | 'completed'
}

interface StoryChoice {
  choiceId: string
  branchId: string
  selectedOption: string
  timestamp: Date
  roleImplication: string
}
```

### Chai Room Data

```typescript
interface ChaiRoomData {
  roomId: string // Primary key
  theme: string
  description: string
  createdAt: Date
  stories: PeerStoryData[]
  moderationQueue: ModerationItem[]
}

interface PeerStoryData {
  storyId: string // Primary key
  roomId: string // Foreign key
  content: string // Encrypted
  timestamp: Date
  moderationStatus: 'pending' | 'approved' | 'rejected'
  supportiveResponses: ResponseData[]
  emotionalThemes: string[]
  // NO user identifier - completely anonymous
}

interface ModerationItem {
  itemId: string
  contentType: 'story' | 'response'
  content: string
  submittedAt: Date
  moderationStatus: 'pending' | 'approved' | 'rejected'
  moderatorNotes: string
}
```

### Institutional Analytics Data

```typescript
interface InstitutionData {
  institutionId: string // Primary key
  institutionType: 'school' | 'college' | 'ngo' | 'counseling_center'
  aggregatedMetrics: AggregatedMetrics
  accessPermissions: string[]
  reportHistory: Report[]
}

interface AggregatedMetrics {
  timeRange: TimeRange
  totalSessions: number
  emotionalThemes: ThemePrevalence[]
  roleDistribution: RoleDistribution
  engagementMetrics: EngagementMetrics
  crisisStatistics: CrisisStatistics
  // All data aggregated - no individual user tracking
}
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Anonymous Profile Generation

*For any* profile creation request, the system should generate a unique anonymous identifier without requiring or storing personally identifiable information (name, email, phone number).

**Validates: Requirements 1.2, 8.5**

### Property 2: Profile Data Encryption

*For any* completed user onboarding, the stored profile data should be encrypted at rest in the database.

**Validates: Requirements 1.4, 8.1**

### Property 3: User Preference Round-Trip

*For any* user profile with stored preferences, retrieving the profile by anonymous ID should return the same preferences that were originally saved.

**Validates: Requirements 1.5**

### Property 4: Emotional Pattern Extraction

*For any* bodily sensation description provided by a user, the Sentiment Analyzer should produce an EmotionalPattern output containing emotional themes and intensity.

**Validates: Requirements 2.3**

### Property 5: Multi-Dimensional Emotion Detection

*For any* set of user inputs containing contextual responses, bodily states, and interaction timing, the resulting EmotionalPattern should reflect all three input dimensions.

**Validates: Requirements 2.4**

### Property 6: No Clinical Labels in UI

*For any* UI display of emotional patterns or progress visualizations, the displayed text should not contain clinical diagnostic terms (e.g., "depression", "anxiety disorder", "PTSD", "bipolar").

**Validates: Requirements 2.5, 5.3**

### Property 7: Culturally-Rooted Story Generation

*For any* EmotionalPattern input to the Story Engine, the generated narrative should contain culturally relevant elements (Indian cultural references, familiar scenarios, appropriate metaphors).

**Validates: Requirements 3.1**

### Property 8: Persona Incorporation in Stories

*For any* story generated with a selected Persona, the narrative text should feature that persona's name and voice characteristics.

**Validates: Requirements 3.2**

### Property 9: Story Branch Existence

*For any* generated story presented to users, it should contain at least one StoryBranch with multiple Choice options.

**Validates: Requirements 3.3**

### Property 10: Balanced Role Encouragement

*For any* generated story, it should contain at least one Choice option that has a 'balanced' roleImplication (not exclusively victim, rescuer, or persecutor roles).

**Validates: Requirements 3.4**

### Property 11: Universal Content Safety Screening

*For any* content that will be displayed to users (generated stories or user-submitted Chai Room posts), it must pass through the Safety Filter before being shown.

**Validates: Requirements 3.5, 6.3**

### Property 12: Story Adaptation to User Choices

*For any* user choice made at a story branch, the next generated branch should reference or reflect that choice in its narrative content.

**Validates: Requirements 3.6**

### Property 13: Crisis Language Detection

*For any* user input containing crisis indicators (self-harm phrases, suicidal ideation keywords, severe distress language), the Safety Filter should detect it and return isCrisis: true.

**Validates: Requirements 4.1**

### Property 14: Crisis Resource Display

*For any* detected crisis (SafetyAssessment with isCrisis: true), the platform should immediately display crisis resources including both text-based and voice helpline options.

**Validates: Requirements 4.2, 4.4**

### Property 15: Anonymous Crisis Logging

*For any* crisis detection event, a log entry should be created that contains the crisis type and severity but does not contain the user's anonymous ID in plaintext (should be hashed or encrypted).

**Validates: Requirements 4.3**

### Property 16: Crisis Flow Pause

*For any* crisis intervention, the story flow should not advance to the next branch until the user acknowledges the safety information.

**Validates: Requirements 4.5**

### Property 17: Reflection Prompt Presentation

*For any* completed StoryBranch, the platform should present at least one ReflectionPrompt to the user.

**Validates: Requirements 5.1**

### Property 18: Reflection Storage Round-Trip

*For any* reflection response submitted by a user, retrieving the user's EmotionalJourney should include that reflection in the session records.

**Validates: Requirements 5.2**

### Property 19: Role Shift Detection

*For any* user with multiple story sessions, the platform should track Drama Triangle role patterns and detect shifts between victim, rescuer, persecutor, and balanced roles over time.

**Validates: Requirements 5.4**

### Property 20: Vocabulary and Strategy Growth Tracking

*For any* user with more than three sessions, the journey visualization should display metrics for emotional vocabulary growth and coping strategy adoption.

**Validates: Requirements 5.5**

### Property 21: Chai Room Story Anonymity

*For any* story submitted to a Chai Room, the stored PeerStoryData should not contain any linkage to the submitter's UserProfile anonymous ID.

**Validates: Requirements 6.2**

### Property 22: Conversational Story Formatting

*For any* peer story displayed in a Chai Room, the rendered text should use conversational formatting (short paragraphs, informal tone, culturally familiar expressions).

**Validates: Requirements 6.4**

### Property 23: Response Validation

*For any* response submitted to a peer story, supportive responses should be accepted and harmful responses (containing abuse, triggers, or invalidation) should be rejected by the Safety Filter.

**Validates: Requirements 6.5**

### Property 24: Dashboard Anonymity

*For any* Trend Dashboard display accessed by an Institution User, the data should be aggregated and should not contain individual user anonymous IDs or identifiable patterns.

**Validates: Requirements 7.1**

### Property 25: Comprehensive Trend Metrics

*For any* trend dashboard view, it should include emotional theme prevalence, Drama Triangle role distributions, and engagement metrics.

**Validates: Requirements 7.2**

### Property 26: Time-Series Visualization

*For any* trend analysis display, it should include time-series charts showing emotional trajectory changes over the selected time period.

**Validates: Requirements 7.3**

### Property 27: Anonymized Report Export

*For any* institution report export request, the resulting report file should be downloadable and should contain only aggregated, anonymized data (no individual user identifiers).

**Validates: Requirements 7.4**

### Property 28: Crisis and Moderation Metrics

*For any* Trend Dashboard metrics display, it should include crisis detection frequency counts and content moderation success rates.

**Validates: Requirements 7.5**

### Property 29: Data Encryption at Rest

*For any* data written to the Firestore database, it should be encrypted using AES-256 or equivalent industry-standard encryption.

**Validates: Requirements 8.1**

### Property 30: Data Encryption in Transit

*For any* network communication between client and server, it should use HTTPS with TLS 1.2 or higher.

**Validates: Requirements 8.2**

### Property 31: Identifier-Content Separation

*For any* stored user input, the anonymous identifier and emotional content should be stored with separate encryption keys or in separate database collections.

**Validates: Requirements 8.3**

### Property 32: Re-Identification Prevention

*For any* aggregated dataset provided to institutions, it should be impossible to reverse-engineer individual user identities using k-anonymity (k >= 5) or differential privacy techniques.

**Validates: Requirements 8.4**

### Property 33: Data Deletion Compliance

*For any* user data deletion request, all associated data (profile, sessions, stories, reflections) should be permanently removed from all storage systems within 30 days.

**Validates: Requirements 8.6**

### Property 34: Text Readability

*For any* text content presented to users, it should have a Flesch-Kincaid reading ease score of 60 or higher (8th grade level or easier).

**Validates: Requirements 9.2**

### Property 35: Interaction Feedback

*For any* user interaction (button click, choice selection, form submission), there should be corresponding visual or audio feedback within 200ms.

**Validates: Requirements 9.3**

### Property 36: AI Model Integration

*For any* story generation request, the Story Engine should call the Gemini API and receive a narrative response containing at least 100 characters.

**Validates: Requirements 10.1**

### Property 37: Emotional Pattern Theme Incorporation

*For any* story generated from an EmotionalPattern, the narrative should contain at least one theme keyword from the pattern's suggestedNarrativeThemes.

**Validates: Requirements 10.2**

### Property 38: Transactional Analysis Embedding

*For any* generated story, it should contain identifiable transactional analysis elements (role dynamics, ego states, or transaction patterns).

**Validates: Requirements 10.3**

### Property 39: Adaptive Narrative Complexity

*For any* two users with significantly different engagement levels (high vs low), the stories generated for them should differ in narrative complexity (measured by sentence length, vocabulary diversity, or branch depth).

**Validates: Requirements 10.4**

### Property 40: Responsive Interface Adaptation

*For any* screen size (mobile: 320-480px, tablet: 481-768px, desktop: 769px+), the interface should adapt layout appropriately without horizontal scrolling or content cutoff.

**Validates: Requirements 11.1**

### Property 41: Low-Bandwidth Optimization

*For any* content load operation under simulated low-bandwidth conditions (2G: 50kbps), the initial page load should complete within 10 seconds.

**Validates: Requirements 11.2**

### Property 42: Response Time Performance

*For any* standard user operation (navigation, choice selection, reflection submission), the system should respond within 2 seconds.

**Validates: Requirements 11.3**

### Property 43: Loading Indicator Display

*For any* AI narrative generation operation that takes longer than 500ms, a loading indicator should be visible to the user.

**Validates: Requirements 11.4**

### Property 44: Offline Story Access

*For any* previously loaded story, it should be accessible without network connectivity, and any user interactions should sync to the server when connectivity is restored.

**Validates: Requirements 11.5**

### Property 45: Session Metrics Tracking

*For any* user session, the platform should record session duration, story completion status, and timestamp data.

**Validates: Requirements 12.1**

### Property 46: Engagement Metrics Availability

*For any* analytics query, the system should provide reflection prompt response rates and Chai Room participation counts.

**Validates: Requirements 12.2**

### Property 47: Growth Metrics Calculation

*For any* user with three or more sessions, the system should calculate emotional vocabulary growth (unique emotion words used) and coping strategy adoption (strategies mentioned in reflections).

**Validates: Requirements 12.3**

### Property 48: Drop-Off Point Identification

*For any* story flow with multiple branches, the analytics system should identify which branches have the highest abandonment rates.

**Validates: Requirements 12.4**

### Property 49: Analytics Anonymity

*For any* aggregated engagement metric, individual users should not be identifiable from the data (all metrics should be aggregated across at least 5 users).

**Validates: Requirements 12.5**

## Error Handling

### Input Validation Errors

**Scenario**: User provides invalid or malformed input
- **Detection**: Validate all inputs against expected schemas before processing
- **Response**: Display culturally appropriate error messages without technical jargon
- **Example**: "We couldn't understand that response. Could you try describing how you're feeling in a different way?"

### AI Generation Failures

**Scenario**: Gemini API fails or returns inappropriate content
- **Detection**: Monitor API response codes and content safety scores
- **Response**: Fall back to pre-written story templates that match the emotional pattern
- **Logging**: Log API failures for monitoring and debugging
- **User Experience**: Seamlessly present fallback content without exposing technical errors

### Crisis Detection False Positives

**Scenario**: Safety filter incorrectly flags non-crisis content as crisis
- **Detection**: Track user feedback on crisis interventions
- **Response**: Allow users to dismiss false positive warnings and continue
- **Improvement**: Use feedback to retrain safety models

### Database Connection Failures

**Scenario**: Firestore connection is lost or times out
- **Detection**: Catch database exceptions and connection timeouts
- **Response**: Queue operations locally and retry with exponential backoff
- **User Experience**: Display "Saving..." indicator and confirm when sync completes
- **Fallback**: Allow offline mode for story viewing

### Authentication Token Expiration

**Scenario**: User's anonymous session token expires
- **Detection**: Validate token on each request
- **Response**: Silently refresh token or create new anonymous session
- **Data Preservation**: Maintain user's current story progress during token refresh

### Content Moderation Overload

**Scenario**: Chai Room moderation queue becomes too large
- **Detection**: Monitor queue length and processing time
- **Response**: Temporarily slow down submission acceptance or add automated pre-filtering
- **Notification**: Inform users of longer review times

### Rate Limiting

**Scenario**: User or institution exceeds API rate limits
- **Detection**: Track request frequency per user/institution
- **Response**: Return 429 status with retry-after header
- **User Experience**: Display "Please wait a moment before trying again" message

### Data Export Failures

**Scenario**: Institution report generation fails due to data size or complexity
- **Detection**: Monitor export job status and timeouts
- **Response**: Break large exports into smaller chunks or provide async download links
- **Notification**: Email institution user when report is ready

## Testing Strategy

### Dual Testing Approach

FeelSphere requires both unit testing and property-based testing to ensure comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property tests**: Verify universal properties across all inputs using randomized test data

Together, these approaches provide comprehensive coverage where unit tests catch concrete bugs and property tests verify general correctness across the input space.

### Property-Based Testing Configuration

**Framework Selection**:
- **JavaScript/TypeScript**: Use `fast-check` library for property-based testing
- **Python** (if used for backend services): Use `hypothesis` library

**Test Configuration**:
- Each property test MUST run minimum 100 iterations to ensure adequate randomization coverage
- Each property test MUST include a comment tag referencing the design document property
- Tag format: `// Feature: feelsphere, Property {number}: {property_text}`

**Example Property Test Structure**:

```typescript
import fc from 'fast-check';

// Feature: feelsphere, Property 1: Anonymous Profile Generation
test('anonymous profile generation creates unique IDs without PII', () => {
  fc.assert(
    fc.property(
      fc.record({
        selectedPersona: fc.constantFrom('grandmother', 'sibling', 'neutral'),
        languagePreference: fc.string(),
      }),
      async (preferences) => {
        const profile = await authService.createAnonymousUser(preferences);
        
        // Should have unique anonymous ID
        expect(profile.anonymousId).toBeDefined();
        expect(profile.anonymousId.length).toBeGreaterThan(0);
        
        // Should not contain PII
        expect(profile).not.toHaveProperty('name');
        expect(profile).not.toHaveProperty('email');
        expect(profile).not.toHaveProperty('phone');
      }
    ),
    { numRuns: 100 }
  );
});
```

### Unit Testing Focus Areas

**Specific Examples**:
- Test onboarding flow displays three specific persona options (grandmother, sibling, neutral)
- Test crisis resources include specific helpline numbers
- Test Chai Room interface displays themed rooms

**Edge Cases**:
- Empty or whitespace-only user inputs
- Extremely long text inputs (>10,000 characters)
- Special characters and emoji in bodily sensation descriptions
- Concurrent story generation requests
- Network disconnection during story interaction
- Token expiration during active session

**Error Conditions**:
- Gemini API returns error response
- Database connection timeout
- Invalid anonymous ID lookup
- Malformed emotional pattern data
- Safety filter detects multiple crisis types simultaneously

### Integration Testing

**Component Integration**:
- Test Emotion Pattern Detector → Story Engine pipeline
- Test Safety Filter → Crisis Resource Display flow
- Test User Input → Sentiment Analyzer → Pattern Detection chain
- Test Story Completion → Reflection Prompts → Journey Storage

**External Service Integration**:
- Test Gemini API integration with mock responses
- Test Firestore read/write operations
- Test encryption/decryption round-trips

### Performance Testing

**Load Testing**:
- Simulate 1000 concurrent users accessing stories
- Test Chai Room moderation under high submission volume
- Test dashboard analytics with large datasets (100k+ sessions)

**Response Time Testing**:
- Verify standard operations complete within 2 seconds
- Verify AI generation displays loading indicators after 500ms
- Verify low-bandwidth optimization (10 second load on 2G)

### Security Testing

**Encryption Verification**:
- Verify data at rest is encrypted in Firestore
- Verify all network traffic uses HTTPS/TLS
- Verify anonymous IDs cannot be reverse-engineered

**Privacy Testing**:
- Verify aggregated data cannot identify individual users (k-anonymity k>=5)
- Verify Chai Room posts have no linkage to user profiles
- Verify PII is never collected or stored

**Safety Testing**:
- Test crisis detection with known crisis phrases
- Test content moderation with harmful content examples
- Test false positive handling and user dismissal flow

### Accessibility Testing

**Readability Testing**:
- Verify all user-facing text has Flesch-Kincaid score >= 60
- Test with screen readers for navigation support
- Test with various font sizes and zoom levels

**Responsive Design Testing**:
- Test on mobile devices (320px - 480px width)
- Test on tablets (481px - 768px width)
- Test on desktop (769px+ width)
- Verify no horizontal scrolling or content cutoff

### Cultural Validation Testing

While automated testing covers functional correctness, cultural authenticity requires human validation:

- **Cultural Review**: Have Indian cultural consultants review persona representations, story narratives, and metaphors
- **User Testing**: Conduct usability testing with target demographic (Indian youth 15-28)
- **Language Review**: Verify culturally familiar language and expressions are used appropriately

This human validation complements automated testing to ensure the platform is both functionally correct and culturally appropriate.
