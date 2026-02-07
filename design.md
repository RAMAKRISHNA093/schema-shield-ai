# Design Document — SchemaShield AI

## Overview

SchemaShield AI is a multi-agent system that prevents data pipeline failures by detecting and remediating schema drift in data sources. The system consists of four specialized AI agents that work together to learn schemas, monitor for changes, analyze impact, and generate fixes. The design emphasizes explainability, developer control through approval workflows, and robust property-based testing to ensure correctness.

### Key Design Principles

1. **Agent Specialization**: Each agent has a single, well-defined responsibility
2. **Explainability First**: All decisions and recommendations include clear natural language explanations
3. **Human-in-the-Loop**: Developers maintain control through explicit approval workflows
4. **Contract-Based Monitoring**: Schema contracts serve as the source of truth for expected data structure
5. **Testability**: All core behaviors are expressed as testable properties

## Architecture

### System Architecture

SchemaShield AI follows a multi-agent architecture where specialized agents communicate through well-defined interfaces. The system is designed as a service that integrates with existing data infrastructure.

```
┌─────────────────────────────────────────────────────────────┐
│                     SchemaShield AI Service                  │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────────┐      ┌──────────────────┐            │
│  │ Schema Learning  │      │ Drift Detection  │            │
│  │     Agent        │──────│     Agent        │            │
│  └──────────────────┘      └──────────────────┘            │
│           │                         │                        │
│           │                         │                        │
│           ▼                         ▼                        │
│  ┌──────────────────────────────────────────┐              │
│  │         Schema Contract Store            │              │
│  │      (Versioned Schema Repository)       │              │
│  └──────────────────────────────────────────┘              │
│           │                         │                        │
│           │                         ▼                        │
│           │                ┌──────────────────┐             │
│           │                │ Impact Reasoning │             │
│           │                │     Agent        │             │
│           │                └──────────────────┘             │
│           │                         │                        │
│           │                         ▼                        │
│           │                ┌──────────────────┐             │
│           └───────────────▶│ Fix Generation   │             │
│                            │     Agent        │             │
│                            └──────────────────┘             │
│                                     │                        │
│                                     ▼                        │
│                            ┌──────────────────┐             │
│                            │ Approval Workflow│             │
│                            │     Service      │             │
│                            └──────────────────┘             │
│                                                               │
└─────────────────────────────────────────────────────────────┘
         │                    │                    │
         ▼                    ▼                    ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ Data Sources │    │  Pipelines   │    │  Dashboards  │
│ (DB, API,    │    │  (dbt,       │    │  & ML Models │
│  Files)      │    │   Airflow)   │    │              │
└──────────────┘    └──────────────┘    └──────────────┘
```

### Agent Responsibilities

**Schema Learning Agent**
- Connects to data sources (databases, APIs, files)
- Infers schema from sample data
- Creates versioned schema contracts
- Validates and stores approved schemas

**Drift Detection Agent**
- Monitors data sources on configurable schedules
- Compares incoming data against schema contracts
- Detects column name changes, type changes, structural changes
- Classifies drift severity (breaking, non-breaking, warning)
- Tracks drift history

**Impact Reasoning Agent**
- Maps data lineage from sources to consumers
- Identifies affected pipelines, dashboards, and models
- Assesses impact severity
- Generates natural language explanations of impacts
- Creates visual dependency graphs

**Fix Generation Agent**
- Generates updated transformation code for detected changes
- Supports multiple pipeline frameworks (dbt, Airflow, etc.)
- Provides multiple fix strategies when applicable
- Includes explanatory comments in generated code
- Formats fixes for developer review

### Communication Patterns

Agents communicate through:
1. **Shared Data Store**: Schema Contract Store for persistent state
2. **Event Bus**: Asynchronous notifications for drift events
3. **API Contracts**: Synchronous request/response for fix generation
4. **Message Queue**: Work distribution for monitoring tasks

## Components and Interfaces

### Schema Learning Agent

**Input Interface**
```typescript
interface DataSourceConnection {
  sourceId: string;
  sourceType: 'database' | 'api' | 'file';
  connectionConfig: {
    host?: string;
    port?: number;
    credentials: EncryptedCredentials;
    path?: string;
    endpoint?: string;
  };
  samplingConfig: {
    sampleSize: number;
    samplingMethod: 'random' | 'recent' | 'full';
  };
}

interface LearnSchemaRequest {
  connection: DataSourceConnection;
  options: {
    inferConstraints: boolean;
    inferRelationships: boolean;
    confidenceThreshold: number;
  };
}
```

**Output Interface**
```typescript
interface SchemaContract {
  contractId: string;
  sourceId: string;
  version: number;
  createdAt: timestamp;
  status: 'draft' | 'approved' | 'deprecated';
  schema: {
    columns: Column[];
    constraints: Constraint[];
    relationships: Relationship[];
  };
  metadata: {
    sampleSize: number;
    confidenceScore: number;
    inferenceMethod: string;
  };
}

interface Column {
  name: string;
  dataType: string;
  nullable: boolean;
  constraints: string[];
  statistics: {
    distinctCount?: number;
    nullCount?: number;
    minValue?: any;
    maxValue?: any;
  };
}
```

**Core Operations**
- `learnSchema(request: LearnSchemaRequest): SchemaContract`
- `validateSchema(contract: SchemaContract): ValidationResult`
- `approveSchema(contractId: string, userId: string): void`
- `versionSchema(contractId: string): SchemaContract`

### Drift Detection Agent

**Input Interface**
```typescript
interface MonitoringConfig {
  sourceId: string;
  contractId: string;
  schedule: CronExpression;
  sensitivity: 'strict' | 'moderate' | 'lenient';
  alertThresholds: {
    breakingChange: boolean;
    nonBreakingChange: boolean;
    warningLevel: boolean;
  };
}

interface MonitorRequest {
  sourceId: string;
  contractId: string;
  sampleData: any[];
}
```

**Output Interface**
```typescript
interface DriftEvent {
  eventId: string;
  sourceId: string;
  contractId: string;
  detectedAt: timestamp;
  severity: 'breaking' | 'non-breaking' | 'warning';
  changes: SchemaChange[];
  affectedColumns: string[];
  explanation: string;
}

interface SchemaChange {
  changeType: 'column_added' | 'column_removed' | 'column_renamed' | 
               'type_changed' | 'constraint_violated' | 'structure_changed';
  location: string;
  before: any;
  after: any;
  severity: 'breaking' | 'non-breaking' | 'warning';
  confidence: number;
}
```

**Core Operations**
- `detectDrift(request: MonitorRequest): DriftEvent | null`
- `classifyDrift(changes: SchemaChange[]): Severity`
- `trackDriftHistory(eventId: string): void`
- `markFalsePositive(eventId: string, feedback: string): void`

### Impact Reasoning Agent

**Input Interface**
```typescript
interface ImpactAnalysisRequest {
  driftEvent: DriftEvent;
  lineageGraph: DataLineageGraph;
}

interface DataLineageGraph {
  nodes: LineageNode[];
  edges: LineageEdge[];
}

interface LineageNode {
  nodeId: string;
  nodeType: 'source' | 'pipeline' | 'dashboard' | 'model';
  name: string;
  framework?: string;
  metadata: Record<string, any>;
}
```

**Output Interface**
```typescript
interface ImpactAnalysis {
  analysisId: string;
  driftEventId: string;
  affectedComponents: AffectedComponent[];
  blastRadius: {
    directImpact: number;
    transitiveImpact: number;
    totalAffected: number;
  };
  visualGraph: DependencyGraph;
  explanation: string;
}

interface AffectedComponent {
  componentId: string;
  componentType: string;
  componentName: string;
  impactSeverity: 'critical' | 'high' | 'medium' | 'low';
  reason: string;
  affectedFields: string[];
  suggestedAction: string;
}
```

**Core Operations**
- `analyzeImpact(request: ImpactAnalysisRequest): ImpactAnalysis`
- `buildLineageGraph(sourceId: string): DataLineageGraph`
- `explainImpact(componentId: string, driftEvent: DriftEvent): string`
- `generateVisualGraph(analysis: ImpactAnalysis): DependencyGraph`

### Fix Generation Agent

**Input Interface**
```typescript
interface FixGenerationRequest {
  driftEvent: DriftEvent;
  impactAnalysis: ImpactAnalysis;
  targetFramework: 'dbt' | 'airflow' | 'spark' | 'pandas';
  preferences: {
    includeComments: boolean;
    generateTests: boolean;
    multipleStrategies: boolean;
  };
}
```

**Output Interface**
```typescript
interface FixSuggestion {
  suggestionId: string;
  driftEventId: string;
  strategy: string;
  confidence: number;
  affectedFiles: FileFix[];
  explanation: string;
  estimatedEffort: 'low' | 'medium' | 'high';
  risks: string[];
}

interface FileFix {
  filePath: string;
  framework: string;
  changes: CodeChange[];
  diff: string;
}

interface CodeChange {
  changeType: 'add' | 'modify' | 'remove';
  lineNumber: number;
  before: string;
  after: string;
  comment: string;
}
```

**Core Operations**
- `generateFix(request: FixGenerationRequest): FixSuggestion[]`
- `validateFix(suggestion: FixSuggestion): ValidationResult`
- `applyFix(suggestionId: string, approval: Approval): ApplyResult`

### Approval Workflow Service

**Input Interface**
```typescript
interface ApprovalRequest {
  suggestionId: string;
  userId: string;
  action: 'approve' | 'reject' | 'modify';
  modifications?: FileFix[];
  feedback?: string;
}
```

**Output Interface**
```typescript
interface ApprovalRecord {
  recordId: string;
  suggestionId: string;
  userId: string;
  action: 'approve' | 'reject' | 'modify';
  timestamp: timestamp;
  modifications?: FileFix[];
  feedback?: string;
  appliedAt?: timestamp;
}
```

**Core Operations**
- `submitApproval(request: ApprovalRequest): ApprovalRecord`
- `getApprovalHistory(suggestionId: string): ApprovalRecord[]`
- `auditApprovals(filters: AuditFilters): ApprovalRecord[]`

## Data Models

### Schema Contract Model

The schema contract is the central data model representing the expected structure of a data source.

```typescript
interface SchemaContract {
  // Identity
  contractId: string;           // UUID
  sourceId: string;             // Reference to data source
  version: number;              // Monotonically increasing version
  
  // Lifecycle
  status: 'draft' | 'approved' | 'deprecated';
  createdAt: timestamp;
  approvedAt?: timestamp;
  approvedBy?: string;
  deprecatedAt?: timestamp;
  
  // Schema Definition
  schema: {
    columns: Column[];
    constraints: Constraint[];
    relationships: Relationship[];
  };
  
  // Metadata
  metadata: {
    sampleSize: number;
    confidenceScore: number;      // 0.0 to 1.0
    inferenceMethod: string;
    tags: string[];
  };
}

interface Column {
  name: string;
  dataType: DataType;
  nullable: boolean;
  defaultValue?: any;
  constraints: string[];        // e.g., ['unique', 'primary_key']
  
  // Statistics from sample data
  statistics: {
    distinctCount?: number;
    nullCount?: number;
    minValue?: any;
    maxValue?: any;
    avgLength?: number;
    pattern?: string;           // Regex pattern for string columns
  };
  
  // Metadata
  description?: string;
  tags?: string[];
}

interface DataType {
  baseType: 'string' | 'integer' | 'float' | 'boolean' | 
