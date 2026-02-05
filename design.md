# Design Document: SysSim System Simulation Tool

## Overview

SysSim is a browser-based discrete event simulation tool that combines visual node-graph editing with AI-powered analysis. The system enables users to model distributed systems through an intuitive drag-and-drop interface, run deterministic simulations, and receive AI-generated insights about system behavior and performance bottlenecks.

The architecture follows a modular design with clear separation between the simulation engine, visual interface, and AI analysis components. All computation occurs client-side in the browser, with only AI analysis requiring external API calls to Amazon Bedrock.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Browser Client"
        UI[Visual Editor<br/>React Flow]
        DES[DES Engine<br/>Event Processing]
        Canvas[Canvas Renderer<br/>Particle Animation]
        State[State Manager<br/>Zustand/Redux]
        Storage[Local Storage<br/>Configuration Persistence]
    end
    
    subgraph "External Services"
        Lambda[AWS Lambda<br/>Bedrock Wrapper]
        Bedrock[Amazon Bedrock<br/>Claude 3.5 Sonnet]
    end
    
    UI --> State
    DES --> State
    Canvas --> State
    State --> Storage
    UI --> Lambda
    Lambda --> Bedrock
    
    classDef browser fill:#e1f5fe
    classDef external fill:#fff3e0
    class UI,DES,Canvas,State,Storage browser
    class Lambda,Bedrock external
```

### Component Architecture

The system is organized into four primary layers:

1. **Presentation Layer**: React Flow-based visual editor and Canvas-based particle renderer
2. **Business Logic Layer**: Discrete Event Simulation engine and state management
3. **Data Layer**: Local storage for configuration persistence
4. **Integration Layer**: Amazon Bedrock API integration for AI analysis

### Technology Stack

- **Frontend Framework**: React 18+ with TypeScript
- **Visual Editor**: React Flow v11+ for node-graph editing
- **Animation**: HTML5 Canvas for particle rendering
- **State Management**: Zustand for lightweight state management
- **Simulation Engine**: Custom discrete event simulation implementation
- **AI Integration**: Amazon Bedrock API with Claude 3.5 Sonnet
- **Storage**: Browser LocalStorage API
- **Build Tool**: Vite for fast development and optimized builds

## Components and Interfaces

### 1. Discrete Event Simulation Engine (DES_Engine)

The core simulation engine implements a priority queue-based event processing system.

```typescript
interface DESEngine {
  // Core simulation control
  start(): void;
  pause(): void;
  resume(): void;
  stop(): void;
  reset(): void;
  
  // Event processing
  scheduleEvent(event: SimulationEvent): void;
  processNextEvent(): SimulationEvent | null;
  
  // State access
  getCurrentTime(): number;
  getMetrics(): SimulationMetrics;
  isRunning(): boolean;
}

interface SimulationEvent {
  id: string;
  timestamp: number;
  type: EventType;
  sourceNodeId: string;
  targetNodeId?: string;
  payload: any;
}

interface EventPriorityQueue {
  enqueue(event: SimulationEvent): void;
  dequeue(): SimulationEvent | null;
  peek(): SimulationEvent | null;
  size(): number;
  clear(): void;
}
```

**Key Implementation Details**:
- Uses a binary heap-based priority queue for O(log n) event scheduling
- Maintains deterministic execution through timestamp-based ordering
- Supports time dilation through configurable speed multiplier
- Processes events in strict chronological order

### 2. Visual Editor (Visual_Editor)

Built on React Flow, provides drag-and-drop interface for system modeling.

```typescript
interface VisualEditor {
  // Node management
  addNode(type: NodeType, position: Position): string;
  removeNode(nodeId: string): void;
  updateNode(nodeId: string, updates: Partial<NodeData>): void;
  
  // Link management
  addLink(sourceId: string, targetId: string, config: LinkConfig): string;
  removeLink(linkId: string): void;
  updateLink(linkId: string, updates: Partial<LinkConfig>): void;
  
  // Graph operations
  lockGraph(): void;
  unlockGraph(): void;
  validateGraph(): ValidationResult;
}

interface NodeData {
  id: string;
  type: NodeType;
  position: Position;
  config: NodeConfig;
  state: NodeState;
}

interface LinkConfig {
  latency: number; // milliseconds
  bandwidth: number; // Mbps
  maxPackets: number;
}
```

**React Flow Integration**:
- Custom node components for each node type (Traffic Source, Load Balancer, Service, Database)
- Custom edge components with configurable properties
- Real-time visual feedback through node state updates
- Minimap and controls for navigation

### 3. Node Type Implementations

Each node type implements specific behavior patterns within the simulation.

```typescript
abstract class SimulationNode {
  abstract processEvent(event: SimulationEvent): SimulationEvent[];
  abstract getState(): NodeState;
  abstract reset(): void;
}

class TrafficSourceNode extends SimulationNode {
  private rps: number;
  private pattern: TrafficPattern;
  
  processEvent(event: SimulationEvent): SimulationEvent[] {
    // Generate requests based on RPS configuration
    // Schedule next request generation event
  }
}

class LoadBalancerNode extends SimulationNode {
  private targets: string[];
  private currentIndex: number;
  
  processEvent(event: SimulationEvent): SimulationEvent[] {
    // Implement round-robin distribution
    // Forward request to next available service
  }
}

class ServiceNode extends SimulationNode {
  private queue: RequestQueue;
  private processingTime: number;
  private maxQueueSize: number;
  
  processEvent(event: SimulationEvent): SimulationEvent[] {
    // Queue incoming requests
    // Process requests with configured delay
    // Handle queue overflow conditions
  }
}

class DatabaseNode extends SimulationNode {
  private writeLatency: number;
  private state: Map<string, any>;
  
  processEvent(event: SimulationEvent): SimulationEvent[] {
    // Simulate database operations
    // Maintain state consistency
    // Apply write latency delays
  }
}
```

### 4. Canvas Particle Renderer

Handles real-time visualization of network traffic through animated particles.

```typescript
interface ParticleRenderer {
  // Particle management
  createParticle(sourcePos: Position, targetPos: Position, config: ParticleConfig): string;
  updateParticles(deltaTime: number): void;
  removeParticle(particleId: string): void;
  clearAllParticles(): void;
  
  // Rendering
  render(context: CanvasRenderingContext2D): void;
  setTargetFPS(fps: number): void;
}

interface Particle {
  id: string;
  position: Position;
  velocity: Vector2D;
  progress: number; // 0-1 along path
  path: Position[];
  config: ParticleConfig;
}

interface ParticleConfig {
  color: string;
  size: number;
  speed: number;
  lifetime: number;
}
```

**Performance Optimizations**:
- Object pooling for particle instances
- Spatial partitioning for efficient collision detection
- RequestAnimationFrame-based rendering loop
- Automatic particle cleanup to prevent memory leaks

### 5. AI Analyzer (AI_Analyzer)

Integrates with Amazon Bedrock for intelligent analysis of simulation results.

```typescript
interface AIAnalyzer {
  // Analysis functions
  analyzeSimulationResults(metrics: SimulationMetrics): Promise<AnalysisResult>;
  generateScenario(requirements: ScenarioRequirements): Promise<ScenarioConfig>;
  
  // Configuration
  setBedrockEndpoint(endpoint: string): void;
  setModel(model: string): void;
}

interface AnalysisResult {
  rootCauseAnalysis: string;
  recommendations: string[];
  confidence: number;
  bottlenecks: BottleneckInfo[];
}

interface ScenarioConfig {
  nodes: NodeConfiguration[];
  links: LinkConfiguration[];
  trafficPatterns: TrafficPattern[];
  description: string;
}
```

**Bedrock Integration Pattern**:
- AWS Lambda function wraps Bedrock API calls
- Structured JSON payloads for consistent analysis
- Error handling with graceful degradation
- Retry logic for transient failures

### 6. State Management

Centralized state management using Zustand for predictable state updates.

```typescript
interface AppState {
  // Simulation state
  simulation: {
    isRunning: boolean;
    isPaused: boolean;
    currentTime: number;
    timeDilation: number;
    metrics: SimulationMetrics;
  };
  
  // Graph state
  graph: {
    nodes: Map<string, NodeData>;
    links: Map<string, LinkData>;
    isLocked: boolean;
  };
  
  // UI state
  ui: {
    selectedNodes: string[];
    selectedLinks: string[];
    showMetrics: boolean;
    showAIPanel: boolean;
  };
  
  // Configuration
  config: {
    savedConfigurations: SavedConfig[];
    currentConfig?: SavedConfig;
  };
}
```

## Data Models

### Core Simulation Data Structures

```typescript
// Event system
interface SimulationEvent {
  id: string;
  timestamp: number;
  type: 'REQUEST_GENERATED' | 'REQUEST_PROCESSED' | 'REQUEST_FORWARDED' | 'QUEUE_OVERFLOW';
  sourceNodeId: string;
  targetNodeId?: string;
  payload: {
    requestId: string;
    size: number;
    metadata: Record<string, any>;
  };
}

// Metrics collection
interface SimulationMetrics {
  totalEvents: number;
  processedRequests: number;
  droppedRequests: number;
  averageLatency: number;
  latencyPercentiles: {
    p50: number;
    p95: number;
    p99: number;
  };
  nodeMetrics: Map<string, NodeMetrics>;
  linkMetrics: Map<string, LinkMetrics>;
}

interface NodeMetrics {
  nodeId: string;
  queueDepth: number;
  maxQueueDepth: number;
  throughput: number;
  errorRate: number;
  utilizationPercent: number;
}

// Configuration persistence
interface SavedConfig {
  id: string;
  name: string;
  description: string;
  timestamp: number;
  graph: {
    nodes: NodeData[];
    links: LinkData[];
  };
  simulationSettings: {
    duration: number;
    timeDilation: number;
  };
}
```

### Graph Data Structures

```typescript
// Node definitions
interface NodeData {
  id: string;
  type: 'TRAFFIC_SOURCE' | 'LOAD_BALANCER' | 'SERVICE' | 'DATABASE';
  position: { x: number; y: number };
  config: NodeConfig;
  state: NodeState;
}

interface NodeConfig {
  // Traffic Source
  rps?: number;
  pattern?: 'CONSTANT' | 'BURST' | 'SINE_WAVE';
  
  // Service
  processingTime?: number;
  maxQueueSize?: number;
  
  // Database
  writeLatency?: number;
  readLatency?: number;
  
  // Load Balancer
  algorithm?: 'ROUND_ROBIN' | 'LEAST_CONNECTIONS';
}

interface NodeState {
  isActive: boolean;
  queueSize: number;
  isOverloaded: boolean;
  lastProcessedTime: number;
}

// Link definitions
interface LinkData {
  id: string;
  sourceId: string;
  targetId: string;
  config: LinkConfig;
  state: LinkState;
}

interface LinkState {
  currentBandwidthUsage: number;
  packetQueue: QueuedPacket[];
  totalPacketsTransmitted: number;
}
```

## API Design

### Internal Component APIs

The system uses a message-passing architecture between components:

```typescript
// Event bus for component communication
interface EventBus {
  subscribe<T>(event: string, handler: (data: T) => void): () => void;
  publish<T>(event: string, data: T): void;
}

// Simulation events
type SimulationEvents = {
  'simulation:started': { timestamp: number };
  'simulation:paused': { timestamp: number };
  'simulation:stopped': { metrics: SimulationMetrics };
  'node:overloaded': { nodeId: string; queueSize: number };
  'packet:transmitted': { linkId: string; packet: QueuedPacket };
};

// UI events
type UIEvents = {
  'node:selected': { nodeId: string };
  'node:configured': { nodeId: string; config: NodeConfig };
  'graph:validated': { isValid: boolean; errors: string[] };
};
```

### External API Integration

```typescript
// Amazon Bedrock integration
interface BedrockAPI {
  endpoint: string;
  region: string;
  model: string;
}

interface BedrockRequest {
  prompt: string;
  max_tokens: number;
  temperature: number;
  system?: string;
}

interface BedrockResponse {
  completion: string;
  stop_reason: string;
  usage: {
    input_tokens: number;
    output_tokens: number;
  };
}

// Lambda wrapper function
async function invokeBedrockAnalysis(
  metrics: SimulationMetrics
): Promise<AnalysisResult> {
  const payload = {
    action: 'analyze',
    data: {
      metrics,
      timestamp: Date.now()
    }
  };
  
  const response = await fetch('/api/bedrock-analysis', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload)
  });
  
  return response.json();
}
```

Now I need to use the prework tool to analyze the acceptance criteria before writing the correctness properties section.

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the requirements analysis, the following correctness properties ensure the system behaves correctly across all valid inputs and scenarios:

### Property 1: Simulation State Consistency
*For any* simulation state, starting the simulation should lock the graph and initiate event processing, while stopping should unlock the graph and preserve all metrics.
**Validates: Requirements 1.1, 7.4**

### Property 2: Event Queue Ordering
*For any* set of simulation events with different timestamps, the DES_Engine should process them in strict chronological order regardless of insertion order.
**Validates: Requirements 1.2**

### Property 3: Time Dilation Accuracy
*For any* valid TimeDilationFactor, the actual simulation processing speed should match the expected speed within acceptable tolerance.
**Validates: Requirements 1.3**

### Property 4: Metrics Completeness
*For any* completed simulation, the generated SimulationMetrics should contain all required fields including queue depths, error rates, and latency percentiles.
**Validates: Requirements 1.4**

### Property 5: Link Creation and Configuration
*For any* two nodes in the graph, creating a connection should produce a Link entity with configurable latency and bandwidth properties.
**Validates: Requirements 2.2**

### Property 6: Node Visual State Feedback
*For any* Service node, when its internal queue exceeds 80% capacity, the node should visually pulsate and change color to red.
**Validates: Requirements 2.4, 3.3**

### Property 7: Graph Modification Lock
*For any* graph modification attempt while simulation is running, the operation should be prevented and the graph structure should remain unchanged.
**Validates: Requirements 2.5**

### Property 8: Particle Lifecycle Management
*For any* running simulation, particles should be created for packet transmissions and automatically cleared when the simulation stops.
**Validates: Requirements 3.1, 3.2, 3.5**

### Property 9: Traffic Generation Accuracy
*For any* Traffic Source node with configured RPS, the actual request generation rate should match the specified rate within acceptable tolerance.
**Validates: Requirements 4.1**

### Property 10: Load Balancer Round-Robin Distribution
*For any* Load Balancer with multiple target Service nodes, requests should be distributed in strict round-robin order.
**Validates: Requirements 4.2**

### Property 11: Service Node Processing Behavior
*For any* Service node with configured ProcessingTime, requests should be queued and processed with delays matching the configuration.
**Validates: Requirements 4.3**

### Property 12: Database State Consistency
*For any* Database node, processing queries should maintain state consistency while applying the configured WriteLatency.
**Validates: Requirements 4.4**

### Property 13: Queue Capacity Management
*For any* node with insufficient capacity, incoming requests should be queued up to the maximum queue size, with overflow requests handled appropriately.
**Validates: Requirements 4.5**

### Property 14: Link Latency and Bandwidth Enforcement
*For any* Link with configured latency and bandwidth, packet transmission should respect both the latency delay and bandwidth limitations.
**Validates: Requirements 5.2, 5.3, 5.4, 5.5**

### Property 15: Simulation Metrics Serialization
*For any* completed simulation, the SimulationMetrics should be correctly serialized into a valid JSON payload for AI analysis.
**Validates: Requirements 6.1**

### Property 16: AI Analysis Error Handling
*For any* AI API failure scenario, the system should handle the error gracefully and provide meaningful error messages to users.
**Validates: Requirements 6.5**

### Property 17: Simulation Pause and Resume Consistency
*For any* simulation state, pausing and then resuming should preserve the exact simulation state and allow continuation from the same point.
**Validates: Requirements 7.2**

### Property 18: Real-time Metrics Display
*For any* running simulation, the system should display current simulation metrics including time, processed events, and queue states.
**Validates: Requirements 7.3**

### Property 19: Configuration Persistence Round-trip
*For any* valid system configuration, saving to local storage and then loading should restore the complete system state with all properties intact.
**Validates: Requirements 8.1, 8.2, 8.3**

### Property 20: Configuration Validation
*For any* loaded configuration data, the system should validate structural integrity and report specific errors for invalid configurations.
**Validates: Requirements 8.4**

### Property 21: Configuration Export Integrity
*For any* system configuration, exporting as a JSON file should produce a downloadable file containing the complete and correct configuration data.
**Validates: Requirements 8.5**

### Property 22: Comprehensive Error Handling
*For any* invalid configuration or simulation error, the system should provide specific error messages, prevent invalid operations, and offer appropriate recovery options.
**Validates: Requirements 10.1, 10.2, 10.3**

### Property 23: Offline Analysis Capability
*For any* network connectivity failure to Amazon Bedrock, the AI_Analyzer should provide offline analysis capabilities without losing functionality.
**Validates: Requirements 10.4**

### Property 24: Auto-save Data Protection
*For any* work-in-progress configuration changes, the system should automatically save changes to prevent data loss.
**Validates: Requirements 10.5**

## Error Handling

The system implements comprehensive error handling across all components:

### Simulation Engine Errors
- **Event Processing Failures**: Invalid events are logged and skipped, simulation continues
- **Queue Overflow**: Requests exceeding queue capacity are dropped with metrics tracking
- **Node Configuration Errors**: Invalid node configurations prevent simulation start with specific error messages
- **Time Synchronization Issues**: Clock drift detection with automatic correction

### Visual Editor Errors
- **Graph Validation**: Real-time validation of node connections and configurations
- **React Flow Integration**: Error boundaries prevent UI crashes from graph manipulation errors
- **Canvas Rendering**: Graceful degradation when Canvas API is unavailable
- **Performance Monitoring**: Automatic reduction of visual effects under resource constraints

### AI Integration Errors
- **Network Failures**: Retry logic with exponential backoff for transient failures
- **API Rate Limiting**: Request queuing and throttling to respect Bedrock limits
- **Response Validation**: Structured validation of AI responses with fallback to offline analysis
- **Authentication Errors**: Clear error messages for AWS credential issues

### Data Persistence Errors
- **LocalStorage Failures**: Fallback to in-memory storage with user notification
- **Configuration Corruption**: Validation and repair of corrupted saved configurations
- **Export Failures**: Error handling for file download and browser compatibility issues
- **Import Validation**: Comprehensive validation of imported configuration files

### Error Recovery Strategies
- **Graceful Degradation**: Core simulation functionality maintained even when auxiliary features fail
- **User Notification**: Clear, actionable error messages with suggested solutions
- **State Recovery**: Automatic state restoration after recoverable errors
- **Logging**: Comprehensive error logging for debugging and monitoring

## Testing Strategy

The testing approach combines unit testing for specific scenarios with property-based testing for comprehensive coverage:

### Unit Testing Approach
Unit tests focus on specific examples, edge cases, and integration points:

- **Component Integration**: Testing React Flow integration and Canvas rendering
- **Edge Cases**: Empty graphs, single-node systems, maximum capacity scenarios
- **Error Conditions**: Invalid configurations, network failures, resource constraints
- **UI Interactions**: User workflows and state transitions
- **Mock External Services**: Stubbed Bedrock API responses for consistent testing

### Property-Based Testing Configuration
Property-based tests verify universal properties across all inputs using **fast-check** library:

- **Minimum 100 iterations** per property test to ensure comprehensive input coverage
- **Custom generators** for simulation events, node configurations, and graph structures
- **Shrinking strategies** to find minimal failing examples when properties fail
- **Deterministic seeding** for reproducible test runs

Each property test references its corresponding design property:
- Tag format: **Feature: sys-sim, Property {number}: {property_text}**
- Example: **Feature: sys-sim, Property 2: Event Queue Ordering**

### Test Categories

**Simulation Engine Tests**:
- Event processing order and timing
- Node behavior under various load conditions
- Queue management and overflow handling
- Metrics collection accuracy

**Visual Interface Tests**:
- Graph manipulation and validation
- Real-time visual feedback
- Performance under high particle counts
- Responsive design across screen sizes

**AI Integration Tests**:
- Metrics serialization and API communication
- Error handling and retry logic
- Offline analysis capabilities
- Response parsing and validation

**Data Persistence Tests**:
- Configuration save/load round-trips
- LocalStorage quota handling
- Import/export file integrity
- Validation of corrupted data

### Performance Testing
While not part of unit testing, performance characteristics are validated through:
- **Benchmark tests** for event processing throughput
- **Memory usage monitoring** during long-running simulations
- **Frame rate measurement** for Canvas rendering performance
- **Load testing** with maximum supported graph sizes

### Continuous Integration
All tests run automatically on code changes with:
- **Fast feedback** for unit tests (< 30 seconds)
- **Extended property testing** in nightly builds (1000+ iterations)
- **Cross-browser compatibility** testing for Canvas and LocalStorage features
- **Performance regression detection** through benchmark comparisons

The dual testing approach ensures both correctness (property tests) and practical usability (unit tests), providing confidence in the system's reliability across all usage scenarios.