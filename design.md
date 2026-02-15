# CodeMentor AI - System Design Document

## Executive Summary

CodeMentor AI is a Developer Intelligence Platform-as-a-Service that transforms code history into actionable growth intelligence. This document outlines the technical architecture, component design, data flows, and implementation strategy.

**Version:** 1.0  
**Date:** February 15, 2026  
**Status:** Design Phase

---

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Layer                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Dashboard│  │VS Code   │  │GitHub App│  │Enterprise│   │
│  │  (React) │  │Extension │  │          │  │  Portal  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      API Gateway                            │
│              (FastAPI + Authentication)                     │
└─────────────────────────────────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   Integration Layer                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                 │
│  │ GitHub   │  │ GitLab   │  │Bitbucket │                 │
│  │ Adapter  │  │ Adapter  │  │ Adapter  │                 │
│  └──────────┘  └──────────┘  └──────────┘                 │
└─────────────────────────────────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   Core AI Engine                            │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Static Analyzer  │  Pattern Detector              │    │
│  ├────────────────────────────────────────────────────┤    │
│  │  Commit Intelligence  │  Bug Predictor             │    │
│  ├────────────────────────────────────────────────────┤    │
│  │  Learning Generator  │  Skill Profiler             │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Data Layer                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │PostgreSQL│  │  Redis   │  │  S3/Blob │  │ Vector DB│   │
│  │          │  │  Cache   │  │  Storage │  │ (Pinecone)│  │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Technology Stack

**Backend Services:**
- FastAPI (Python 3.11+) - API framework
- Celery - Async task queue
- Redis - Cache & message broker
- PostgreSQL - Primary database
- SQLAlchemy - ORM

**AI/ML Stack:**
- Tree-sitter - Code parsing
- scikit-learn - ML models
- TensorFlow - Deep learning
- LangChain - LLM orchestration
- OpenAI API / Anthropic Claude - LLM intelligence

**Frontend:**
- React 18 + TypeScript
- Vite - Build tool
- TanStack Query - Data fetching
- Recharts - Visualizations
- Tailwind CSS - Styling

**Infrastructure:**
- Docker + Docker Compose
- Kubernetes - Production orchestration
- GitHub Actions - CI/CD
- AWS/GCP - Cloud hosting
- Terraform - IaC

---

## 2. Component Design

### 2.1 Integration Layer

#### GitHub Adapter

**Purpose:** Interface with GitHub API and webhooks

**Responsibilities:**
- OAuth authentication flow
- Repository data fetching
- Webhook event handling
- Rate limit management
- Incremental sync

**Key Methods:**
```python
class GitHubAdapter:
    async def authenticate(oauth_code: str) -> AccessToken
    async def fetch_repository(repo_url: str) -> Repository
    async def get_commits(repo_id: str, since: datetime) -> List[Commit]
    async def get_pull_requests(repo_id: str) -> List[PullRequest]
    async def register_webhook(repo_id: str, events: List[str]) -> Webhook
```

**Data Models:**
```python
@dataclass
class Repository:
    id: str
    name: str
    owner: str
    language: str
    default_branch: str
    
@dataclass
class Commit:
    sha: str
    message: str
    author: str
    timestamp: datetime
    files_changed: List[FileChange]
    diff: str
```

#### GitLab & Bitbucket Adapters
Similar structure with platform-specific implementations

**Design Pattern:** Adapter pattern with common interface

```python
class VCSAdapter(ABC):
    @abstractmethod
    async def fetch_repository(repo_url: str) -> Repository
    @abstractmethod
    async def get_commits(repo_id: str) -> List[Commit]
```

---

### 2.2 Core AI Engine

#### 2.2.1 Static Analyzer Module

**Purpose:** Parse and analyze code structure

**Components:**

1. **AST Parser**
   - Uses Tree-sitter for multi-language support
   - Extracts syntax tree
   - Identifies code constructs

2. **Code Smell Detector**
   - Long methods (>50 lines)
   - Deep nesting (>4 levels)
   - High cyclomatic complexity
   - Duplicate code blocks
   - Magic numbers
   - God classes

3. **Security Scanner**
   - SQL injection patterns
   - XSS vulnerabilities
   - Hardcoded credentials
   - Insecure dependencies
   - Missing input validation

**Architecture:**
```python
class StaticAnalyzer:
    def __init__(self):
        self.parser = TreeSitterParser()
        self.detectors = [
            CodeSmellDetector(),
            SecurityScanner(),
            ComplexityAnalyzer()
        ]
    
    async def analyze_file(self, file_content: str, language: str) -> AnalysisResult:
        ast = self.parser.parse(file_content, language)
        issues = []
        for detector in self.detectors:
            issues.extend(detector.detect(ast))
        return AnalysisResult(issues=issues, metrics=self._calculate_metrics(ast))
```

**Output:**
```python
@dataclass
class AnalysisResult:
    issues: List[Issue]
    metrics: CodeMetrics
    complexity_score: float
    maintainability_index: float
```

#### 2.2.2 Pattern Detection Engine

**Purpose:** Identify behavioral patterns from commit history

**Analysis Dimensions:**


1. **Temporal Patterns**
   - Commit frequency distribution
   - Time-of-day patterns
   - Weekend vs weekday behavior
   - Deadline proximity effects

2. **Error Patterns**
   - Recurring bug types
   - Common mistake categories
   - Fix-revert cycles
   - Regression patterns

3. **Refactoring Patterns**
   - Code improvement frequency
   - Refactoring triggers
   - Quality improvement trends

4. **Testing Patterns**
   - Test coverage evolution
   - TDD adherence
   - Test quality metrics

**Implementation:**
```python
class PatternDetector:
    def __init__(self):
        self.temporal_analyzer = TemporalAnalyzer()
        self.error_analyzer = ErrorPatternAnalyzer()
        self.refactor_analyzer = RefactorAnalyzer()
        
    async def detect_patterns(self, commits: List[Commit]) -> DeveloperFingerprint:
        temporal = self.temporal_analyzer.analyze(commits)
        errors = self.error_analyzer.analyze(commits)
        refactoring = self.refactor_analyzer.analyze(commits)
        
        return DeveloperFingerprint(
            temporal_patterns=temporal,
            error_patterns=errors,
            refactoring_patterns=refactoring,
            confidence_score=self._calculate_confidence(commits)
        )
```

**Machine Learning Models:**
- K-Means clustering for pattern grouping
- Time series analysis for temporal patterns
- Association rule mining for error correlations

#### 2.2.3 Commit Intelligence Engine

**Purpose:** Analyze individual commits for learning insights

**Process Flow:**


```
1. Identify commit type (feature, bugfix, refactor, docs)
2. Extract code changes (diff analysis)
3. Classify change impact (high, medium, low)
4. Generate commit summary
5. Link related commits (bug introduction → bug fix)
```

**Error Archaeology Algorithm:**
```python
class ErrorArchaeologyEngine:
    async def analyze_bug_lifecycle(self, bug_fix_commit: Commit) -> BugInsight:
        # Step 1: Find bug-introducing commit
        introducing_commit = await self._find_bug_origin(bug_fix_commit)
        
        # Step 2: Extract code changes
        before_code = introducing_commit.get_file_content()
        after_code = bug_fix_commit.get_file_content()
        
        # Step 3: LLM analysis
        analysis = await self.llm.analyze({
            "bug_introduction": before_code,
            "bug_fix": after_code,
            "commit_messages": [introducing_commit.message, bug_fix_commit.message]
        })
        
        # Step 4: Generate learning module
        return BugInsight(
            root_cause=analysis.root_cause,
            prevention_strategy=analysis.prevention,
            learning_module=self._generate_lesson(analysis),
            similar_patterns=await self._find_similar_bugs(analysis)
        )
```

**Git Blame Integration:**
- Use `git blame` to trace bug origins
- Analyze time between introduction and fix
- Identify delayed detection patterns

#### 2.2.4 Bug Prediction Engine

**Purpose:** Predict potential bugs before they occur

**Features:**


1. **File-Level Risk Scoring**
   - Historical bug density
   - Code complexity metrics
   - Change frequency
   - Author experience level

2. **Module-Level Prediction**
   - Dependency analysis
   - Coupling metrics
   - Test coverage gaps

3. **Real-Time PR Analysis**
   - Diff-based risk assessment
   - Pattern matching against known issues
   - Complexity delta calculation

**ML Model Architecture:**
```python
class BugPredictor:
    def __init__(self):
        self.model = self._load_model()  # Random Forest or XGBoost
        self.feature_extractor = FeatureExtractor()
        
    async def predict_risk(self, file_path: str, code: str, history: List[Commit]) -> RiskScore:
        features = self.feature_extractor.extract({
            'code': code,
            'history': history,
            'complexity': calculate_complexity(code),
            'churn': calculate_churn(history),
            'author_experience': get_author_experience(history)
        })
        
        risk_probability = self.model.predict_proba(features)[0][1]
        
        return RiskScore(
            probability=risk_probability,
            risk_level=self._classify_risk(risk_probability),
            contributing_factors=self._explain_prediction(features),
            recommendations=self._generate_recommendations(features)
        )
```

**Training Data:**
- Historical bug-fix commits labeled as positive examples
- Clean commits labeled as negative examples
- Features: complexity, churn, author experience, time metrics

#### 2.2.5 Learning Path Generator

**Purpose:** Create personalized learning modules

**Components:**


1. **Weakness Identifier**
   - Analyzes skill heatmap
   - Identifies knowledge gaps
   - Prioritizes learning areas

2. **Content Generator**
   - LLM-generated micro-lessons
   - Code examples from developer's own mistakes
   - Practice problems tailored to weak areas

3. **Adaptive Sequencing**
   - Orders lessons by dependency
   - Adjusts difficulty progressively
   - Incorporates spaced repetition

**Implementation:**
```python
class LearningPathGenerator:
    def __init__(self):
        self.llm = LLMClient()
        self.content_db = ContentDatabase()
        
    async def generate_path(self, developer_profile: DeveloperProfile) -> LearningPath:
        # Identify weak areas
        weak_areas = self._identify_weaknesses(developer_profile.skill_heatmap)
        
        # Generate lessons for each area
        lessons = []
        for area in weak_areas:
            lesson = await self._generate_lesson(
                topic=area.topic,
                context=developer_profile.error_history,
                difficulty=area.current_level
            )
            lessons.append(lesson)
        
        # Sequence lessons
        ordered_lessons = self._sequence_lessons(lessons, developer_profile)
        
        return LearningPath(
            lessons=ordered_lessons,
            estimated_duration=self._estimate_duration(ordered_lessons),
            milestones=self._define_milestones(ordered_lessons)
        )
    
    async def _generate_lesson(self, topic: str, context: List[Error], difficulty: int) -> Lesson:
        prompt = f"""
        Create a micro-lesson on {topic} for a developer who has made these mistakes:
        {self._format_errors(context)}
        
        Difficulty level: {difficulty}/10
        
        Include:
        1. Concept explanation
        2. Common pitfalls (based on their history)
        3. Best practices
        4. Practice problem
        """
        
        content = await self.llm.generate(prompt)
        return Lesson(topic=topic, content=content, difficulty=difficulty)
```

#### 2.2.6 Skill Profiler

**Purpose:** Generate multi-dimensional skill assessment

**Skill Dimensions:**


1. **Backend Development** (0-100)
   - API design quality
   - Database usage patterns
   - Error handling
   - Performance optimization

2. **Security Awareness** (0-100)
   - Vulnerability frequency
   - Security best practices
   - Input validation
   - Authentication patterns

3. **Testing Discipline** (0-100)
   - Test coverage
   - Test quality
   - TDD adherence
   - Edge case handling

4. **Architecture Design** (0-100)
   - Code organization
   - Design patterns usage
   - Modularity
   - Separation of concerns

5. **Code Optimization** (0-100)
   - Algorithm efficiency
   - Resource usage
   - Performance awareness
   - Scalability considerations

**Scoring Algorithm:**
```python
class SkillProfiler:
    def calculate_skill_scores(self, developer_data: DeveloperData) -> SkillHeatmap:
        scores = {}
        
        # Backend score
        scores['backend'] = self._calculate_backend_score(
            api_quality=developer_data.api_patterns,
            db_usage=developer_data.database_patterns,
            error_handling=developer_data.error_handling_quality
        )
        
        # Security score
        scores['security'] = self._calculate_security_score(
            vulnerabilities=developer_data.security_issues,
            best_practices=developer_data.security_patterns
        )
        
        # Testing score
        scores['testing'] = self._calculate_testing_score(
            coverage=developer_data.test_coverage,
            quality=developer_data.test_quality
        )
        
        # Architecture score
        scores['architecture'] = self._calculate_architecture_score(
            organization=developer_data.code_organization,
            patterns=developer_data.design_patterns
        )
        
        # Optimization score
        scores['optimization'] = self._calculate_optimization_score(
            efficiency=developer_data.algorithm_efficiency,
            performance=developer_data.performance_metrics
        )
        
        return SkillHeatmap(
            scores=scores,
            timestamp=datetime.now(),
            confidence=self._calculate_confidence(developer_data)
        )
```

---

## 3. Data Models

### 3.1 Core Entities

**Developer Profile:**
```python
class DeveloperProfile(BaseModel):
    id: UUID
    username: str
    email: str
    connected_accounts: List[ConnectedAccount]
    skill_heatmap: SkillHeatmap
    coding_fingerprint: DeveloperFingerprint
    learning_path: Optional[LearningPath]
    created_at: datetime
    updated_at: datetime
```

**Repository:**
```python
class Repository(BaseModel):
    id: UUID
    platform: str  # github, gitlab, bitbucket
    external_id: str
    name: str
    owner: str
    language: str
    analysis_status: AnalysisStatus
    last_analyzed: datetime
    metrics: RepositoryMetrics
```

**Commit Analysis:**
```python
class CommitAnalysis(BaseModel):
    id: UUID
    commit_sha: str
    repository_id: UUID
    developer_id: UUID
    commit_type: CommitType  # feature, bugfix, refactor, docs
    impact_level: ImpactLevel  # high, medium, low
    issues_found: List[Issue]
    complexity_delta: float
    risk_score: float
    learning_insights: List[LearningInsight]
    analyzed_at: datetime
```

**Bug Insight:**
```python
class BugInsight(BaseModel):
    id: UUID
    bug_fix_commit: str
    bug_intro_commit: str
    root_cause: str
    prevention_strategy: str
    learning_module: LearningModule
    similar_patterns: List[str]
    time_to_fix: timedelta
```

### 3.2 Database Schema

**PostgreSQL Tables:**


```sql
-- Developers
CREATE TABLE developers (
    id UUID PRIMARY KEY,
    username VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Repositories
CREATE TABLE repositories (
    id UUID PRIMARY KEY,
    platform VARCHAR(50) NOT NULL,
    external_id VARCHAR(255) NOT NULL,
    name VARCHAR(255) NOT NULL,
    owner VARCHAR(255) NOT NULL,
    language VARCHAR(50),
    analysis_status VARCHAR(50),
    last_analyzed TIMESTAMP,
    UNIQUE(platform, external_id)
);

-- Commits
CREATE TABLE commits (
    id UUID PRIMARY KEY,
    sha VARCHAR(255) NOT NULL,
    repository_id UUID REFERENCES repositories(id),
    developer_id UUID REFERENCES developers(id),
    message TEXT,
    timestamp TIMESTAMP,
    files_changed INTEGER,
    lines_added INTEGER,
    lines_deleted INTEGER,
    UNIQUE(sha, repository_id)
);

-- Commit Analyses
CREATE TABLE commit_analyses (
    id UUID PRIMARY KEY,
    commit_id UUID REFERENCES commits(id),
    commit_type VARCHAR(50),
    impact_level VARCHAR(50),
    complexity_delta FLOAT,
    risk_score FLOAT,
    analyzed_at TIMESTAMP DEFAULT NOW()
);

-- Issues
CREATE TABLE issues (
    id UUID PRIMARY KEY,
    commit_analysis_id UUID REFERENCES commit_analyses(id),
    issue_type VARCHAR(100),
    severity VARCHAR(50),
    description TEXT,
    file_path VARCHAR(500),
    line_number INTEGER
);

-- Skill Heatmaps
CREATE TABLE skill_heatmaps (
    id UUID PRIMARY KEY,
    developer_id UUID REFERENCES developers(id),
    backend_score FLOAT,
    security_score FLOAT,
    testing_score FLOAT,
    architecture_score FLOAT,
    optimization_score FLOAT,
    timestamp TIMESTAMP DEFAULT NOW()
);

-- Learning Modules
CREATE TABLE learning_modules (
    id UUID PRIMARY KEY,
    developer_id UUID REFERENCES developers(id),
    topic VARCHAR(255),
    content TEXT,
    difficulty INTEGER,
    completed BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Bug Insights
CREATE TABLE bug_insights (
    id UUID PRIMARY KEY,
    bug_fix_commit_id UUID REFERENCES commits(id),
    bug_intro_commit_id UUID REFERENCES commits(id),
    root_cause TEXT,
    prevention_strategy TEXT,
    time_to_fix INTERVAL,
    created_at TIMESTAMP DEFAULT NOW()
);
```

### 3.3 Caching Strategy

**Redis Cache Layers:**


1. **API Response Cache**
   - TTL: 5 minutes
   - Key pattern: `api:endpoint:params:hash`
   - Invalidation: On new analysis completion

2. **Analysis Results Cache**
   - TTL: 1 hour
   - Key pattern: `analysis:commit:sha`
   - Invalidation: Manual or on re-analysis

3. **Skill Profile Cache**
   - TTL: 15 minutes
   - Key pattern: `profile:developer:id`
   - Invalidation: On new commit analysis

4. **Session Cache**
   - TTL: 24 hours
   - Key pattern: `session:token`

**Implementation:**
```python
class CacheManager:
    def __init__(self, redis_client: Redis):
        self.redis = redis_client
        
    async def get_or_compute(self, key: str, compute_fn: Callable, ttl: int = 300):
        cached = await self.redis.get(key)
        if cached:
            return json.loads(cached)
        
        result = await compute_fn()
        await self.redis.setex(key, ttl, json.dumps(result))
        return result
```

---

## 4. API Design

### 4.1 Authentication

**OAuth 2.0 Flow:**
```
1. Client redirects to /auth/github
2. User authorizes on GitHub
3. GitHub redirects to /auth/github/callback with code
4. Backend exchanges code for access token
5. Backend creates session and returns JWT
6. Client includes JWT in Authorization header
```

**JWT Structure:**
```json
{
  "sub": "developer_id",
  "email": "user@example.com",
  "exp": 1234567890,
  "scopes": ["read:profile", "write:analysis"]
}
```

### 4.2 Core Endpoints

#### POST /api/v1/repositories/analyze
**Purpose:** Trigger repository analysis

**Request:**
```json
{
  "repository_url": "https://github.com/user/repo",
  "analysis_depth": "full",  // full, incremental, quick
  "options": {
    "include_history": true,
    "max_commits": 1000
  }
}
```

**Response:**
```json
{
  "job_id": "uuid",
  "status": "queued",
  "estimated_duration": "5m",
  "webhook_url": "https://api.codementor.ai/webhooks/job/uuid"
}
```

#### GET /api/v1/developers/{developer_id}/profile
**Purpose:** Retrieve developer skill profile

**Response:**
```json
{
  "developer_id": "uuid",
  "username": "johndoe",
  "skill_heatmap": {
    "backend": 75,
    "security": 60,
    "testing": 85,
    "architecture": 70,
    "optimization": 65
  },
  "coding_fingerprint": {
    "commit_frequency": "high",
    "preferred_hours": [9, 10, 14, 15, 16],
    "refactoring_tendency": "medium",
    "testing_discipline": "high"
  },
  "growth_trend": {
    "direction": "improving",
    "rate": 0.15,
    "strongest_improvement": "testing"
  },
  "last_updated": "2026-02-15T10:30:00Z"
}
```

#### POST /api/v1/predict/risk
**Purpose:** Predict risk for code changes

**Request:**
```json
{
  "repository_id": "uuid",
  "file_path": "src/auth/login.py",
  "code_diff": "...",
  "context": {
    "pull_request