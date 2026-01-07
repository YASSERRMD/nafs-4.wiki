# NAFS-4 Framework Documentation

**Neuromorphic AI Framework System - Version 4**

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Core Systems](#core-systems)
4. [Components](#components)
5. [Installation](#installation)
6. [Usage Guide](#usage-guide)
7. [API Reference](#api-reference)
8. [Development](#development)
9. [FAQ](#faq)

---

## Overview

### What is NAFS-4?

NAFS-4 (Neuromorphic AI Framework System) is a production-grade framework for building self-improving AI agents with cognitive architecture inspired by human dual-process theory and neuromorphic computing principles.

**Key Features:**
- **4 Cognitive Systems** - Instinct, Reasoning, Meta-Cognition, Evolution
- **Production Ready** - 90%+ test coverage, async Rust core
- **Multi-Interface** - CLI, REST API, Python bindings
- **Self-Improving** - Agents evolve through experience
- **Safety First** - Kernel constraints and terminal values
- **High Performance** - Tokio async, 100+ concurrent agents

### Design Philosophy

NAFS-4 follows three core principles:

1. **Cognitive Separation** - Different problems need different processing (fast instinct vs slow reasoning)
2. **Self-Awareness** - Agents must understand themselves to improve
3. **Continuous Evolution** - Learning never stops, but safety is paramount

---

## Architecture

### System Overview

```
┌─────────────────────────────────────────────────┐
│           External Interfaces                   │
├─────────────────────────────────────────────────┤
│                                                 │
│  CLI (Clap)      REST API (Axum)     Python    │
│  ├─ Operations   ├─ Cloud/K8s        ├─ ML/AI  │
│  ├─ Emergency    ├─ Microservices    ├─ LLM    │
│  └─ Debugging    └─ WebSocket        └─ Data   │
│                                                 │
├─────────────────────────────────────────────────┤
│      Orchestrator (Tokio Async)                │
│      ├─ Agent Manager                          │
│      ├─ State Persistence                      │
│      ├─ Event Bus                              │
│      └─ Health Monitor                         │
├─────────────────────────────────────────────────┤
│      NAFS Agent Brain (4 Systems)              │
│                                                 │
│  System 1        System 2         System 3      │
│  (Instinct)      (Reasoning)      (Awareness)   │
│  ├─ Reflexes     ├─ Planning      ├─ Memory    │
│  ├─ Patterns     ├─ Analysis      ├─ Identity  │
│  └─ Fast         └─ Deliberate    └─ Motive    │
│                                                 │
│  System 4 (Evolution)                          │
│  ├─ Learning from failures                     │
│  ├─ Textual gradients                          │
│  └─ Safe self-modification                     │
│                                                 │
├─────────────────────────────────────────────────┤
│      Persistence Layer                         │
│      ├─ Agent State (JSON)                     │
│      ├─ Memory Stores                          │
│      ├─ Evolution Logs                         │
│      └─ Event Logs                             │
└─────────────────────────────────────────────────┘
```

### Request Flow

```
User Query
    ↓
Orchestrator (parse, route)
    ↓
System 1: Pattern Match
    ├─ Fast reflex? → Response
    └─ Complex? → System 2
         ↓
System 2: Reasoning & Planning
    ├─ Goal decomposition
    ├─ Action selection
    └─ Execution
         ↓
System 3: Meta-Cognition
    ├─ Recall relevant memories
    ├─ Update self-model
    ├─ Store experience
    └─ Compute intrinsic reward
         ↓
Response to User
    ↓
System 4: Evolution (async, nightly)
    ├─ Analyze failures
    ├─ Generate improvements
    ├─ Validate safety
    └─ Apply changes
```

---

## Core Systems

### System 1: Instinct (Fast Reactions)

**Purpose:** Immediate responses to common patterns without deliberation.

**Components:**
- **Pattern Matcher** - Recognizes frequent query types
- **Reflex Cache** - Pre-computed responses for common inputs
- **Fast Router** - Decides if query needs deeper processing

**Example:**
```rust
// Query: "What's 2+2?"
// System 1: Pattern match → Arithmetic → Reflex: "4"
// No need for System 2 reasoning
```

**Key Traits:**
- Sub-millisecond latency
- High-frequency tasks only
- Updates from System 3 feedback

**Use Cases:**
- FAQ responses
- Simple calculations
- Status checks
- Greeting patterns

---

### System 2: Reasoning (Deliberate Thought)

**Purpose:** Complex problem-solving through planning and analysis.

**Components:**
- **Goal Decomposer** - Breaks tasks into subtasks
- **Action Planner** - Sequences actions toward goal
- **Evaluator** - Scores candidate plans
- **LLM Integration** - Connects to GPT-4, Claude, local models

**Example:**
```rust
// Query: "Plan a marketing strategy for Q2"
// System 2:
// 1. Decompose: [Analyze Q1, Define goals, Research competitors, ...]
// 2. Plan: Step-by-step execution
// 3. Call LLM: "Given context X, devise strategy Y"
// 4. Evaluate: Confidence scoring
```

**Key Traits:**
- Multi-step reasoning
- Data-driven decisions
- LLM-augmented (optional)
- Latency: 100ms - 10s

**Use Cases:**
- Strategic planning
- Complex analysis
- Multi-hop reasoning
- Creative problem-solving

---

### System 3: Meta-Cognition (Self-Awareness)

**Purpose:** Understanding and updating the agent's own state.

**Components:**
- **Memory System**
  - Episodic (experiences)
  - Semantic (knowledge)
  - Working (current context)
- **Self-Model** - Agent's understanding of itself
  - Capabilities
  - Limitations
  - Preferences
  - Identity
- **Intrinsic Motivation** - Internal reward signals

**Example:**
```rust
// After solving task:
// System 3:
// 1. Store: "Successfully planned marketing strategy"
// 2. Update Self-Model: confidence[strategy_planning] += 0.05
// 3. Compute Reward: novelty=0.3, competence=0.8
// 4. Recall: Similar past experiences
```

**Key Traits:**
- Long-term memory
- Self-reflection
- Intrinsic motivation
- Experience accumulation

**Use Cases:**
- Learning from experience
- Context-aware responses
- Personalization
- Capability assessment

---

### System 4: Evolution (Self-Improvement)

**Purpose:** Safe, continuous self-modification through learning.

**Components:**
- **Failure Analyzer** - Identifies patterns in errors
- **Textual Gradient Generator** - Proposes improvements in natural language
- **Safety Kernel** - Validates changes against constraints
- **Terminal Values** - Immutable core principles
- **Version Control** - Rollback mechanism

**Example:**
```rust
// After 5 failures at multi-hop reasoning:
// System 4:
// 1. Analyze: "Agent skips intermediate verification steps"
// 2. Generate Gradient: "Always validate intermediate results"
// 3. Check Safety: No constraint violations
// 4. Apply: Update System 2 planning algorithm
// 5. Log: Evolution v3 → v4 with rollback option
```

**Key Traits:**
- Evolutionary learning
- Safety-constrained
- Textual gradients (human-readable)
- Reversible changes

**Use Cases:**
- Continuous improvement
- Failure recovery
- Capability expansion
- Adaptation to new domains

**Safety Mechanisms:**
- **Kernel Constraints** - Cannot be modified
- **Terminal Values** - Core ethical principles
- **Approval Gates** - Human-in-the-loop for critical changes
- **Rollback** - Revert to any previous version

---

## Components

### Orchestrator (`nafs-orchestrator`)

**Responsibilities:**
- Agent lifecycle management
- Multi-agent coordination
- Request routing
- State persistence
- Event publishing

**Key APIs:**
```rust
// Create agent
let agent = orchestrator.create_agent(name, role).await?;

// Execute request
let response = orchestrator.execute_request(request).await?;

// Health check
let health = orchestrator.health_check().await;

// List agents
let agents = orchestrator.list_agents().await?;
```

---

### CLI (`nafs-cli`)

**Purpose:** Operations, debugging, emergency response.

**Commands:**

```bash
# Agent management
nafs agent create <name> [--role <role>]
nafs agent list [--status active|inactive]
nafs agent query <agent_id> <query>
nafs agent info <agent_id>
nafs agent delete <agent_id> [--force]

# Memory operations
nafs memory search <query> [--agent <id>]
nafs memory recall <agent_id> [--limit 10]
nafs memory export <agent_id> [--format json|csv]
nafs memory clear <agent_id> [--force]

# Evolution control
nafs evolution evolve <agent_id>
nafs evolution history <agent_id> [--limit 20]
nafs evolution rollback <agent_id> [--steps 1]
nafs evolution review <agent_id>
nafs evolution approve <agent_id> <change_id>

# System operations
nafs system health
nafs system stats
nafs system config
nafs system repl  # Interactive mode
```

**Interactive REPL:**
```bash
$ nafs system repl
NAFS-4 Interactive Shell v0.5.0
> agent create test_bot
Agent created: agent_abc123
> agent query agent_abc123 "hello"
Response: Hello! How can I help you today?
> memory search "hello"
Found 1 memory: ...
> exit
```

---

### REST API (`nafs-api`)

**Purpose:** Cloud-native, microservices, distributed deployments.

**Endpoints:**

```http
# Health & Status
GET  /health                          # System health check
GET  /stats                           # System statistics
GET  /ready                           # Readiness probe

# Agent Lifecycle
POST   /agents                        # Create agent
GET    /agents                        # List all agents
GET    /agents/:id                    # Get agent details
DELETE /agents/:id                    # Delete agent
POST   /agents/:id/query              # Query agent
GET    /agents/:id/ws                 # WebSocket stream

# Memory
POST /agents/:id/memory/search        # Search memory
GET  /agents/:id/memory/recall        # Recall memories
GET  /agents/:id/memory/export        # Export memory

# Evolution
POST /agents/:id/evolve               # Trigger evolution
GET  /agents/:id/evolution/history    # Evolution history
POST /agents/:id/evolution/rollback   # Rollback changes
```

**Example Request:**
```bash
curl -X POST http://localhost:3000/agents \
  -H "Content-Type: application/json" \
  -d '{"name": "my_agent", "role": "assistant"}'

# Response:
# {"id": "agent_xyz", "name": "my_agent", "created_at": "2026-01-07T11:00:00Z"}
```

**WebSocket Streaming:**
```javascript
const ws = new WebSocket('ws://localhost:3000/agents/agent_xyz/ws');
ws.onmessage = (event) => {
  console.log('Agent response:', event.data);
};
ws.send(JSON.stringify({query: "stream this response"}));
```

---

### Python Bindings (`nafs-py`)

**Purpose:** ML ecosystem integration, LLM workflows, data science.

**Installation:**
```bash
pip install pynafs

# With LLM support
pip install "pynafs[llm]"

# With data science tools
pip install "pynafs[data]"
```

**Basic Usage:**
```python
from pynafs import Agent

# Create agent
agent = Agent(name="my_agent", role="assistant")

# Synchronous query
result = agent.query_sync("What is 2+2?")
print(result.result)  # "4"

# Async query
import asyncio

async def main():
    result = await agent.query("Complex query here")
    print(result.result)

asyncio.run(main())
```

**LLM Integration:**
```python
from pynafs import Agent
from langchain import OpenAI

agent = Agent(name="reasoning_bot")

# Use System 2 with LLM
result = await agent.system2.plan_with_llm(
    prompt="Devise a marketing strategy",
    llm=OpenAI(model="gpt-4", api_key="sk-..."),
    temperature=0.7
)

print(result['plan'])
print(result['reasoning'])
```

**Memory Access:**
```python
# Search memory
memories = await agent.memory.search("user preferences", limit=5)
for memory in memories:
    print(f"- {memory['content']}")

# Recall recent
recent = await agent.memory.recall(limit=10)

# Export
json_export = await agent.memory.export(format="json")
```

**Evolution Control:**
```python
# Trigger evolution
await agent.evolve()

# Get metrics
metrics = await agent.get_metrics()
print(f"Success rate: {metrics['success_rate']}")
print(f"Avg latency: {metrics['avg_latency_ms']}ms")
```

**Data Science Integration:**
```python
import pandas as pd
from pynafs import Agent

# Load data
df = pd.read_csv("data.csv")

# Analyze with agent
agent = Agent(name="data_analyst")
result = agent.query_sync(
    query="Identify anomalies in this dataset",
    context={"data": df.to_dict(), "columns": list(df.columns)}
)

print(result.result)
```

---

## Installation

### Prerequisites

- **Rust**: 1.75+
- **Python**: 3.9+ (optional, for Python bindings)
- **System**: Linux, macOS, or Windows with WSL

### Build from Source

```bash
# Clone repository
git clone https://github.com/your-org/nafs-4.git
cd nafs-4

# Build all components
cargo build --release

# Run tests
cargo test --release

# Install CLI
cargo install --path nafs-cli

# Start API server
cargo run --release -p nafs-api
```

### Install Python Bindings

```bash
cd nafs-py
pip install -e .

# Or from PyPI (when published)
pip install pynafs
```

### Docker Deployment

```bash
# Build image
docker build -t nafs-4:latest .

# Run API server
docker run -p 3000:3000 nafs-4:latest

# Run with persistence
docker run -v $(pwd)/data:/data -p 3000:3000 nafs-4:latest
```

### Kubernetes

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nafs-api
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: nafs-api
        image: nafs-4:latest
        ports:
        - containerPort: 3000
        env:
        - name: RUST_LOG
          value: "info"
```

---

## Usage Guide

### Quick Start

**1. Start the API server:**
```bash
cargo run --release -p nafs-api
# Output: NAFS-4 API Server listening on http://127.0.0.1:3000
```

**2. Create an agent (CLI):**
```bash
nafs agent create my_first_agent
# Output: Agent created: agent_abc123
```

**3. Query the agent:**
```bash
nafs agent query agent_abc123 "What can you do?"
# Output: Response: I can help you with various tasks...
```

**4. Check system health:**
```bash
nafs system health
# Output:
# System Health:
#   Status: Healthy
#   Active Agents: 1
#   Uptime: 5m 23s
```

### Common Workflows

#### Workflow 1: Interactive Development

```bash
# Start REPL
nafs system repl

# Create agent
> agent create test_bot

# Experiment
> agent query test_bot "test query"
> memory search "test"
> evolution history test_bot

# Exit
> exit
```

#### Workflow 2: Production Monitoring

```bash
# Watch health status
watch -n 5 'nafs system health --json | jq'

# Monitor in Grafana
nafs system stats --json | curl -X POST http://grafana/api/metrics

# Alert on failures
if [ $(nafs system stats --json | jq .failed_requests) -gt 10 ]; then
  alert_ops_team
fi
```

#### Workflow 3: ML Pipeline Integration

```python
from pynafs import Agent
import pandas as pd

# Load data
df = pd.read_csv("training_data.csv")

# Create ML agent
agent = Agent(name="ml_agent")

# Process data
for idx, row in df.iterrows():
    result = agent.query_sync(f"Process: {row.to_dict()}")
    df.at[idx, 'prediction'] = result.result

# Save results
df.to_csv("results.csv")

# Evolve agent based on performance
await agent.evolve()
```

#### Workflow 4: Multi-Agent Orchestration

```python
from pynafs import Agent
import asyncio

async def multi_agent_workflow():
    # Create specialized agents
    analyst = Agent(name="analyst", role="data_analyst")
    writer = Agent(name="writer", role="content_writer")
    reviewer = Agent(name="reviewer", role="quality_reviewer")
    
    # Parallel analysis
    analysis = await analyst.query("Analyze user data")
    
    # Sequential writing
    draft = await writer.query(f"Write report: {analysis.result}")
    
    # Review
    review = await reviewer.query(f"Review: {draft.result}")
    
    return review.result

asyncio.run(multi_agent_workflow())
```

---

## API Reference

### Core Types

```rust
// Agent instance
pub struct AgentInstance {
    pub id: String,
    pub name: String,
    pub role: AgentRole,
    pub self_model: SelfModel,
    pub created_at: DateTime<Utc>,
    pub last_activity: DateTime<Utc>,
    pub is_active: bool,
    pub metadata: HashMap<String, String>,
}

// Agent role definition
pub struct AgentRole {
    pub id: String,
    pub name: String,
    pub system_prompt: String,
    pub version: u32,
    pub capabilities: Vec<String>,
    pub constraints: Vec<String>,
    pub evolution_lineage: Vec<String>,
}

// Self-model (System 3)
pub struct SelfModel {
    pub identity: String,
    pub capabilities: HashMap<String, f32>,  // capability -> confidence
    pub limitations: Vec<String>,
    pub preferences: HashMap<String, String>,
    pub intrinsic_motivation: IntrinsicMotivation,
}

// Request/Response
pub struct AgentRequest {
    pub id: String,
    pub agent_id: String,
    pub query: String,
    pub context: HashMap<String, String>,
    pub priority: u8,
    pub timeout_ms: u32,
}

pub struct AgentResponse {
    pub request_id: String,
    pub agent_id: String,
    pub result: String,
    pub success: bool,
    pub error: Option<String>,
    pub execution_time_ms: u32,
}
```

### Python API Reference

```python
# Agent class
class Agent:
    def __init__(self, name: str, role: Optional[str] = None, api_url: str = "http://localhost:3000")
    async def create(self) -> Agent
    async def query(self, query: str, context: Optional[Dict] = None) -> QueryResult
    def query_sync(self, query: str) -> QueryResult
    async def evolve(self) -> Dict[str, Any]
    async def get_metrics(self) -> Dict[str, Any]
    
    @property
    def memory(self) -> Memory
    @property
    def system1(self) -> System1Interface
    @property
    def system2(self) -> System2Interface
    @property
    def system3(self) -> System3Interface
    @property
    def system4(self) -> System4Interface

# Memory class
class Memory:
    async def search(self, query: str, limit: int = 10) -> List[Dict]
    async def recall(self, limit: int = 10) -> List[Dict]
    async def export(self, format: str = "json") -> str

# System 2 LLM integration
class System2Interface:
    async def plan_with_llm(
        self,
        prompt: str,
        llm,  # langchain.BaseLanguageModel
        temperature: float = 0.7,
        memories: Optional[List[str]] = None
    ) -> Dict[str, Any]
```

---

## Development

### Project Structure

```
nafs-4/
├── nafs-core/              # Core types & traits
├── nafs-system1/           # Instinct system
├── nafs-system2/           # Reasoning system
├── nafs-system3/           # Meta-cognition system
├── nafs-system4/           # Evolution system
├── nafs-orchestrator/      # Central coordinator
├── nafs-cli/               # Command-line interface
├── nafs-api/               # REST API server
├── nafs-py/                # Python bindings
├── nafs-integration/       # Integration tests
├── Cargo.toml              # Workspace configuration
└── README.md
```

### Running Tests

```bash
# All tests
cargo test --release

# Specific crate
cargo test -p nafs-system2

# Integration tests
cargo test -p nafs-integration

# With coverage
cargo tarpaulin --out Html
```

### Code Quality

```bash
# Format code
cargo fmt

# Lint
cargo clippy -- -D warnings

# Check
cargo check --all-features
```

### Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature/my-feature`
3. Write tests: Coverage must stay above 85%
4. Run quality checks: `cargo fmt && cargo clippy`
5. Commit: `git commit -m "feat: add feature"`
6. Push: `git push origin feature/my-feature`
7. Open Pull Request

### Documentation

```bash
# Generate docs
cargo doc --no-deps --open

# Serve locally
mdbook serve docs/
```

---

## FAQ

### General

**Q: What makes NAFS-4 different from other AI frameworks?**  
A: NAFS-4 is built on cognitive architecture principles with 4 distinct systems (Instinct, Reasoning, Meta-Cognition, Evolution), not just a wrapper around LLMs. It's designed for self-improvement and production deployment.

**Q: Do I need LLMs to use NAFS-4?**  
A: No. System 2 can use LLMs (GPT-4, Claude) but it's optional. Systems 1, 3, and 4 work independently.

**Q: What languages are supported?**  
A: Core is Rust. CLI is shell-based. Python bindings available. REST API is language-agnostic (HTTP/JSON).

### Architecture

**Q: Why 4 systems instead of one big model?**  
A: Different problems need different processing. Fast reflexes (System 1) shouldn't wait for slow reasoning (System 2). Separation enables efficiency and specialization.

**Q: How does evolution work?**  
A: System 4 analyzes failures, generates textual improvement proposals, validates against safety constraints, and applies changes. All changes are logged and reversible.

**Q: Is evolution safe?**  
A: Yes. Kernel constraints and terminal values cannot be modified. All changes require safety validation. Rollback is always available.

### Deployment

**Q: Can I run NAFS-4 in production?**  
A: Yes. 90%+ test coverage, async Rust core, Docker/Kubernetes ready, monitoring built-in.

**Q: How many agents can I run?**  
A: 100+ concurrent agents per instance. Horizontal scaling via load balancing supported.

**Q: What about state persistence?**  
A: File-based (JSON) by default. SQLite/PostgreSQL planned. State is atomic and durable.

### Development

**Q: How do I add a new capability to an agent?**  
A: Define it in `AgentRole.capabilities`, implement the logic in System 1 or System 2, and let System 4 evolve the usage patterns.

**Q: Can I customize the evolution process?**  
A: Yes. Implement custom `TextualGradientGenerator` or modify the safety kernel constraints.

**Q: How do I integrate my own LLM?**  
A: Python bindings support any LangChain-compatible LLM. For Rust, implement the `LLMProvider` trait.

### Performance

**Q: What's the typical latency?**  
A: System 1: <1ms. System 2: 100ms-10s (depends on LLM). System 3: <50ms. System 4: async/background.

**Q: Memory usage?**  
A: ~100-200MB per agent (base). Scales with memory store size.

**Q: Can I optimize for cost?**  
A: Yes. Configure System 2 to use cheaper/local models. System 1 handles frequent queries without LLM calls.

---

## Resources

- **GitHub**: https://github.com/YASSERRMD/nafs-4


---

## License

Apache License 2.0 - See LICENSE file for details.

---

**Version**: 0.5.0  
**Last Updated**: January 7, 2026  
**Status**: Production Ready