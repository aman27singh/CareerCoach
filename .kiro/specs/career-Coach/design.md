# Design Document: CareerCoach Skill Intelligence Engine

## Overview

CareerCoach is an autonomous AI skill intelligence engine that operates as a continuous feedback loop, analyzing developer skills from multiple sources (resume, GitHub), comparing them against live job market data, and dynamically prioritizing learning recommendations. The system is designed around an agentic architecture where components autonomously trigger re-evaluation cycles based on data changes.

The core innovation is the dynamic Impact Scoring Engine, which uses a mathematical formula to continuously re-rank skill priorities based on four factors: market demand, skill gap severity, career relevance, and current mastery level. Unlike static learning platforms, CareerCoach adapts in real-time to both market shifts and user progress.

### Key Design Principles

1. **Autonomous Operation**: The system operates as an agent that continuously monitors, evaluates, and adjusts without manual intervention
2. **Real Data, Not Self-Reported**: All skill assessments are based on actual artifacts (code, resumes) rather than user claims
3. **Live Market Intelligence**: Job market data is continuously refreshed to reflect current demand
4. **Impact-Driven Prioritization**: Learning recommendations are mathematically optimized for employability impact
5. **Continuous Adaptation**: The system re-ranks priorities whenever data changes (user progress or market shifts)

## Architecture

### System Components

```
┌─────────────────────────────────────────────────────────────────┐
│                       CareerCoach Core                           │
│                                                                   │
│  ┌──────────────────┐      ┌──────────────────┐                │
│  │ Skill Extractor  │      │  Market Intel    │                │
│  │                  │      │     Engine       │                │
│  │ - Resume Parser  │      │ - Job Scraper    │                │
│  │ - GitHub Analyzer│      │ - Skill Extractor│                │
│  │ - Mastery Calc   │      │ - Demand Analyzer│                │
│  └────────┬─────────┘      └────────┬─────────┘                │
│           │                         │                            │
│           └────────┬────────────────┘                            │
│                    │                                             │
│           ┌────────▼─────────┐                                  │
│           │ Impact Scoring   │                                  │
│           │     Engine       │                                  │
│           │ - Score Formula  │                                  │
│           │ - Similarity     │                                  │
│           │ - Career Weight  │                                  │
│           └────────┬─────────┘                                  │
│                    │                                             │
│           ┌────────▼─────────┐                                  │
│           │  Agentic Loop    │                                  │
│           │   Controller     │                                  │
│           │ - Trigger Logic  │                                  │
│           │ - Re-rank Cycle  │                                  │
│           └────────┬─────────┘                                  │
│                    │                                             │
│      ┌─────────────┼─────────────┐                             │
│      │             │             │                              │
│ ┌────▼────┐  ┌────▼────┐  ┌────▼────┐                         │
│ │ Project │  │ Roadmap │  │   XP    │                         │
│ │Evaluator│  │Generator│  │ System  │                         │
│ └─────────┘  └─────────┘  └─────────┘                         │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
         │                    │                    │
         ▼                    ▼                    ▼
    [GitHub API]         [Job Boards]         [User Data Store]
```

### Data Flow

1. **Skill Extraction Phase**:
   - User uploads resume → Resume Parser extracts skills
   - User connects GitHub → GitHub Analyzer scans repositories
   - Mastery Calculator assigns initial mastery levels (0-100)

2. **Market Intelligence Phase**:
   - Job Scraper retrieves 100-200 live listings weekly
   - Skill Extractor parses unstructured job descriptions
   - Demand Analyzer calculates frequency-based demand weights

3. **Impact Scoring Phase**:
   - Impact Scoring Engine receives user skills + market data
   - Calculates: Impact = (Demand × Gap × Relevance) ÷ (Mastery + 1)
   - Applies semantic similarity adjustments
   - Outputs ranked skill priority list

4. **Agentic Loop Phase**:
   - Controller monitors for trigger events (data changes)
   - Executes: diagnose → compare → rank → generate
   - Roadmap Generator creates personalized learning path
   - System waits for next trigger (project eval or market refresh)

5. **Evaluation Phase**:
   - User submits project → Project Evaluator analyzes code
   - Mastery levels updated → Triggers re-ranking cycle
   - XP System awards points → Updates user progress

## Components and Interfaces

### 1. Skill Extractor

**Responsibilities**:
- Parse resumes (PDF, TXT) to extract technical skills
- Analyze GitHub repositories to detect languages, frameworks, tools
- Calculate initial mastery levels based on evidence depth
- Normalize skill names to canonical taxonomy

**Key Interfaces**:

```typescript
interface SkillExtractor {
  extractFromResume(resumeFile: File): Promise<ExtractedSkill[]>;
  extractFromGitHub(githubUsername: string): Promise<ExtractedSkill[]>;
  calculateMastery(skill: string, evidence: Evidence[]): number;
  normalizeSkillName(rawSkill: string): string;
}

interface ExtractedSkill {
  skillName: string;           // Canonical name
  category: SkillCategory;     // Language, Framework, Tool, etc.
  masteryLevel: number;        // 0-100
  evidence: Evidence[];        // Source of detection
  lastUpdated: Date;
}

interface Evidence {
  source: 'resume' | 'github';
  details: string;             // e.g., "Used in 3 repositories"
  weight: number;              // Confidence weight
}

type SkillCategory = 
  | 'Language' 
  | 'Framework' 
  | 'Tool' 
  | 'Cloud' 
  | 'Database' 
  | 'Methodology';
```

**Resume Parsing Algorithm**:
1. Extract text from PDF/TXT using document parser
2. Identify technical skill keywords using NLP/pattern matching
3. Capture context (years of experience, project mentions)
4. Map to canonical skill taxonomy
5. Assign initial mastery based on experience duration

**GitHub Analysis Algorithm**:
1. Fetch all public repositories via GitHub API
2. Analyze language statistics from repository metadata
3. Parse dependency files (package.json, requirements.txt, etc.)
4. Calculate code complexity metrics (lines, commits, contributors)
5. Aggregate evidence across repositories
6. Assign mastery: (repo_count × 20) + (complexity_bonus) capped at 100

### 2. Market Intelligence Engine

**Responsibilities**:
- Scrape 100-200 live job listings from multiple sources
- Extract required/preferred skills from unstructured text
- Calculate demand weights based on skill frequency
- Refresh data weekly or on-demand
- Track demand trends over time

**Key Interfaces**:

```typescript
interface MarketIntelligenceEngine {
  collectJobListings(count: number): Promise<JobListing[]>;
  extractSkills(jobDescription: string): Promise<string[]>;
  calculateDemandWeights(): Promise<Map<string, DemandWeight>>;
  refreshMarketData(): Promise<void>;
  getTrendAnalysis(skill: string): TrendIndicator;
}

interface JobListing {
  id: string;
  title: string;
  company: string;
  description: string;
  requiredSkills: string[];
  preferredSkills: string[];
  scrapedAt: Date;
}

interface DemandWeight {
  skill: string;
  weight: number;              // 0-100 normalized
  frequency: number;           // Raw count
  trend: TrendIndicator;       // Rising, Stable, Declining
  lastUpdated: Date;
}

type TrendIndicator = 'rising' | 'stable' | 'declining';
```

**Demand Calculation Algorithm**:
1. Count skill mentions across all job listings
2. Weight required skills 2x vs preferred skills
3. Normalize to 0-100 scale: (skill_count / max_count) × 100
4. Compare with previous week to determine trend
5. Store historical data for trend analysis

### 3. Impact Scoring Engine

**Responsibilities**:
- Calculate dynamic impact scores for all skills
- Apply semantic similarity adjustments
- Weight skills by career relevance
- Trigger re-ranking when inputs change

**Key Interfaces**:

```typescript
interface ImpactScoringEngine {
  calculateImpactScore(
    skill: string,
    userMastery: number,
    demandWeight: number,
    careerRelevance: number
  ): number;
  
  calculateSemanticSimilarity(skill1: string, skill2: string): number;
  adjustGapForSimilarity(skill: string, userSkills: ExtractedSkill[]): number;
  rankSkillsByImpact(skills: string[]): RankedSkill[];
}

interface RankedSkill {
  skill: string;
  impactScore: number;
  demandWeight: number;
  userMastery: number;
  gapSeverity: number;
  careerRelevance: number;
  rank: number;
}
```

**Impact Score Formula**:

```
Impact Score = (Demand_Weight × Gap_Severity × Career_Relevance) ÷ (Mastery_Level + 1)

Where:
- Demand_Weight: 0-100 (from market analysis)
- Gap_Severity: 0-100 (adjusted for semantic similarity)
- Career_Relevance: 0-1 (based on target role)
- Mastery_Level: 0-100 (user's current level)
- +1 prevents division by zero
```

**Gap Severity Calculation**:

```
Base_Gap = 100 - Mastery_Level

Similarity_Adjustment = max(
  Semantic_Similarity(target_skill, user_skill) 
  for user_skill in user_skills
)

Adjusted_Gap = Base_Gap × (1 - 0.3 × Similarity_Adjustment)
```

**Semantic Similarity**:
- Use embedding-based similarity (e.g., sentence transformers)
- Skills in same category get baseline similarity boost
- Framework-language pairs get relationship bonus (React ↔ JavaScript)
- Return score 0-1

### 4. Agentic Loop Controller

**Responsibilities**:
- Monitor trigger events (data changes, time-based)
- Execute complete diagnosis-to-roadmap cycle
- Maintain state history for audit
- Coordinate between components

**Key Interfaces**:

```typescript
interface AgenticLoopController {
  start(): void;
  stop(): void;
  triggerCycle(reason: TriggerReason): Promise<void>;
  getLoopHistory(): LoopExecution[];
}

interface LoopExecution {
  id: string;
  trigger: TriggerReason;
  startTime: Date;
  endTime: Date;
  changes: ChangeLog[];
  status: 'success' | 'failed';
}

type TriggerReason = 
  | 'user_skill_update'
  | 'market_data_refresh'
  | 'project_evaluation'
  | 'manual_trigger'
  | 'scheduled';

interface ChangeLog {
  skill: string;
  previousRank: number;
  newRank: number;
  reason: string;
}
```

**Loop Execution Sequence**:

1. **Diagnose**: Get current user skill profile
2. **Compare**: Fetch latest market demand data
3. **Rank**: Calculate impact scores for all skills
4. **Generate**: Create/update personalized roadmap
5. **Log**: Record changes and notify user if significant
6. **Wait**: Listen for next trigger event

**Trigger Conditions**:
- User uploads new resume or syncs GitHub
- Weekly market data refresh completes
- Project evaluation updates mastery level
- User manually requests refresh
- Scheduled daily check for changes

### 5. Project Evaluator

**Responsibilities**:
- Analyze submitted GitHub repositories
- Assess code quality and completeness
- Detect implementation of advanced concepts
- Update mastery levels based on evaluation
- Provide actionable feedback

**Key Interfaces**:

```typescript
interface ProjectEvaluator {
  evaluateProject(repoUrl: string): Promise<ProjectEvaluation>;
  checkRequiredConcepts(skill: string, code: CodeAnalysis): ConceptCheck[];
  assessCodeQuality(code: CodeAnalysis): QualityScore;
  updateMasteryLevel(skill: string, evaluation: ProjectEvaluation): number;
}

interface ProjectEvaluation {
  repoUrl: string;
  detectedSkills: string[];
  skillScores: Map<string, SkillScore>;
  overallQuality: number;      // 0-100
  feedback: Feedback[];
  evaluatedAt: Date;
}

interface SkillScore {
  skill: string;
  masteryScore: number;        // 0-100
  conceptsFound: string[];
  conceptsMissing: string[];
  qualityMetrics: QualityMetrics;
}

interface QualityMetrics {
  completeness: number;        // 0-100
  bestPractices: number;       // 0-100
  architecture: number;        // 0-100
  testing: number;             // 0-100
}

interface Feedback {
  skill: string;
  type: 'strength' | 'improvement';
  message: string;
  priority: 'high' | 'medium' | 'low';
}
```

**Evaluation Algorithm**:

1. **Skill Detection**:
   - Clone repository (or fetch via API)
   - Analyze file types and dependencies
   - Identify primary and secondary skills

2. **Concept Checking**:
   - For each skill, load required concept checklist
   - Scan code for concept implementations
   - Examples for React: hooks, context, lifecycle, state management

3. **Quality Assessment**:
   - Completeness: README, tests, documentation
   - Best Practices: linting, formatting, error handling
   - Architecture: separation of concerns, modularity
   - Testing: test coverage, test quality

4. **Mastery Scoring**:
   ```
   Mastery = (Concepts_Found / Total_Concepts) × 0.6 + Quality_Score × 0.4
   ```

5. **Mastery Update**:
   - If new score > current mastery: update to new score
   - If new score < current mastery: take weighted average
   - Trigger agentic loop re-ranking

### 6. Roadmap Generator

**Responsibilities**:
- Generate personalized learning roadmaps
- Prioritize by impact score
- Adjust scope based on time availability
- Include project recommendations
- Adapt roadmap when priorities change

**Key Interfaces**:

```typescript
interface RoadmapGenerator {
  generateRoadmap(params: RoadmapParams): Promise<Roadmap>;
  updateRoadmap(roadmapId: string, changes: RankedSkill[]): Promise<Roadmap>;
  estimateLearningTime(skill: string, currentMastery: number): number;
}

interface RoadmapParams {
  userId: string;
  targetRole: string;
  durationWeeks: number;
  weeklyHours: number;
  rankedSkills: RankedSkill[];
}

interface Roadmap {
  id: string;
  userId: string;
  targetRole: string;
  milestones: Milestone[];
  totalEstimatedHours: number;
  createdAt: Date;
  lastUpdated: Date;
}

interface Milestone {
  id: string;
  skill: string;
  order: number;
  estimatedHours: number;
  targetMastery: number;
  learningResources: Resource[];
  projectRecommendations: Project[];
  status: 'not_started' | 'in_progress' | 'completed';
  completedAt?: Date;
}

interface Resource {
  type: 'course' | 'documentation' | 'tutorial' | 'book';
  title: string;
  url: string;
  difficulty: 'beginner' | 'intermediate' | 'advanced';
}

interface Project {
  title: string;
  description: string;
  difficulty: 'beginner' | 'intermediate' | 'advanced';
  estimatedHours: number;
  skillsDemonstrated: string[];
}
```

**Roadmap Generation Algorithm**:

1. **Skill Selection**:
   - Sort skills by impact score (descending)
   - Calculate total learning hours needed
   - Select top N skills that fit within time budget

2. **Time Estimation**:
   ```
   Hours = Base_Hours[skill] × (1 - Current_Mastery / 100) × Complexity_Factor
   
   Where:
   - Base_Hours: 20-40 hours depending on skill type
   - Current_Mastery: 0-100
   - Complexity_Factor: 0.8-1.5 based on skill difficulty
   ```

3. **Milestone Sequencing**:
   - Order by impact score
   - Apply dependency constraints (e.g., JavaScript before React)
   - Distribute across available weeks

4. **Resource Matching**:
   - Match resources to current mastery level
   - Prefer hands-on tutorials for practical skills
   - Include official documentation

5. **Project Recommendations**:
   - Suggest projects that demonstrate the skill
   - Scale complexity to target mastery level
   - Ensure projects are portfolio-worthy

**Adaptation Logic**:
- When impact scores change by >20%: reorder milestones
- When new high-impact skill emerges: insert into roadmap
- When skill drops in priority: move to end or remove
- Notify user of significant changes

### 7. XP System

**Responsibilities**:
- Award experience points for progress
- Track learning streaks
- Unlock skill tier badges
- Provide motivation through gamification

**Key Interfaces**:

```typescript
interface XPSystem {
  awardXP(userId: string, reason: XPReason, amount: number): Promise<void>;
  calculateXPForMasteryGain(skillDelta: number): number;
  checkStreaks(userId: string): StreakInfo;
  unlockBadges(userId: string): Badge[];
  getUserProgress(userId: string): UserProgress;
}

interface XPReason {
  type: 'mastery_gain' | 'project_completion' | 'streak_bonus' | 'milestone';
  details: string;
}

interface UserProgress {
  totalXP: number;
  level: number;
  currentStreak: number;
  longestStreak: number;
  badges: Badge[];
  recentActivity: Activity[];
}

interface Badge {
  id: string;
  name: string;
  description: string;
  tier: 'bronze' | 'silver' | 'gold' | 'platinum';
  unlockedAt: Date;
}

interface StreakInfo {
  currentStreak: number;
  lastActivityDate: Date;
  streakActive: boolean;
}
```

**XP Calculation**:

```
Mastery XP = Mastery_Delta × 10

Project XP = Base_XP × Quality_Multiplier
  Where:
  - Base_XP = 100
  - Quality_Multiplier = 1.0 + (Quality_Score / 100)

Streak Bonus = Current_Streak × 5 (awarded daily)
```

**Badge Unlocking**:
- Beginner Badge: 10+ mastery in any skill
- Intermediate Badge: 50+ mastery in any skill
- Advanced Badge: 75+ mastery in any skill
- Expert Badge: 90+ mastery in any skill
- Polyglot Badge: 50+ mastery in 5+ skills
- Consistent Learner: 30-day streak

## Data Models

### User Profile

```typescript
interface UserProfile {
  id: string;
  email: string;
  name: string;
  githubUsername?: string;
  resumeUrl?: string;
  targetRole: string;
  weeklyHours: number;
  skills: UserSkill[];
  createdAt: Date;
  lastSyncedAt: Date;
}

interface UserSkill {
  skillName: string;
  masteryLevel: number;
  evidence: Evidence[];
  history: MasteryHistory[];
  lastUpdated: Date;
}

interface MasteryHistory {
  masteryLevel: number;
  timestamp: Date;
  reason: string;
}
```

### Skill Taxonomy

```typescript
interface SkillTaxonomy {
  skills: Map<string, SkillDefinition>;
  aliases: Map<string, string>;        // Variant → Canonical
  categories: SkillCategory[];
}

interface SkillDefinition {
  canonicalName: string;
  category: SkillCategory;
  aliases: string[];
  relatedSkills: string[];
  requiredConcepts: string[];
  baseLearn
ingHours: number;
}
```

### Market Data

```typescript
interface MarketSnapshot {
  id: string;
  snapshotDate: Date;
  jobListings: JobListing[];
  demandWeights: Map<string, DemandWeight>;
  topSkills: string[];
}
```

### Roadmap State

```typescript
interface RoadmapState {
  roadmapId: string;
  userId: string;
  currentMilestone: string;
  completedMilestones: string[];
  lastRerankedAt: Date;
  significantChanges: ChangeLog[];
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Skill Extraction and Normalization Properties

Property 1: Skill name normalization consistency
*For any* skill variant (e.g., "React.js", "ReactJS", "React"), the Skill_Extractor should always map it to the same canonical form, and applying normalization twice should produce the same result as applying it once (idempotence).
**Validates: Requirements 1.4, 4.2, 13.2, 13.3**

Property 2: Extracted skill structure completeness
*For any* resume or GitHub repository, all extracted skills should have valid structure including: canonical name, category, mastery level (0-100), and at least one evidence source.
**Validates: Requirements 1.2, 1.5, 2.6**

Property 3: Skill categorization completeness
*For any* skill in the taxonomy, it should belong to exactly one of the defined categories (Languages, Frameworks, Tools, Cloud Platforms, Databases, Methodologies).
**Validates: Requirements 1.2, 13.4**

Property 4: GitHub language proportion validity
*For any* repository analysis, the sum of all detected language proportions should equal 100%, and each proportion should be non-negative.
**Validates: Requirements 2.2**

Property 5: Mastery aggregation monotonicity
*For any* skill, adding more repositories that demonstrate that skill should never decrease the calculated mastery level.
**Validates: Requirements 2.5**

### Market Intelligence Properties

Property 6: Job collection count bounds
*For any* market data collection cycle, the number of retrieved job listings should be between 100 and 200 inclusive.
**Validates: Requirements 3.1**

Property 7: Job data freshness marking
*For any* job listing, if its timestamp is more than 7 days old, it should be marked as stale.
**Validates: Requirements 3.5**

Property 8: Demand weight normalization
*For any* set of skills after demand analysis, all demand weights should be in the range [0, 100], and the highest-frequency skill should have a weight of 100.
**Validates: Requirements 4.4**

Property 9: Required vs preferred skill weighting
*For any* skill that appears in both required and preferred sections across job listings, the contribution to demand weight from required mentions should be higher than from preferred mentions.
**Validates: Requirements 4.5**

Property 10: Skill frequency accuracy
*For any* skill, its frequency count should exactly match the number of job listings that mention it, and the sum of all frequency counts should equal the total skill mentions across all listings.
**Validates: Requirements 4.3**

### Impact Scoring Properties

Property 11: Impact score formula correctness
*For any* skill with given demand weight, gap severity, career relevance, and user mastery level, the calculated impact score should exactly equal: (Demand × Gap × Relevance) ÷ (Mastery + 1).
**Validates: Requirements 5.1**

Property 12: Mastery inverse relationship
*For any* two scenarios with the same skill where only mastery differs, the scenario with higher mastery should always produce a lower impact score.
**Validates: Requirements 5.3**

Property 13: Impact score recalculation on data change
*For any* change in market demand weights or user mastery levels, all affected impact scores should be recalculated and reflect the new values.
**Validates: Requirements 5.4, 5.5**

Property 14: Career relevance role dependency
*For any* skill, changing the user's target role should result in a different career relevance weight, which should cause the impact score to change.
**Validates: Requirements 5.6, 12.2**

Property 15: Semantic similarity symmetry and bounds
*For any* two skills A and B, the semantic similarity score should be in the range [0, 1], and similarity(A, B) should equal similarity(B, A).
**Validates: Requirements 6.1**

Property 16: Same-category similarity boost
*For any* two skills in the same category, their semantic similarity score should be higher than the average similarity between skills in different categories.
**Validates: Requirements 6.3, 6.4**

Property 17: Similarity-based gap reduction
*For any* skill with zero user mastery, if the user has high mastery in a semantically similar skill, the gap severity should be reduced compared to having no similar skills.
**Validates: Requirements 6.2**

### Agentic Loop Properties

Property 18: Loop execution completeness
*For any* triggered agentic loop cycle, it should execute all phases in order: diagnose → compare → rank → generate, and record the execution in history.
**Validates: Requirements 7.1, 7.5**

Property 19: Data change triggers re-ranking
*For any* change in user skill data, market data, or project evaluation completion, the agentic loop should trigger a re-ranking cycle.
**Validates: Requirements 7.2, 7.3, 7.4**

### Project Evaluation Properties

Property 20: Mastery score bounds
*For any* project evaluation, all generated mastery scores should be in the range [0, 100].
**Validates: Requirements 8.5**

Property 21: Mastery monotonic increase from evaluation
*For any* skill, if a project evaluation produces a mastery score higher than the current user mastery, the user's mastery should be updated to the higher value; it should never decrease from evaluation.
**Validates: Requirements 8.6**

Property 22: Evaluation feedback completeness
*For any* project evaluation that updates mastery levels, specific feedback should be generated that references at least one strength or missing concept.
**Validates: Requirements 8.7**

Property 23: Quality metrics completeness
*For any* project evaluation, all quality dimensions (completeness, best practices, architecture, testing) should be assessed and scored.
**Validates: Requirements 8.3**

### Roadmap Generation Properties

Property 24: Roadmap skill ordering by impact
*For any* generated roadmap, the skills should be ordered by their impact scores in descending order (highest impact first), respecting any dependency constraints.
**Validates: Requirements 9.2**

Property 25: Learning time inverse relationship with mastery
*For any* skill, higher current mastery should result in lower estimated learning time, and higher skill complexity should result in higher estimated learning time.
**Validates: Requirements 9.3**

Property 26: Time budget skill selection
*For any* two roadmap generation requests with the same skills but different weekly hours, the request with fewer hours should result in fewer skills selected, and those skills should be the highest-impact ones.
**Validates: Requirements 9.4, 9.5**

Property 27: Milestone chronological ordering
*For any* generated roadmap, milestone completion dates should be in chronological order, and each date should be reachable given the weekly hours and estimated learning time.
**Validates: Requirements 9.7**

Property 28: Skill-project association
*For any* skill included in a roadmap, there should be at least one associated project recommendation that demonstrates that skill.
**Validates: Requirements 9.6**

Property 29: Roadmap adaptation on priority change
*For any* roadmap, if impact scores change such that a skill's rank changes by more than 20%, the roadmap should be reordered to reflect the new priorities.
**Validates: Requirements 10.2**

Property 30: High-impact skill insertion
*For any* roadmap, if a new skill emerges with an impact score higher than existing roadmap skills, it should be inserted at a position that reflects its priority relative to other skills.
**Validates: Requirements 10.4**

### XP and Gamification Properties

Property 31: XP proportional to mastery gain
*For any* mastery improvement, the awarded XP should be proportional to the mastery increase (larger improvements award more XP).
**Validates: Requirements 11.1**

Property 32: Quality bonus XP relationship
*For any* two project evaluations with different quality scores, the evaluation with higher quality should award more bonus XP.
**Validates: Requirements 11.2**

Property 33: Streak bonus monotonicity
*For any* learning streak, longer consecutive activity periods should award more streak bonus XP than shorter periods.
**Validates: Requirements 11.3**

Property 34: Badge unlocking thresholds
*For any* user, accumulating XP past a badge threshold should unlock that badge, and the badge should remain unlocked even if XP is spent or decreases.
**Validates: Requirements 11.4, 11.5**

### Data Management Properties

Property 35: Target role persistence round-trip
*For any* valid target role, setting it and then retrieving it should return the same role value.
**Validates: Requirements 12.1**

Property 36: Role change triggers recalculation
*For any* user, changing the target role should trigger recalculation of all impact scores with updated career relevance weights.
**Validates: Requirements 12.3**

Property 37: Skill taxonomy uniqueness
*For any* skill taxonomy, all canonical skill names should be unique, and each alias should map to exactly one canonical name.
**Validates: Requirements 13.1**

Property 38: Alias equivalence
*For any* two skill aliases that map to the same canonical form, operations performed on either alias should produce equivalent results.
**Validates: Requirements 13.3**

Property 39: Data encryption at rest
*For any* sensitive user data stored in the system, it should be encrypted, and reading it should require decryption.
**Validates: Requirements 14.2**

Property 40: Account deletion data removal
*For any* user account deletion, all associated personal data should be removed from the system within 30 days.
**Validates: Requirements 14.4**

Property 41: Data sharing consent requirement
*For any* user data, it should not be shared with third parties unless the user has explicitly provided consent.
**Validates: Requirements 14.5**

### Market Intelligence Reporting Properties

Property 42: Top skills ranking accuracy
*For any* market intelligence display, the top 20 skills should be ordered by demand weight in descending order, and no skill outside the top 20 should have a higher demand weight than any skill in the list.
**Validates: Requirements 15.1**

Property 43: Skill mention count accuracy
*For any* skill, the displayed job listing count should exactly match the number of job listings that mention that skill.
**Validates: Requirements 15.3**

Property 44: Trend indicator completeness
*For any* skill displayed in market intelligence, it should have a valid trend indicator (rising, stable, or declining).
**Validates: Requirements 15.2**

### Synchronization Properties

Property 45: Re-analysis triggers profile update
*For any* new resume upload or GitHub sync, the skill profile should be re-analyzed and updated to reflect the new data.
**Validates: Requirements 16.1, 16.2**

Property 46: New skill detection and addition
*For any* re-analysis that detects skills not currently in the user's profile, those skills should be added to the profile.
**Validates: Requirements 16.4**

Property 47: Activity increase updates mastery
*For any* skill, if re-analysis detects increased activity (more repositories, more commits), the mastery level should increase to reflect the new evidence.
**Validates: Requirements 16.5**

### Visualization and Analytics Properties

Property 48: Gap highlighting criteria
*For any* skill with high demand weight (>70) and low user mastery (<30), it should be highlighted in the skill gap visualization.
**Validates: Requirements 17.2**

Property 49: Skill detail completeness
*For any* skill selected for detailed view, the display should include all three metrics: current mastery, market demand, and impact score.
**Validates: Requirements 17.4**

Property 50: Resource-skill association
*For any* skill in a roadmap, there should be at least one learning resource recommendation associated with it.
**Validates: Requirements 18.1**

Property 51: Resource difficulty matching
*For any* skill, recommended resources should match the user's mastery level: low mastery (<30) gets beginner resources, medium mastery (30-70) gets intermediate resources, high mastery (>70) gets advanced resources.
**Validates: Requirements 18.2, 18.3, 18.4, 18.5**

Property 52: Mastery history append-only
*For any* skill, the mastery history should be append-only and chronologically ordered, with each entry having a timestamp and reason.
**Validates: Requirements 19.1**

Property 53: Progress improvement ranking
*For any* progress analytics display, skills should be ranked by their mastery improvement delta, with the largest improvements highlighted.
**Validates: Requirements 19.3**

Property 54: Milestone timeline chronology
*For any* completed milestones, they should be displayed in chronological order based on their completion timestamps.
**Validates: Requirements 19.5**

### API Integration Properties

Property 55: API response JSON validity
*For any* authorized API request for user data, the response should be valid JSON with the expected schema including skill profiles and mastery levels.
**Validates: Requirements 20.2**

Property 56: Aggregated data privacy
*For any* market intelligence API response, it should contain aggregated demand data but should not expose individual job listing details.
**Validates: Requirements 20.3**

Property 57: Authentication requirement
*For any* API request without a valid authentication token, the request should be rejected with an authentication error.
**Validates: Requirements 20.4**

Property 58: Rate limiting enforcement
*For any* API client, if the number of requests exceeds the rate limit threshold within the time window, subsequent requests should be throttled or rejected.
**Validates: Requirements 20.5**

Property 59: Opt-out data exclusion
*For any* user who has opted out of data sharing, their data should not appear in any API responses to external systems.
**Validates: Requirements 20.6**

## Error Handling

### Skill Extraction Errors

1. **Invalid Resume Format**:
   - Detection: File type not PDF or TXT, or corrupted file
   - Response: Return error with supported formats
   - Recovery: Prompt user to upload valid format

2. **GitHub API Failures**:
   - Detection: Rate limit exceeded, invalid token, network timeout
   - Response: Log error, return partial results if available
   - Recovery: Retry with exponential backoff, prompt user to re-authenticate

3. **No Skills Detected**:
   - Detection: Extraction returns empty skill list
   - Response: Warn user, suggest manual skill entry
   - Recovery: Allow manual skill profile creation

### Market Intelligence Errors

1. **Job Scraping Failures**:
   - Detection: Scraper blocked, API down, insufficient listings
   - Response: Use cached data, log failure
   - Recovery: Retry on next scheduled cycle, mark data as stale

2. **Skill Extraction from Jobs Fails**:
   - Detection: NLP service unavailable, malformed job descriptions
   - Response: Skip problematic listings, continue with others
   - Recovery: Process remaining listings, log failures for review

### Impact Scoring Errors

1. **Missing Demand Data**:
   - Detection: Skill not found in market data
   - Response: Assign default low demand weight (10)
   - Recovery: Include in next market analysis cycle

2. **Division by Zero**:
   - Detection: Formula calculation with zero values
   - Response: Use (Mastery + 1) to prevent division by zero
   - Recovery: N/A - handled by formula design

### Project Evaluation Errors

1. **Repository Access Denied**:
   - Detection: Private repo, invalid URL, deleted repo
   - Response: Return error, prompt user to check permissions
   - Recovery: User makes repo public or provides access

2. **Code Analysis Timeout**:
   - Detection: Very large repository, complex analysis
   - Response: Return partial results, warn about timeout
   - Recovery: Implement pagination or sampling for large repos

3. **Concept Detection Failures**:
   - Detection: Unable to parse code, unsupported language
   - Response: Skip concept checking, use basic metrics only
   - Recovery: Provide limited evaluation based on available data

### Roadmap Generation Errors

1. **Insufficient Time Budget**:
   - Detection: Weekly hours too low for any skill
   - Response: Warn user, suggest minimum time commitment
   - Recovery: Generate minimal roadmap with single highest-impact skill

2. **No High-Impact Skills**:
   - Detection: All skills have low impact scores
   - Response: Inform user they're well-aligned with market
   - Recovery: Suggest exploring new domains or advanced topics

### Data Persistence Errors

1. **Database Connection Failure**:
   - Detection: Cannot connect to data store
   - Response: Return error, use in-memory cache if available
   - Recovery: Retry connection, alert administrators

2. **Data Corruption**:
   - Detection: Invalid data structure, schema mismatch
   - Response: Log error, attempt data recovery
   - Recovery: Restore from backup, re-sync user data

## Testing Strategy

CareerCoach requires a comprehensive testing approach that combines unit testing for specific scenarios and property-based testing for universal correctness guarantees.

### Dual Testing Approach

1. **Unit Tests**: Verify specific examples, edge cases, and error conditions
   - Specific resume parsing examples (PDF, TXT formats)
   - Known GitHub repositories with expected skill outputs
   - Edge cases: empty resumes, no GitHub repos, zero mastery
   - Error conditions: API failures, invalid inputs, timeouts
   - Integration points: GitHub API, job scraping, database operations

2. **Property-Based Tests**: Verify universal properties across all inputs
   - Generate random skill profiles, resumes, job listings
   - Test mathematical formulas with wide input ranges
   - Verify invariants hold across state changes
   - Test round-trip properties (normalization, serialization)
   - Comprehensive input coverage through randomization

### Property-Based Testing Configuration

**Framework Selection**:
- **TypeScript/JavaScript**: fast-check
- **Python**: Hypothesis
- **Java**: jqwik
- **Go**: gopter

**Test Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `Feature: career-os-skill-intelligence, Property {number}: {property_text}`

**Example Property Test Structure**:

```typescript
// Using fast-check for TypeScript
import fc from 'fast-check';

describe('Property 1: Skill name normalization consistency', () => {
  // Feature: career-os-skill-intelligence, Property 1: Skill name normalization consistency
  it('should normalize skill variants consistently and idempotently', () => {
    fc.assert(
      fc.property(
        fc.oneof(
          fc.constant('React'),
          fc.constant('React.js'),
          fc.constant('ReactJS'),
          fc.constant('react')
        ),
        (skillVariant) => {
          const normalized1 = normalizeSkillName(skillVariant);
          const normalized2 = normalizeSkillName(normalized1);
          
          // Idempotence: normalizing twice = normalizing once
          expect(normalized1).toBe(normalized2);
          
          // Consistency: all variants map to same canonical form
          expect(normalized1).toBe('React');
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

### Test Coverage Goals

1. **Skill Extraction**: 90%+ code coverage
   - Resume parsing: all supported formats
   - GitHub analysis: various repository structures
   - Mastery calculation: full range of evidence types

2. **Market Intelligence**: 85%+ code coverage
   - Job scraping: multiple sources
   - Skill extraction: diverse job description formats
   - Demand calculation: various frequency distributions

3. **Impact Scoring**: 95%+ code coverage (critical component)
   - Formula correctness: all input combinations
   - Semantic similarity: various skill pairs
   - Career relevance: all supported roles

4. **Agentic Loop**: 90%+ code coverage
   - All trigger conditions
   - State transitions
   - History logging

5. **Project Evaluation**: 85%+ code coverage
   - Multiple programming languages
   - Various project sizes and complexities
   - Concept detection accuracy

6. **Roadmap Generation**: 90%+ code coverage
   - Various time budgets
   - Different target roles
   - Adaptation scenarios

### Integration Testing

1. **End-to-End Workflows**:
   - Complete user journey: signup → resume upload → GitHub connect → roadmap generation
   - Agentic loop cycle: data change → re-ranking → roadmap update
   - Project evaluation → mastery update → impact recalculation

2. **External API Integration**:
   - GitHub API: authentication, repository fetching, rate limiting
   - Job board APIs: scraping, parsing, error handling
   - Database operations: CRUD, transactions, backups

3. **Performance Testing**:
   - Large resume parsing (10+ pages)
   - Many GitHub repositories (100+ repos)
   - Market analysis with 200 job listings
   - Impact scoring for 100+ skills
   - Concurrent user operations

### Continuous Testing

1. **Automated Test Execution**:
   - Run all tests on every commit
   - Property tests run with 100 iterations in CI
   - Integration tests run on staging environment

2. **Market Data Validation**:
   - Weekly validation of scraped job data quality
   - Skill extraction accuracy monitoring
   - Demand weight distribution analysis

3. **User Feedback Loop**:
   - Track skill extraction accuracy reports from users
   - Monitor roadmap adaptation satisfaction
   - Collect project evaluation feedback

### Test Data Management

1. **Synthetic Data Generation**:
   - Generate realistic resumes with known skills
   - Create mock GitHub repositories with controlled characteristics
   - Synthesize job listings with specific skill distributions

2. **Anonymized Real Data**:
   - Use anonymized user data for testing (with consent)
   - Real GitHub repositories for evaluation testing
   - Actual job listings for market intelligence validation

3. **Edge Case Collections**:
   - Unusual resume formats
   - Repositories with mixed languages
   - Job descriptions with ambiguous skill mentions
   - Extreme values: zero mastery, 100% demand, etc.


## Scalability and Infrastructure

This section outlines the infrastructure architecture for scaling CareerCoach from prototype to production-grade system.

### Phase 1: MVP / Hackathon (Single Server)

**Architecture**:
- Single application server (Node.js/Python)
- SQLite or PostgreSQL database
- Local file storage
- In-memory caching

**Limitations**:
- Supports 100-1000 users
- Manual market data refresh
- Limited concurrent evaluations

### Phase 2: Production Scale (Cloud Infrastructure)

#### 1. Storage Layer

**S3 Buckets**:
- **Resume Storage**: Store uploaded resumes (PDF/TXT)
  - Bucket: `careercoach-resumes-{env}`
  - Lifecycle: Archive to Glacier after 90 days
  - Encryption: AES-256 at rest
  
- **Project Metadata**: Store GitHub analysis results and evaluation data
  - Bucket: `careercoach-projects-{env}`
  - Structure: `{userId}/{repoId}/analysis.json`
  
- **Job Listing Snapshots**: Store weekly market data snapshots
  - Bucket: `careercoach-market-data-{env}`
  - Structure: `{year}/{week}/jobs-{timestamp}.json`
  - Retention: Keep 12 weeks of historical data

**Benefits**:
- Unlimited storage capacity
- Cost-effective for large files
- Built-in redundancy and durability
- Easy backup and archival

#### 2. Compute Layer

**EC2 / ECS (Backend Service)**:
- **Application Servers**: Run main CareerCoach API
  - Auto-scaling group: 2-10 instances
  - Load balancer: Application Load Balancer (ALB)
  - Instance type: t3.medium to c5.xlarge
  - Container orchestration: ECS Fargate for serverless containers

**Lambda Functions (Event-Driven Tasks)**:
- **Skill Re-weighting Job**: Triggered when market data refreshes
  - Runtime: Python 3.11
  - Memory: 1024 MB
  - Timeout: 5 minutes
  - Trigger: S3 event when new job snapshot uploaded

- **Impact Score Recalculation**: Triggered by user data changes
  - Runtime: Node.js 18
  - Memory: 512 MB
  - Timeout: 2 minutes
  - Trigger: DynamoDB Stream

- **Scheduled Market Refresh**: Weekly job scraping
  - Runtime: Python 3.11
  - Memory: 2048 MB
  - Timeout: 15 minutes
  - Trigger: EventBridge (cron: weekly)

- **Project Evaluation Queue Processor**: Process evaluation requests
  - Runtime: Python 3.11
  - Memory: 2048 MB
  - Timeout: 10 minutes
  - Trigger: SQS queue

**Benefits**:
- Horizontal scaling for API traffic
- Cost-effective serverless for batch jobs
- Automatic failover and recovery
- Pay-per-use for Lambda functions

#### 3. Database Layer

**RDS (Relational Data)**:
- **Engine**: PostgreSQL 15
- **Instance**: db.t3.medium to db.r5.xlarge
- **Multi-AZ**: Enabled for high availability
- **Storage**: 100 GB SSD, auto-scaling enabled

**Tables**:
- `users`: User profiles and preferences
- `user_skills`: Skill mastery levels and history
- `skill_taxonomy`: Canonical skill definitions
- `roadmaps`: Generated learning roadmaps
- `milestones`: Roadmap milestones and progress
- `evaluations`: Project evaluation results
- `xp_transactions`: XP awards and history

**DynamoDB (NoSQL for High-Throughput Data)**:
- **Skill Matrices Table**: Fast lookups for impact scores
  - Partition key: `userId`
  - Sort key: `skillName`
  - Attributes: `impactScore`, `demandWeight`, `mastery`, `lastUpdated`
  - GSI: `impactScore-index` for ranking queries

- **Market Data Table**: Current demand weights
  - Partition key: `skillName`
  - Attributes: `demandWeight`, `frequency`, `trend`, `lastUpdated`

- **User State Table**: Real-time user activity
  - Partition key: `userId`
  - Attributes: `currentMilestone`, `lastActive`, `streak`
  - TTL: Auto-expire inactive users after 90 days

**ElastiCache (Redis)**:
- **Cluster**: 2-node Redis cluster
- **Instance**: cache.t3.medium

**Cached Data**:
- Impact score calculations (TTL: 1 hour)
- Market intelligence top 20 skills (TTL: 24 hours)
- User skill profiles (TTL: 30 minutes)
- Semantic similarity matrix (TTL: 7 days)

**Benefits**:
- RDS for complex queries and transactions
- DynamoDB for high-throughput reads/writes
- ElastiCache for sub-millisecond response times
- Automatic backups and point-in-time recovery

#### 4. ML Infrastructure (Advanced Scale)

**SageMaker (Model Training and Hosting)**:
- **Fine-tuned Evaluation Model**: Train custom model for project evaluation
  - Base model: CodeBERT or similar code understanding model
  - Training data: Evaluated projects with quality scores
  - Endpoint: Real-time inference for project evaluation

- **Skill Similarity Model**: Train embedding model for semantic similarity
  - Base model: Sentence-BERT
  - Training data: Skill descriptions and relationships
  - Batch transform: Pre-compute similarity matrix weekly

**Batch Processing (AWS Batch)**:
- **Large Job Ingestion**: Process 1000+ job listings in parallel
  - Job queue: High-priority and standard queues
  - Compute environment: Spot instances for cost savings
  - Container: Custom Docker image with NLP libraries

**Benefits**:
- Scalable ML model training and deployment
- Cost-effective batch processing with Spot instances
- Managed infrastructure for ML workloads
- Easy model versioning and A/B testing

### Infrastructure Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         CloudFront CDN                           │
│                    (Static Assets, API Cache)                    │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                    Application Load Balancer                     │
└────────────────────────────┬────────────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
┌───────▼────────┐  ┌───────▼────────┐  ┌───────▼────────┐
│  ECS Fargate   │  │  ECS Fargate   │  │  ECS Fargate   │
│   (API Server) │  │   (API Server) │  │   (API Server) │
└───────┬────────┘  └───────┬────────┘  └───────┬────────┘
        │                    │                    │
        └────────────────────┼────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
┌───────▼────────┐  ┌───────▼────────┐  ┌───────▼────────┐
│  ElastiCache   │  │   RDS (PG)     │  │   DynamoDB     │
│    (Redis)     │  │  Multi-AZ      │  │  (Skill Data)  │
└────────────────┘  └────────────────┘  └────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
┌───────▼────────┐  ┌───────▼────────┐  ┌───────▼────────┐
│  Lambda        │  │  Lambda        │  │  Lambda        │
│  (Re-weight)   │  │  (Recalc)      │  │  (Scraper)     │
└───────┬────────┘  └───────┬────────┘  └───────┬────────┘
        │                    │                    │
        └────────────────────┼────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
┌───────▼────────┐  ┌───────▼────────┐  ┌───────▼────────┐
│  S3 (Resumes)  │  │ S3 (Projects)  │  │  S3 (Jobs)     │
└────────────────┘  └────────────────┘  └────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
┌───────▼────────┐  ┌───────▼────────┐  ┌───────▼────────┐
│  SageMaker     │  │  AWS Batch     │  │  EventBridge   │
│  (ML Models)   │  │  (Job Ingest)  │  │  (Scheduler)   │
└────────────────┘  └────────────────┘  └────────────────┘
```

### Cost Optimization Strategies

1. **Compute**:
   - Use Spot instances for batch processing (70% cost savings)
   - Auto-scale ECS tasks based on traffic
   - Lambda for infrequent tasks (pay-per-use)

2. **Storage**:
   - S3 Intelligent-Tiering for automatic cost optimization
   - Lifecycle policies to archive old data to Glacier
   - Compress job listing snapshots

3. **Database**:
   - Use DynamoDB on-demand pricing for variable workloads
   - RDS reserved instances for predictable base load
   - ElastiCache only for hot data

4. **Data Transfer**:
   - CloudFront CDN to reduce origin requests
   - VPC endpoints to avoid NAT gateway costs
   - Compress API responses

### Monitoring and Observability

**CloudWatch**:
- Application logs from ECS and Lambda
- Custom metrics: impact score calculations, evaluation times
- Alarms: API latency, error rates, database connections

**X-Ray**:
- Distributed tracing for API requests
- Identify bottlenecks in agentic loop
- Track external API call performance

**CloudWatch Dashboards**:
- Real-time system health
- User activity metrics
- Market data freshness
- Evaluation queue depth

### Security Considerations

1. **Data Encryption**:
   - S3: Server-side encryption (SSE-S3)
   - RDS: Encryption at rest with KMS
   - DynamoDB: Encryption at rest enabled
   - ElastiCache: In-transit encryption with TLS

2. **Network Security**:
   - VPC with private subnets for databases
   - Security groups: Least privilege access
   - WAF: Protect against common web exploits
   - API Gateway: Rate limiting and throttling

3. **Access Control**:
   - IAM roles for service-to-service communication
   - Cognito for user authentication
   - API keys for external integrations
   - Secrets Manager for credentials

4. **Compliance**:
   - GDPR: Data deletion within 30 days
   - SOC 2: Audit logging enabled
   - CCPA: User data export capability
   - Regular security audits and penetration testing

### Deployment Strategy

**Environments**:
- **Development**: Single instance, minimal resources
- **Staging**: Production-like, smaller scale
- **Production**: Full scale, multi-AZ

**CI/CD Pipeline**:
1. Code commit → GitHub
2. Automated tests → GitHub Actions
3. Build Docker images → ECR
4. Deploy to staging → ECS
5. Integration tests → Automated
6. Manual approval → Required
7. Deploy to production → Blue/green deployment
8. Monitor metrics → CloudWatch

**Rollback Strategy**:
- Keep previous 3 ECS task definitions
- Blue/green deployment for zero-downtime
- Database migrations: Forward-compatible only
- Feature flags for gradual rollout
