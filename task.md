# LaravelSwarm v1.0 — Build Task Tracker

## 🔒 Locked Decisions
- **Name**: `laravelswarm/laravelswarm` · Namespace `LaravelSwarm\` · Facade `Swarm::`
- **Scope**: Full build — all 4 phases
- **Vector DB**: Pluggable drivers (pgvector default)
- **LLM**: Own HTTP driver system + optional Prism adapter
- **Ollama**: ✅ v1.0
- **Broadcasting**: ✅ v1.0 (opt-in)

---

## Phase 1 — Core Foundation
> Agent · Task · Crew · Sequential Process · LLM Layer · Basic Tools · Events · Artisan

### 📁 Package Scaffold
- [ ] `composer.json` — package identity, PSR-4, scripts, Laravel auto-discovery
- [ ] `LaravelSwarmServiceProvider.php` — extends `spatie/laravel-package-tools`
- [ ] `config/swarm.php` — full config (llm, memory, vector, tools, queue, broadcasting)
- [ ] `Support/Facades/Swarm.php` — Facade class
- [ ] `tests/TestCase.php` — Orchestra Testbench base
- [ ] `tests/Pest.php` — Pest bootstrap
- [ ] `phpunit.xml` — test configuration
- [ ] `phpstan.neon` — Larastan level 6
- [ ] `pint.json` — Laravel Pint code style
- [ ] `.github/workflows/run-tests.yml` — PHP 8.2/8.3 × Laravel 11/12 matrix

### 🤖 LLM Layer
- [ ] `LLM/Contracts/LLMProviderInterface.php`
- [ ] `LLM/Contracts/EmbedderInterface.php`
- [ ] `LLM/DTOs/Message.php` — readonly (role, content, toolCalls)
- [ ] `LLM/DTOs/LLMRequest.php` — readonly request DTO
- [ ] `LLM/DTOs/LLMResponse.php` — readonly response DTO
- [ ] `LLM/DTOs/TokenUsage.php` — readonly stats DTO
- [ ] `LLM/DTOs/ToolCall.php` — readonly tool call DTO
- [ ] `LLM/LLMManager.php` — extends Laravel Manager
- [ ] `LLM/Providers/OpenAIProvider.php`
- [ ] `LLM/Providers/AnthropicProvider.php`
- [ ] `LLM/Providers/GeminiProvider.php`
- [ ] `LLM/Providers/OllamaProvider.php` — extends OpenAIProvider
- [ ] `LLM/Providers/GroqProvider.php` — extends OpenAIProvider
- [ ] `LLM/Providers/AzureOpenAIProvider.php` — extends OpenAIProvider
- [ ] `LLM/Providers/PrismAdapter.php` — optional prism-php/prism adapter
- [ ] `LLM/Traits/HasLLM.php`

### 📋 Enums
- [ ] `Enums/Process.php` — SEQUENTIAL, HIERARCHICAL, PARALLEL
- [ ] `Enums/ExecutionStatus.php` — PENDING, RUNNING, COMPLETED, FAILED, PAUSED
- [ ] `Enums/MessageRole.php` — SYSTEM, USER, ASSISTANT, TOOL
- [ ] `Enums/MemoryType.php` — SHORT_TERM, LONG_TERM, ENTITY, USER
- [ ] `Enums/ToolResultStatus.php` — SUCCESS, FAILURE

### 🦾 Agents
- [ ] `Agents/Contracts/AgentInterface.php`
- [ ] `Agents/Agent.php` — abstract base class
- [ ] `Agents/AgentBuilder.php` — fluent builder
- [ ] `Agents/AgentStep.php` — readonly step DTO (thought, action, observation)

### 📌 Tasks
- [ ] `Tasks/Contracts/TaskInterface.php`
- [ ] `Tasks/Task.php` — abstract base class
- [ ] `Tasks/TaskBuilder.php` — fluent builder

### 🚢 Outputs
- [ ] `Outputs/TaskOutput.php` — readonly result DTO
- [ ] `Outputs/CrewOutput.php` — readonly result DTO
- [ ] `Outputs/Structured/StructuredOutput.php` — base typed output class
- [ ] `Outputs/Structured/JsonSchemaBuilder.php` — reflection-based schema generator

### ⚙️ Processes
- [ ] `Processes/Contracts/ProcessInterface.php`
- [ ] `Processes/SequentialProcess.php`

### 🚀 Crews
- [ ] `Crews/Contracts/CrewInterface.php`
- [ ] `Crews/Crew.php` — abstract base class
- [ ] `Crews/CrewBuilder.php` — fluent builder
- [ ] `Crews/CrewRunner.php` — core execution engine (ReAct loop)

### 🔧 Tools
- [ ] `Tools/Contracts/ToolInterface.php`
- [ ] `Tools/BaseTool.php` — abstract tool base
- [ ] `Tools/ToolRegistry.php` — discovery + resolution
- [ ] `Tools/ToolResult.php` — readonly result DTO
- [ ] `Tools/Attributes/Tool.php` — `#[Tool]` PHP 8.2 attribute
- [ ] `Tools/BuiltIn/WebSearchTool.php` — Serper/Tavily/DuckDuckGo
- [ ] `Tools/BuiltIn/FileReadTool.php`
- [ ] `Tools/BuiltIn/FileWriteTool.php`

### 📣 Events (Phase 1 set)
- [ ] `Events/CrewStarted.php`
- [ ] `Events/CrewCompleted.php`
- [ ] `Events/CrewFailed.php`
- [ ] `Events/TaskStarted.php`
- [ ] `Events/TaskCompleted.php`
- [ ] `Events/TaskFailed.php`
- [ ] `Events/AgentThinking.php`
- [ ] `Events/AgentActionStarted.php`
- [ ] `Events/AgentActionCompleted.php`
- [ ] `Events/AgentToolUseStarted.php`
- [ ] `Events/AgentToolUseCompleted.php`
- [ ] `Events/HumanInputRequested.php`

### 🗄️ Database (Phase 1 migrations)
- [ ] `database/migrations/create_swarm_executions_table.php`
- [ ] `database/migrations/create_swarm_task_outputs_table.php`
- [ ] `Models/SwarmExecution.php` — Eloquent model
- [ ] `Models/SwarmTaskOutput.php` — Eloquent model

### 🖥️ Artisan Commands (Phase 1)
- [ ] `Console/Commands/InstallCommand.php` — `swarm:install`
- [ ] `Console/Commands/MakeAgentCommand.php` — `swarm:make-agent`
- [ ] `Console/Commands/MakeTaskCommand.php` — `swarm:make-task`
- [ ] `Console/Commands/MakeCrewCommand.php` — `swarm:make-crew`
- [ ] `Console/Commands/RunCrewCommand.php` — `swarm:run`

### 📄 Stubs (Phase 1)
- [ ] `stubs/agent.stub`
- [ ] `stubs/task.stub`
- [ ] `stubs/crew.stub`

### ✅ Tests (Phase 1)
- [ ] `tests/Unit/LLM/LLMManagerTest.php`
- [ ] `tests/Unit/LLM/OpenAIProviderTest.php`
- [ ] `tests/Unit/Agents/AgentTest.php`
- [ ] `tests/Unit/Tasks/TaskTest.php`
- [ ] `tests/Unit/Tools/BaseToolTest.php`
- [ ] `tests/Feature/SequentialCrewTest.php`

---

## Phase 2 — Advanced Processes & Memory
> Hierarchical · Parallel · Queue Jobs · All Memory Types · Embedders

### ⚙️ Processes
- [ ] `Processes/HierarchicalProcess.php`
- [ ] `Processes/ParallelProcess.php` — via `Bus::batch()`

### 📬 Queue Jobs
- [ ] `Jobs/RunCrewJob.php`
- [ ] `Jobs/RunTaskJob.php`
- [ ] `Jobs/RunParallelTasksJob.php`

### 🧠 Memory System
- [ ] `Memory/Contracts/MemoryInterface.php`
- [ ] `Memory/Storage/Contracts/StorageInterface.php`
- [ ] `Memory/ShortTermMemory.php` — Laravel Cache backed
- [ ] `Memory/LongTermMemory.php` — DB + vector backed
- [ ] `Memory/EntityMemory.php` — LLM-powered entity extraction
- [ ] `Memory/UserMemory.php` — per-user scoped
- [ ] `Memory/Storage/DatabaseStorage.php` — Eloquent backed
- [ ] `Memory/Storage/CacheStorage.php` — Laravel Cache
- [ ] `Memory/Storage/VectorStorage.php` — driver-based

### 🧮 Vector Drivers
- [ ] `Memory/Vector/Contracts/VectorDriverInterface.php`
- [ ] `Memory/Vector/VectorManager.php` — extends Laravel Manager
- [ ] `Memory/Vector/Drivers/PgVectorDriver.php`
- [ ] `Memory/Vector/Drivers/DatabaseDriver.php` — plain SQL fallback
- [ ] `Memory/Vector/Drivers/PineconeDriver.php`
- [ ] `Memory/Vector/Drivers/ChromaDriver.php`
- [ ] `Memory/Vector/Drivers/WeaviateDriver.php`

### 🔢 Embedders
- [ ] `Memory/Embedders/OpenAIEmbedder.php`
- [ ] `Memory/Embedders/GeminiEmbedder.php`
- [ ] `Memory/Embedders/OllamaEmbedder.php`

### 🗄️ Database (Phase 2 migrations)
- [ ] `database/migrations/create_swarm_memories_table.php`
- [ ] `database/migrations/create_swarm_entity_memories_table.php`
- [ ] `Models/SwarmMemory.php`
- [ ] `Models/SwarmEntityMemory.php`

### 🔧 Tools (Phase 2)
- [ ] `Tools/BuiltIn/DatabaseQueryTool.php`
- [ ] `Tools/BuiltIn/HttpRequestTool.php`
- [ ] `Tools/BuiltIn/PDFReadTool.php`
- [ ] `Tools/BuiltIn/DirectoryReadTool.php`

### 🖥️ Artisan Commands (Phase 2)
- [ ] `Console/Commands/ListExecutionsCommand.php` — `swarm:executions`
- [ ] `Console/Commands/ListToolsCommand.php` — `swarm:tools`

### ✅ Tests (Phase 2)
- [ ] `tests/Unit/Memory/ShortTermMemoryTest.php`
- [ ] `tests/Unit/Memory/LongTermMemoryTest.php`
- [ ] `tests/Unit/Memory/EntityMemoryTest.php`
- [ ] `tests/Unit/Vector/PgVectorDriverTest.php`
- [ ] `tests/Unit/Vector/DatabaseDriverTest.php`
- [ ] `tests/Feature/HierarchicalCrewTest.php`
- [ ] `tests/Feature/ParallelCrewTest.php`
- [ ] `tests/Feature/AsyncCrewTest.php`

---

## Phase 3 — Knowledge, Flows & Structured Output
> RAG · Flow pipelines · Typed outputs · Human-in-the-loop · Broadcasting

### 📚 Knowledge / RAG
- [ ] `Knowledge/Contracts/KnowledgeSourceInterface.php`
- [ ] `Knowledge/KnowledgeBase.php`
- [ ] `Knowledge/Chunker.php` — text chunking strategies
- [ ] `Knowledge/Sources/TextKnowledge.php`
- [ ] `Knowledge/Sources/FileKnowledge.php`
- [ ] `Knowledge/Sources/PDFKnowledge.php`
- [ ] `Knowledge/Sources/WebsiteKnowledge.php`
- [ ] `Knowledge/Sources/DatabaseKnowledge.php`
- [ ] `Knowledge/Retrievers/SimilarityRetriever.php`
- [ ] `Tools/BuiltIn/RagSearchTool.php`

### 🌊 Flow System
- [ ] `Flows/Contracts/FlowInterface.php`
- [ ] `Flows/Attributes/Start.php` — `#[Start]` attribute
- [ ] `Flows/Attributes/Listen.php` — `#[Listen('method')]` attribute
- [ ] `Flows/Attributes/Router.php` — `#[Router('method')]` attribute
- [ ] `Flows/FlowState.php` — shared mutable state DTO
- [ ] `Flows/FlowRunner.php` — reflection-based executor
- [ ] `Flows/Flow.php` — abstract base class

### 📊 Structured Output
- [ ] Enhance `Outputs/Structured/StructuredOutput.php`
- [ ] Complete `Outputs/Structured/JsonSchemaBuilder.php`

### 👤 Human-in-the-Loop
- [ ] `Crews/CrewRunner.php` — pause/resume logic
- [ ] `Listeners/NotifyHumanInput.php`
- [ ] `Http/Controllers/CrewWebhookController.php`
- [ ] `routes/swarm.php`

### 📡 Broadcasting (Phase 3)
- [ ] Add `ShouldBroadcast` to all events when `swarm.broadcasting.enabled`
- [ ] `Listeners/BroadcastSwarmEvents.php`

### 🔧 Tools (Phase 3)
- [ ] `Tools/BuiltIn/ScrapeWebsiteTool.php`
- [ ] `Tools/BuiltIn/GithubSearchTool.php`
- [ ] `Tools/BuiltIn/CodeInterpreterTool.php`

### 🖥️ Artisan Commands (Phase 3)
- [ ] `Console/Commands/MakeToolCommand.php` — `swarm:make-tool`
- [ ] `Console/Commands/MakeFlowCommand.php` — `swarm:make-flow`

### 📄 Stubs (Phase 3)
- [ ] `stubs/tool.stub`
- [ ] `stubs/flow.stub`

### ✅ Tests (Phase 3)
- [ ] `tests/Feature/KnowledgeBaseTest.php`
- [ ] `tests/Feature/FlowTest.php`
- [ ] `tests/Feature/StructuredOutputTest.php`
- [ ] `tests/Feature/HumanInTheLoopTest.php`
- [ ] `tests/Feature/BroadcastingTest.php`

---

## Phase 4 — Production Hardening
> Testing · Fake helpers · Error handling · Static analysis · CI/CD · Docs · Packagist

### 🧪 Testing Infrastructure
- [ ] `SwarmFake` testing helper — mock LLM calls without real API
- [ ] `AgentFake` — mock individual agents
- [ ] `ToolFake` — mock tool responses
- [ ] Complete all unit + feature tests
- [ ] Target: >90% code coverage

### 🛡️ Error Handling & Reliability
- [ ] `Exceptions/SwarmException.php`
- [ ] `Exceptions/AgentException.php`
- [ ] `Exceptions/TaskException.php`
- [ ] `Exceptions/ToolException.php`
- [ ] `Exceptions/LLMException.php`
- [ ] `Exceptions/MaxIterationsException.php`
- [ ] `Exceptions/HumanInputTimeoutException.php`
- [ ] Retry strategies for LLM failures
- [ ] Graceful degradation (vector DB unavailable → SQL fallback)
- [ ] Rate limiter implementation `Support/RateLimiter.php`
- [ ] Token counter `Support/TokenCounter.php`

### 🔍 Support Utilities
- [ ] `Support/PromptBuilder.php` — system prompt construction
- [ ] `Support/Traits/HasMemory.php`
- [ ] `Support/Traits/HasTools.php`
- [ ] `Support/Traits/HasCallbacks.php`
- [ ] `Support/Traits/Configurable.php`
- [ ] `Support/Pipelines/ValidateAgent.php`
- [ ] `Support/Pipelines/ResolveTools.php`
- [ ] `Support/Pipelines/InjectMemoryContext.php`
- [ ] `Support/Pipelines/ExecuteAgentLoop.php`

### 🖥️ Artisan Commands (Phase 4)
- [ ] `Console/Commands/ShowOutputCommand.php` — `swarm:output {id}`

### 📏 Quality Gates
- [ ] Larastan level 6 — zero errors
- [ ] Laravel Pint — zero style violations
- [ ] All tests green on PHP 8.2 + PHP 8.3
- [ ] All tests green on Laravel 11 + Laravel 12

### 🚀 Release Preparation
- [ ] `README.md` — comprehensive docs with examples
- [ ] `CHANGELOG.md` — v1.0.0 entry
- [ ] `CONTRIBUTING.md`
- [ ] `SECURITY.md`
- [ ] `.github/workflows/run-tests.yml` — final CI matrix
- [ ] `.github/workflows/update-changelog.yml`
- [ ] Packagist account + package submission
- [ ] GitHub repository setup (topics, description, social preview)
- [ ] v1.0.0 GitHub release with release notes

---

## 📊 Progress Overview

| Phase | Status | Tasks |
|---|---|---|
| Phase 1 — Core Foundation | `[ ]` Not started | ~50 tasks |
| Phase 2 — Processes & Memory | `[ ]` Not started | ~35 tasks |
| Phase 3 — Knowledge & Flows | `[ ]` Not started | ~30 tasks |
| Phase 4 — Production Hardening | `[ ]` Not started | ~25 tasks |
| **Total** | | **~140 tasks** |
