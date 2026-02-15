# Requirements Document: CareerCoach Skill Intelligence Engine

## Introduction

CareerCoach is an autonomous AI skill intelligence engine that continuously analyzes a developer's real skill depth through resume and GitHub analysis, compares it against live job market demand, and autonomously re-prioritizes learning recommendations to maximize employability. Unlike static learning platforms, CareerOS operates as an agentic system that diagnoses skill gaps, evaluates real project work, and dynamically adjusts recommendations based on market shifts and user progress.

## Glossary

- **CareerCoach**: The autonomous AI skill intelligence engine system
- **Skill_Extractor**: Component that extracts skills from resumes and GitHub repositories
- **Market_Intelligence_Engine**: Component that analyzes live job market data
- **Impact_Scoring_Engine**: Component that calculates skill priority scores
- **Agentic_Loop**: The continuous cycle of diagnosis, comparison, ranking, and roadmap generation
- **Project_Evaluator**: Component that assesses GitHub projects for skill mastery
- **Roadmap_Generator**: Component that creates personalized learning paths
- **Mastery_Level**: Quantified measure of user's skill depth (0-100 scale)
- **Demand_Weight**: Market frequency score for a skill based on job listings
- **Gap_Severity**: Difference between required market level and user's current mastery
- **Impact_Score**: Dynamic priority score calculated as (Demand_Weight × Gap_Severity × Career_Relevance) ÷ (Mastery_Level + 1)
- **Skill_Similarity**: Semantic relationship score between different skill terms
- **XP_System**: Experience points tied to mastery improvement and project quality

## Requirements

### Requirement 1: Skill Extraction from Resume

**User Story:** As a developer, I want the system to extract my actual skills from my resume, so that my skill profile reflects my documented experience.

#### Acceptance Criteria

1. WHEN a user uploads a resume in PDF or text format, THE Skill_Extractor SHALL parse the document and extract technical skills
2. WHEN extracting skills, THE Skill_Extractor SHALL identify skill categories (programming languages, frameworks, tools, methodologies)
3. WHEN a skill is mentioned with experience duration, THE Skill_Extractor SHALL capture the time period
4. WHEN skills are extracted, THE Skill_Extractor SHALL normalize skill names to canonical forms (e.g., "React.js" → "React")
5. WHEN extraction completes, THE Skill_Extractor SHALL return a structured list of skills with metadata

### Requirement 2: GitHub Repository Analysis

**User Story:** As a developer, I want the system to analyze my GitHub repositories, so that my skill profile reflects my actual implementation ability.

#### Acceptance Criteria

1. WHEN a user connects their GitHub account, THE Skill_Extractor SHALL retrieve all public repositories
2. WHEN analyzing repositories, THE Skill_Extractor SHALL detect programming languages used and their proportions
3. WHEN analyzing code, THE Skill_Extractor SHALL identify frameworks and libraries through dependency files
4. WHEN calculating skill depth, THE Skill_Extractor SHALL consider repository size, commit frequency, and code complexity
5. WHEN multiple repositories use the same skill, THE Skill_Extractor SHALL aggregate evidence to estimate mastery level
6. WHEN analysis completes, THE Skill_Extractor SHALL assign initial mastery levels (0-100) to each detected skill

### Requirement 3: Live Job Market Data Collection

**User Story:** As a system administrator, I want the system to continuously collect live job listings, so that market intelligence reflects current demand.

#### Acceptance Criteria

1. THE Market_Intelligence_Engine SHALL retrieve 100-200 live job listings per analysis cycle
2. WHEN collecting job listings, THE Market_Intelligence_Engine SHALL target developer and technical roles
3. WHEN a collection cycle completes, THE Market_Intelligence_Engine SHALL store job descriptions with timestamps
4. THE Market_Intelligence_Engine SHALL refresh job data weekly or on-demand
5. WHEN job data is older than 7 days, THE Market_Intelligence_Engine SHALL mark it as stale

### Requirement 4: Skill Demand Analysis

**User Story:** As a developer, I want the system to understand what skills employers actually want, so that I can focus on high-demand capabilities.

#### Acceptance Criteria

1. WHEN analyzing job listings, THE Market_Intelligence_Engine SHALL extract required and preferred skills from unstructured text
2. WHEN extracting skills, THE Market_Intelligence_Engine SHALL normalize skill names to match the canonical skill taxonomy
3. WHEN calculating demand, THE Market_Intelligence_Engine SHALL compute frequency counts for each skill across all listings
4. WHEN computing demand weights, THE Market_Intelligence_Engine SHALL normalize frequencies to a 0-100 scale
5. WHEN skills appear in "required" vs "preferred" sections, THE Market_Intelligence_Engine SHALL weight required skills higher
6. WHEN demand analysis completes, THE Market_Intelligence_Engine SHALL update the demand weight for each skill in the taxonomy

### Requirement 5: Dynamic Impact Score Calculation

**User Story:** As a developer, I want the system to prioritize skills that will maximize my employability, so that I focus my learning time effectively.

#### Acceptance Criteria

1. WHEN calculating impact scores, THE Impact_Scoring_Engine SHALL apply the formula: (Demand_Weight × Gap_Severity × Career_Relevance) ÷ (Mastery_Level + 1)
2. WHEN a user has zero mastery in a high-demand skill, THE Impact_Scoring_Engine SHALL assign a high impact score
3. WHEN a user has high mastery in a skill, THE Impact_Scoring_Engine SHALL assign a lower impact score regardless of demand
4. WHEN market demand changes, THE Impact_Scoring_Engine SHALL recalculate all impact scores
5. WHEN user mastery improves, THE Impact_Scoring_Engine SHALL recalculate impact scores for affected skills
6. WHEN calculating career relevance, THE Impact_Scoring_Engine SHALL weight skills based on user's target role

### Requirement 6: Semantic Skill Similarity

**User Story:** As a developer, I want the system to understand that similar skills relate to each other, so that my learning path builds on existing knowledge.

#### Acceptance Criteria

1. WHEN comparing skills, THE Impact_Scoring_Engine SHALL compute semantic similarity scores between skill pairs
2. WHEN a user has mastery in a skill, THE Impact_Scoring_Engine SHALL reduce the gap severity for semantically similar skills
3. WHEN calculating similarity, THE Impact_Scoring_Engine SHALL consider skill categories, ecosystems, and use cases
4. WHEN skills are in the same category (e.g., both JavaScript frameworks), THE Impact_Scoring_Engine SHALL assign higher similarity scores

### Requirement 7: Agentic Loop Execution

**User Story:** As a developer, I want the system to continuously update my learning priorities, so that my roadmap stays relevant as I progress and the market changes.

#### Acceptance Criteria

1. THE Agentic_Loop SHALL execute the complete cycle: diagnose → compare → rank → generate → evaluate → update → re-rank
2. WHEN user skill data changes, THE Agentic_Loop SHALL trigger a re-ranking cycle
3. WHEN market data refreshes, THE Agentic_Loop SHALL trigger a re-ranking cycle
4. WHEN a project evaluation completes, THE Agentic_Loop SHALL update mastery levels and re-rank priorities
5. THE Agentic_Loop SHALL maintain a history of ranking changes for audit purposes

### Requirement 8: Project Evaluation for Skill Mastery

**User Story:** As a developer, I want the system to evaluate my actual project work, so that my mastery level reflects real implementation ability.

#### Acceptance Criteria

1. WHEN a user submits a GitHub repository for evaluation, THE Project_Evaluator SHALL identify which skills the project demonstrates
2. WHEN evaluating a project, THE Project_Evaluator SHALL check for required concepts associated with each skill
3. WHEN evaluating code quality, THE Project_Evaluator SHALL assess completeness, best practices, and architectural patterns
4. WHEN evaluating conceptual understanding, THE Project_Evaluator SHALL detect whether advanced concepts are properly implemented
5. WHEN evaluation completes, THE Project_Evaluator SHALL generate a mastery score (0-100) for each demonstrated skill
6. WHEN a mastery score is higher than the current user mastery level, THE Project_Evaluator SHALL update the user's mastery level
7. WHEN mastery levels update, THE Project_Evaluator SHALL provide specific feedback on strengths and missing concepts

### Requirement 9: Personalized Roadmap Generation

**User Story:** As a developer, I want a personalized learning roadmap based on my goals and availability, so that I can efficiently reach my career targets.

#### Acceptance Criteria

1. WHEN generating a roadmap, THE Roadmap_Generator SHALL accept user inputs: target role, duration, and weekly hours
2. WHEN calculating roadmap scope, THE Roadmap_Generator SHALL prioritize skills by impact score in descending order
3. WHEN estimating learning time, THE Roadmap_Generator SHALL adjust based on skill complexity and user's current mastery
4. WHEN user has limited weekly hours, THE Roadmap_Generator SHALL reduce the number of skills and focus on highest impact
5. WHEN user has more time available, THE Roadmap_Generator SHALL include more skills and deeper project work
6. WHEN generating learning activities, THE Roadmap_Generator SHALL include project recommendations that demonstrate skill mastery
7. WHEN a roadmap is generated, THE Roadmap_Generator SHALL structure it as a sequence of milestones with estimated completion dates

### Requirement 10: Continuous Roadmap Adaptation

**User Story:** As a developer, I want my roadmap to automatically adjust as I make progress, so that I always focus on the most impactful next step.

#### Acceptance Criteria

1. WHEN a user completes a learning milestone, THE Roadmap_Generator SHALL re-evaluate remaining priorities
2. WHEN impact scores change significantly, THE Roadmap_Generator SHALL reorder the roadmap
3. WHEN a skill moves from high priority to low priority, THE Roadmap_Generator SHALL remove or deprioritize it in the roadmap
4. WHEN a new high-impact skill emerges, THE Roadmap_Generator SHALL insert it into the roadmap at the appropriate position
5. WHEN roadmap changes occur, THE Roadmap_Generator SHALL notify the user of significant reorderings

### Requirement 11: XP and Gamification System

**User Story:** As a developer, I want to earn recognition for my progress, so that I stay motivated to continue learning.

#### Acceptance Criteria

1. WHEN a user improves mastery in a skill, THE XP_System SHALL award experience points proportional to the mastery increase
2. WHEN a user completes a project evaluation with high quality scores, THE XP_System SHALL award bonus experience points
3. WHEN a user maintains consistent learning activity, THE XP_System SHALL award streak bonuses
4. WHEN a user accumulates XP, THE XP_System SHALL unlock skill tier badges (Beginner, Intermediate, Advanced, Expert)
5. WHEN a user reaches certain XP thresholds, THE XP_System SHALL unlock community features or content

### Requirement 12: User Target Role Configuration

**User Story:** As a developer, I want to specify my target role, so that the system prioritizes skills relevant to my career goals.

#### Acceptance Criteria

1. WHEN a user sets a target role, THE CareerCoach SHALL store the role preference
2. WHEN calculating career relevance, THE Impact_Scoring_Engine SHALL weight skills based on their importance to the target role
3. WHEN a user changes their target role, THE Impact_Scoring_Engine SHALL recalculate all impact scores
4. THE CareerCoach SHALL support common role types: Frontend Developer, Backend Developer, Full Stack Developer, DevOps Engineer, Data Engineer, Mobile Developer

### Requirement 13: Skill Taxonomy Management

**User Story:** As a system administrator, I want a consistent skill taxonomy, so that skills are normalized across resumes, GitHub, and job listings.

#### Acceptance Criteria

1. THE CareerCoach SHALL maintain a canonical skill taxonomy with normalized skill names
2. WHEN a new skill variant is encountered, THE Skill_Extractor SHALL map it to the canonical form
3. WHEN skills have aliases (e.g., "JavaScript" and "JS"), THE CareerCoach SHALL treat them as the same skill
4. THE CareerCoach SHALL organize skills into categories: Languages, Frameworks, Tools, Cloud Platforms, Databases, Methodologies
5. WHEN displaying skills to users, THE CareerCoach SHALL use the canonical skill names

### Requirement 14: Data Privacy and Security

**User Story:** As a developer, I want my personal data and GitHub access to be secure, so that my information is protected.

#### Acceptance Criteria

1. WHEN a user connects their GitHub account, THE CareerCoach SHALL use OAuth authentication
2. WHEN storing user data, THE CareerCoach SHALL encrypt sensitive information at rest
3. WHEN accessing GitHub repositories, THE CareerCoach SHALL only request read permissions
4. WHEN a user deletes their account, THE CareerCoach SHALL remove all associated personal data within 30 days
5. THE CareerCoach SHALL not share user skill data with third parties without explicit consent

### Requirement 15: Market Intelligence Reporting

**User Story:** As a developer, I want to see current market trends, so that I understand why certain skills are prioritized.

#### Acceptance Criteria

1. WHEN a user views market intelligence, THE CareerCoach SHALL display the top 20 most in-demand skills with demand weights
2. WHEN displaying skill demand, THE CareerCoach SHALL show trend indicators (rising, stable, declining)
3. WHEN a user selects a skill, THE CareerCoach SHALL show how many job listings mention that skill
4. WHEN market data refreshes, THE CareerCoach SHALL display the last update timestamp
5. WHEN comparing time periods, THE CareerCoach SHALL show demand changes over the past 4 weeks

### Requirement 16: Resume and GitHub Data Synchronization

**User Story:** As a developer, I want to update my profile when I gain new experience, so that my skill assessment stays current.

#### Acceptance Criteria

1. WHEN a user uploads a new resume, THE Skill_Extractor SHALL re-analyze and update the skill profile
2. WHEN a user's GitHub repositories change, THE Skill_Extractor SHALL detect new repositories on the next sync
3. THE CareerCoach SHALL provide a manual sync button to trigger immediate re-analysis
4. WHEN re-analysis detects new skills, THE CareerCoach SHALL add them to the user's skill profile
5. WHEN re-analysis detects increased activity in existing skills, THE CareerCoach SHALL update mastery levels accordingly

### Requirement 17: Skill Gap Visualization

**User Story:** As a developer, I want to see my skill gaps visually, so that I quickly understand where I need to improve.

#### Acceptance Criteria

1. WHEN a user views their skill profile, THE CareerCoach SHALL display a visual comparison of user mastery vs market demand
2. WHEN displaying gaps, THE CareerCoach SHALL highlight skills with high demand and low mastery
3. WHEN showing skill categories, THE CareerCoach SHALL use visual indicators (charts, progress bars) to represent mastery levels
4. WHEN a user selects a skill, THE CareerCoach SHALL show detailed breakdown: current mastery, market demand, and impact score

### Requirement 18: Learning Resource Recommendations

**User Story:** As a developer, I want recommended learning resources for prioritized skills, so that I know where to start learning.

#### Acceptance Criteria

1. WHEN a roadmap includes a skill, THE Roadmap_Generator SHALL suggest learning resources (courses, documentation, tutorials)
2. WHEN recommending resources, THE Roadmap_Generator SHALL consider the user's current mastery level
3. WHEN a user is a beginner in a skill, THE Roadmap_Generator SHALL recommend foundational resources
4. WHEN a user has intermediate mastery, THE Roadmap_Generator SHALL recommend advanced topics and best practices
5. WHEN suggesting projects, THE Roadmap_Generator SHALL provide project ideas that demonstrate the skill at the appropriate level

### Requirement 19: Progress Tracking and Analytics

**User Story:** As a developer, I want to track my learning progress over time, so that I can see how my skills are improving.

#### Acceptance Criteria

1. THE CareerCoach SHALL maintain a history of mastery level changes for each skill
2. WHEN a user views progress analytics, THE CareerCoach SHALL display mastery improvements over time
3. WHEN showing progress, THE CareerCoach SHALL highlight skills with the most improvement
4. WHEN displaying analytics, THE CareerCoach SHALL show total XP earned and learning streak information
5. WHEN a user completes milestones, THE CareerCoach SHALL record completion dates and display them in a timeline

### Requirement 20: API for External Integrations

**User Story:** As a university administrator, I want to integrate CareerOS data into our systems, so that we can track student industry alignment.

#### Acceptance Criteria

1. THE CareerCoach SHALL provide a REST API for external system integration
2. WHEN an authorized system requests user data, THE CareerCoach SHALL return skill profiles and mastery levels in JSON format
3. WHEN requesting market intelligence, THE CareerCoach SHALL provide aggregated demand data without exposing individual job listings
4. WHEN accessing the API, THE CareerCoach SHALL require authentication tokens
5. THE CareerCoach SHALL rate-limit API requests to prevent abuse
6. WHEN a user opts out of data sharing, THE CareerCoach SHALL exclude their data from API responses


### Requirement 21: Cloud Storage Infrastructure

**User Story:** As a system administrator, I want scalable cloud storage for user data and market intelligence, so that the system can handle growth without storage limitations.

#### Acceptance Criteria

1. WHEN a user uploads a resume, THE CareerCoach SHALL store it in S3 with encryption at rest
2. WHEN storing project metadata, THE CareerCoach SHALL organize files by user ID and repository ID in S3
3. WHEN market data snapshots are created, THE CareerCoach SHALL store them in S3 with weekly partitioning
4. WHEN resume files are older than 90 days, THE CareerCoach SHALL automatically archive them to Glacier storage
5. THE CareerCoach SHALL maintain 12 weeks of historical job listing snapshots for trend analysis

### Requirement 22: Compute Scalability

**User Story:** As a system administrator, I want auto-scaling compute resources, so that the system handles variable load efficiently.

#### Acceptance Criteria

1. WHEN API traffic increases, THE CareerCoach SHALL automatically scale ECS tasks between 2 and 10 instances
2. WHEN market data refreshes, THE CareerCoach SHALL trigger a Lambda function to process job listings
3. WHEN user mastery data changes, THE CareerCoach SHALL trigger a Lambda function to recalculate impact scores
4. WHEN project evaluation requests are queued, THE CareerCoach SHALL process them asynchronously via Lambda
5. THE CareerCoach SHALL schedule weekly market refresh tasks using EventBridge cron triggers

### Requirement 23: Database Performance and Scalability

**User Story:** As a system administrator, I want optimized database architecture, so that the system provides fast responses at scale.

#### Acceptance Criteria

1. WHEN storing relational data (users, skills, roadmaps), THE CareerCoach SHALL use RDS PostgreSQL with Multi-AZ deployment
2. WHEN storing high-throughput skill matrices, THE CareerCoach SHALL use DynamoDB with partition key on user ID
3. WHEN querying impact scores, THE CareerCoach SHALL use DynamoDB Global Secondary Index for fast ranking
4. WHEN caching frequently accessed data, THE CareerCoach SHALL use ElastiCache Redis with 1-hour TTL for impact scores
5. WHEN caching market intelligence, THE CareerCoach SHALL use ElastiCache Redis with 24-hour TTL for top skills
6. THE CareerCoach SHALL enable automatic backups for RDS with 7-day retention

### Requirement 24: ML Infrastructure for Advanced Evaluation

**User Story:** As a system administrator, I want ML infrastructure for model training and inference, so that project evaluation improves over time.

#### Acceptance Criteria

1. WHEN training custom evaluation models, THE CareerCoach SHALL use SageMaker for model training and hosting
2. WHEN processing large batches of job listings, THE CareerCoach SHALL use AWS Batch with Spot instances
3. WHEN computing semantic similarity, THE CareerCoach SHALL use pre-trained embedding models hosted on SageMaker
4. WHEN updating similarity matrices, THE CareerCoach SHALL use SageMaker Batch Transform for weekly computation
5. THE CareerCoach SHALL version ML models and support A/B testing of evaluation algorithms

### Requirement 25: Infrastructure Monitoring and Observability

**User Story:** As a system administrator, I want comprehensive monitoring, so that I can detect and resolve issues quickly.

#### Acceptance Criteria

1. WHEN application events occur, THE CareerCoach SHALL log them to CloudWatch with structured JSON format
2. WHEN API requests are processed, THE CareerCoach SHALL trace them using X-Ray for performance analysis
3. WHEN system metrics exceed thresholds, THE CareerCoach SHALL trigger CloudWatch alarms
4. THE CareerCoach SHALL maintain dashboards showing: API latency, error rates, database connections, and queue depth
5. WHEN errors occur, THE CareerCoach SHALL capture stack traces and context for debugging

### Requirement 26: Security and Compliance Infrastructure

**User Story:** As a system administrator, I want security controls at the infrastructure level, so that user data is protected.

#### Acceptance Criteria

1. WHEN storing data in S3, THE CareerCoach SHALL enable server-side encryption (SSE-S3)
2. WHEN storing data in RDS, THE CareerCoach SHALL enable encryption at rest using AWS KMS
3. WHEN storing data in DynamoDB, THE CareerCoach SHALL enable encryption at rest
4. WHEN transmitting data to ElastiCache, THE CareerCoach SHALL use TLS encryption in transit
5. THE CareerCoach SHALL deploy databases in private VPC subnets with no public internet access
6. WHEN services communicate, THE CareerCoach SHALL use IAM roles instead of access keys
7. THE CareerCoach SHALL implement WAF rules to protect against common web exploits

### Requirement 27: Deployment and CI/CD Infrastructure

**User Story:** As a developer, I want automated deployment pipelines, so that code changes are deployed safely and quickly.

#### Acceptance Criteria

1. WHEN code is committed, THE CareerCoach SHALL run automated tests via GitHub Actions
2. WHEN tests pass, THE CareerCoach SHALL build Docker images and push to ECR
3. WHEN deploying to production, THE CareerCoach SHALL use blue/green deployment for zero downtime
4. WHEN deployment fails, THE CareerCoach SHALL automatically rollback to the previous version
5. THE CareerCoach SHALL maintain separate environments: development, staging, and production
6. WHEN deploying database migrations, THE CareerCoach SHALL ensure forward compatibility

### Requirement 28: Cost Optimization

**User Story:** As a system administrator, I want cost-optimized infrastructure, so that the system operates efficiently within budget.

#### Acceptance Criteria

1. WHEN processing batch jobs, THE CareerCoach SHALL use Spot instances to reduce compute costs by 70%
2. WHEN storing infrequently accessed data, THE CareerCoach SHALL use S3 Intelligent-Tiering
3. WHEN traffic is low, THE CareerCoach SHALL scale down ECS tasks to minimum capacity
4. WHEN using Lambda functions, THE CareerCoach SHALL optimize memory allocation to reduce costs
5. THE CareerCoach SHALL compress job listing snapshots before storing in S3
6. WHEN using DynamoDB, THE CareerCoach SHALL use on-demand pricing for variable workloads

### Requirement 29: Disaster Recovery and High Availability

**User Story:** As a system administrator, I want disaster recovery capabilities, so that the system can recover from failures.

#### Acceptance Criteria

1. WHEN RDS fails, THE CareerCoach SHALL automatically failover to the standby instance in another availability zone
2. THE CareerCoach SHALL maintain automated daily backups of RDS with 7-day retention
3. THE CareerCoach SHALL enable point-in-time recovery for RDS within the last 7 days
4. WHEN S3 data is deleted, THE CareerCoach SHALL support recovery from versioning within 30 days
5. THE CareerCoach SHALL replicate critical data across multiple availability zones
6. WHEN a complete region failure occurs, THE CareerCoach SHALL have documented recovery procedures

### Requirement 30: API Gateway and Rate Limiting

**User Story:** As a system administrator, I want API gateway infrastructure, so that external access is controlled and protected.

#### Acceptance Criteria

1. WHEN external systems access the API, THE CareerCoach SHALL route requests through API Gateway
2. WHEN API requests exceed rate limits, THE CareerCoach SHALL throttle requests and return 429 status
3. WHEN serving static assets, THE CareerCoach SHALL use CloudFront CDN to reduce latency
4. WHEN API responses are large, THE CareerCoach SHALL compress them using gzip
5. THE CareerCoach SHALL implement CORS policies to restrict cross-origin requests
