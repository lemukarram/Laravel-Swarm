# LaravelSwarm — Production-Ready Multi-Agent AI Framework for Laravel

> **A 100% CrewAI feature-parity package for Laravel/PHP** — built with Laravel-native patterns, first-class DX, and production-grade architecture.

## ✅ All Design Decisions — LOCKED

| # | Question | Decision |
|---|---|---|
| 1 | **Package Name** | `laravelswarm/laravelswarm` · Namespace `LaravelSwarm\` · Facade `Swarm::` |
| 2 | **Build Scope** | Full Build — All 4 phases, complete v1.0 release |
| 3 | **Vector Database** | Pluggable driver system — pgvector (default) + Pinecone, ChromaDB, Weaviate, SQL |
| 4 | **LLM Abstraction** | Own HTTP driver system (zero deps) + optional `prism-php/prism` adapter |
| 5 | **Ollama / Local LLMs** | ✅ Full first-class support in v1.0 (OpenAI-compatible, ~50 lines) |
| 6 | **Broadcasting** | ✅ Real-time agent broadcasting in v1.0, off by default (`SWARM_BROADCAST=false`) |

---

## 🎯 Vision

**LaravelSwarm** brings the full power of CrewAI's multi-agent AI orchestration to the PHP/Laravel ecosystem. Developers define intelligent **Agents** with roles and tools, group them into **Crews**, assign **Tasks**, and the framework orchestrates everything — deeply integrated with Laravel's Queue, Events, Cache, DB, Artisan, and Broadcasting systems.

---

## 📦 Package Identity

| Property | Value |
|---|---|
| **Package Name** | `laravelswarm/laravelswarm` |
| **Namespace** | `LaravelSwarm\\` |
| **Facade** | `use LaravelSwarm\Facades\Swarm;` |
| **PHP** | `^8.2` (readonly classes, enums, fibers) |
| **Laravel** | `^11.0 \| ^12.0` |
| **License** | MIT |
| **Testing** | Pest v3 + Orchestra Testbench v9 |

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                      LaravelCrew                        │
│                                                         │
│  Flow Layer     →  Higher-level pipeline orchestration  │
│  ─────────────────────────────────────────────────────  │
│  Crew Layer     →  Orchestrates agents + tasks          │
│  Process Layer  →  Sequential | Hierarchical | Parallel │
│  Agent Layer    →  Role-based AI actors with tools      │
│  Task Layer     →  Work units with context chaining     │
│  ─────────────────────────────────────────────────────  │
│  LLM Layer      →  Multi-provider abstraction           │
│  Tool Layer     →  Extensible tool system               │
│  Memory Layer   →  Short/Long/Entity/User memory        │
│  Knowledge Layer→  RAG / Knowledge Bases                │
│  ─────────────────────────────────────────────────────  │
│  Infrastructure →  Queue, Events, Artisan, Facades, DB  │
└─────────────────────────────────────────────────────────┘
```

---

## 🗂️ Complete Directory Structure

```
laravelcrew/
├── src/
│   │
│   ├── Agents/
│   │   ├── Agent.php                         # Abstract base agent
│   │   ├── AgentBuilder.php                  # Fluent builder
│   │   └── Contracts/
│   │       └── AgentInterface.php
│   │
│   ├── Tasks/
│   │   ├── Task.php                          # Abstract base task
│   │   ├── TaskBuilder.php                   # Fluent builder
│   │   ├── TaskOutput.php                    # readonly result DTO
│   │   └── Contracts/
│   │       └── TaskInterface.php
│   │
│   ├── Crews/
│   │   ├── Crew.php                          # Abstract crew orchestrator
│   │   ├── CrewBuilder.php                   # Fluent builder
│   │   ├── CrewOutput.php                    # readonly result DTO
│   │   ├── CrewRunner.php                    # Core execution engine
│   │   └── Contracts/
│   │       └── CrewInterface.php
│   │
│   ├── Processes/
│   │   ├── Contracts/
│   │   │   └── ProcessInterface.php
│   │   ├── SequentialProcess.php             # Task 1 → 2 → 3
│   │   ├── HierarchicalProcess.php           # Manager LLM delegates
│   │   └── ParallelProcess.php               # Queue-based concurrency
│   │
│   ├── LLM/
│   │   ├── Contracts/
│   │   │   └── LLMProviderInterface.php
│   │   ├── LLMManager.php                    # Extends Laravel Manager
│   │   ├── DTOs/
│   │   │   ├── Message.php                   # readonly chat message
│   │   │   ├── LLMRequest.php                # readonly request DTO
│   │   │   └── LLMResponse.php               # readonly response DTO
│   │   ├── Providers/
│   │   │   ├── OpenAIProvider.php
│   │   │   ├── AnthropicProvider.php
│   │   │   ├── GeminiProvider.php
│   │   │   ├── OllamaProvider.php
│   │   │   ├── GroqProvider.php
│   │   │   └── AzureOpenAIProvider.php
│   │   └── Traits/
│   │       └── HasLLM.php
│   │
│   ├── Tools/
│   │   ├── BaseTool.php                      # Abstract tool base
│   │   ├── ToolRegistry.php                  # Discovery + resolution
│   │   ├── ToolResult.php                    # readonly result DTO
│   │   ├── Attributes/
│   │   │   └── Tool.php                      # #[Tool] PHP 8.2 attribute
│   │   ├── Contracts/
│   │   │   └── ToolInterface.php
│   │   └── BuiltIn/
│   │       ├── WebSearchTool.php             # Serper / Tavily / DuckDuckGo
│   │       ├── ScrapeWebsiteTool.php
│   │       ├── FileReadTool.php
│   │       ├── FileWriteTool.php
│   │       ├── DirectoryReadTool.php
│   │       ├── PDFReadTool.php
│   │       ├── DatabaseQueryTool.php         # Laravel DB integration
│   │       ├── HttpRequestTool.php           # Laravel HTTP client
│   │       ├── RagSearchTool.php             # Vector similarity search
│   │       ├── CodeInterpreterTool.php
│   │       └── GithubSearchTool.php
│   │
│   ├── Memory/
│   │   ├── Contracts/
│   │   │   └── MemoryInterface.php
│   │   ├── ShortTermMemory.php               # In-request/cache memory
│   │   ├── LongTermMemory.php                # DB-persisted across runs
│   │   ├── EntityMemory.php                  # Extracted facts/entities
│   │   ├── UserMemory.php                    # Per-user scoped memory
│   │   ├── Storage/
│   │   │   ├── Contracts/
│   │   │   │   └── StorageInterface.php
│   │   │   ├── DatabaseStorage.php           # Eloquent-backed
│   │   │   ├── CacheStorage.php              # Laravel Cache
│   │   │   └── VectorStorage.php             # pgvector / Pinecone
│   │   └── Embedders/
│   │       ├── Contracts/
│   │       │   └── EmbedderInterface.php
│   │       ├── OpenAIEmbedder.php
│   │       ├── GeminiEmbedder.php
│   │       └── OllamaEmbedder.php
│   │
│   ├── Knowledge/
│   │   ├── KnowledgeBase.php
│   │   ├── Chunker.php                       # Text chunking strategies
│   │   ├── Sources/
│   │   │   ├── Contracts/
│   │   │   │   └── KnowledgeSourceInterface.php
│   │   │   ├── TextKnowledge.php
│   │   │   ├── FileKnowledge.php
│   │   │   ├── PDFKnowledge.php
│   │   │   ├── WebsiteKnowledge.php
│   │   │   └── DatabaseKnowledge.php         # Query an Eloquent model
│   │   └── Retrievers/
│   │       └── SimilarityRetriever.php
│   │
│   ├── Flows/
│   │   ├── Flow.php                          # Abstract pipeline base
│   │   ├── FlowState.php                     # Shared mutable state DTO
│   │   ├── FlowRunner.php                    # Reflects on #[Start/#[Listen]
│   │   ├── Attributes/
│   │   │   ├── Start.php                     # #[Start] PHP attribute
│   │   │   ├── Listen.php                    # #[Listen('method')] attribute
│   │   │   └── Router.php                    # #[Router('method')] attribute
│   │   └── Contracts/
│   │       └── FlowInterface.php
│   │
│   ├── Outputs/
│   │   ├── TaskOutput.php                    # readonly class
│   │   ├── CrewOutput.php                    # readonly class
│   │   ├── TokenUsage.php                    # readonly stats DTO
│   │   └── Structured/
│   │       ├── StructuredOutput.php          # Base for typed outputs
│   │       └── JsonSchemaBuilder.php         # Auto-builds JSON schema
│   │
│   ├── Enums/
│   │   ├── Process.php                       # SEQUENTIAL|HIERARCHICAL|PARALLEL
│   │   ├── MemoryType.php                    # SHORT_TERM|LONG_TERM|ENTITY|USER
│   │   ├── ExecutionStatus.php               # PENDING|RUNNING|COMPLETED|FAILED
│   │   └── MessageRole.php                   # SYSTEM|USER|ASSISTANT|TOOL
│   │
│   ├── Events/
│   │   ├── AgentActionStarted.php
│   │   ├── AgentActionCompleted.php
│   │   ├── AgentThinking.php
│   │   ├── AgentToolUseStarted.php
│   │   ├── AgentToolUseCompleted.php
│   │   ├── TaskStarted.php
│   │   ├── TaskCompleted.php
│   │   ├── TaskFailed.php
│   │   ├── CrewStarted.php
│   │   ├── CrewCompleted.php
│   │   ├── CrewFailed.php
│   │   └── HumanInputRequested.php
│   │
│   ├── Listeners/
│   │   ├── LogCrewExecution.php
│   │   ├── PersistTaskOutput.php
│   │   └── NotifyHumanInput.php
│   │
│   ├── Jobs/
│   │   ├── RunCrewJob.php                    # Queue crew kickoff
│   │   ├── RunTaskJob.php                    # Queue individual task
│   │   └── RunParallelTasksJob.php           # Bus::batch() for parallel
│   │
│   ├── Models/
│   │   ├── CrewExecution.php                 # Eloquent: run history
│   │   ├── CrewTaskOutput.php                # Eloquent: task results
│   │   ├── CrewMemory.php                    # Eloquent: memory store
│   │   └── CrewEntityMemory.php              # Eloquent: entity store
│   │
│   ├── Http/
│   │   ├── Controllers/
│   │   │   └── CrewWebhookController.php
│   │   └── Middleware/
│   │       └── AuthenticateCrewRequest.php
│   │
│   ├── Console/
│   │   └── Commands/
│   │       ├── InstallCommand.php            # swarm:install
│   │       ├── MakeAgentCommand.php          # swarm:make-agent {Name}
│   │       ├── MakeTaskCommand.php           # swarm:make-task {Name}
│   │       ├── MakeCrewCommand.php           # swarm:make-crew {Name}
│   │       ├── MakeToolCommand.php           # swarm:make-tool {Name}
│   │       ├── MakeFlowCommand.php           # swarm:make-flow {Name}
│   │       ├── RunCrewCommand.php            # swarm:run {Crew}
│   │       ├── ListToolsCommand.php          # swarm:tools
│   │       └── ListExecutionsCommand.php     # swarm:executions
│   │
│   ├── Exceptions/
│   │   ├── CrewException.php
│   │   ├── AgentException.php
│   │   ├── TaskException.php
│   │   ├── ToolException.php
│   │   ├── LLMException.php
│   │   ├── MaxIterationsException.php
│   │   └── HumanInputTimeoutException.php
│   │
│   ├── Support/
│   │   ├── Facades/
│   │   │   └── Swarm.php                     # Extends Illuminate\Facades\Facade
│   │   ├── Traits/
│   │   │   ├── HasMemory.php
│   │   │   ├── HasTools.php
│   │   │   ├── HasCallbacks.php
│   │   │   └── Configurable.php
│   │   ├── Pipelines/
│   │   │   ├── ValidateAgent.php
│   │   │   ├── ResolveTools.php
│   │   │   ├── InjectMemoryContext.php
│   │   │   └── ExecuteAgentLoop.php
│   │   ├── PromptBuilder.php                 # Builds system prompts
│   │   ├── TokenCounter.php                  # Track token usage
│   │   └── RateLimiter.php                   # Per-crew/agent RPM
│   │
│   └── LaravelSwarmServiceProvider.php        # Main service provider
│
├── config/
│   └── crew.php
│
├── database/
│   └── migrations/
│       ├── 2024_01_01_000001_create_crew_executions_table.php
│       ├── 2024_01_01_000002_create_crew_task_outputs_table.php
│       ├── 2024_01_01_000003_create_crew_memories_table.php
│       └── 2024_01_01_000004_create_crew_entity_memories_table.php
│
├── stubs/
│   ├── agent.stub
│   ├── task.stub
│   ├── crew.stub
│   ├── tool.stub
│   └── flow.stub
│
├── routes/
│   └── crew.php
│
├── tests/
│   ├── Unit/
│   │   ├── Agents/AgentTest.php
│   │   ├── Tasks/TaskTest.php
│   │   ├── Tools/BaseToolTest.php
│   │   ├── Memory/ShortTermMemoryTest.php
│   │   └── LLM/LLMManagerTest.php
│   ├── Feature/
│   │   ├── SequentialCrewTest.php
│   │   ├── HierarchicalCrewTest.php
│   │   ├── ParallelCrewTest.php
│   │   └── FlowTest.php
│   ├── Pest.php
│   └── TestCase.php                          # Extends Orchestra Testbench
│
├── .github/
│   └── workflows/
│       └── run-tests.yml                     # PHP 8.2/8.3 × Laravel 11/12 matrix
│
├── composer.json
├── phpunit.xml
├── phpstan.neon
├── pint.json
└── README.md
```

---

## 🧠 Core Concepts — Full Specification

### 1. Agent

```php
// Class-based (recommended for reusable agents)
class ResearchAgent extends Agent
{
    protected string $role      = 'Senior Research Analyst';
    protected string $goal      = 'Uncover cutting-edge developments in {topic}';
    protected string $backstory = 'You are an expert researcher with 10+ years of experience. You excel at synthesizing complex information from diverse sources.';

    protected string  $llm             = 'openai';
    protected string  $model           = 'gpt-4o';
    protected float   $temperature     = 0.7;
    protected bool    $verbose         = true;
    protected bool    $allowDelegation = true;
    protected int     $maxIter         = 25;
    protected ?int    $maxRpm          = null;
    protected bool    $useMemory       = true;
    protected ?int    $maxExecutionTime = null;      // seconds
    protected array   $tools           = [WebSearchTool::class, FileReadTool::class];
    protected ?string $systemTemplate  = null;       // override system prompt
    protected ?string $responseTemplate = null;

    // Dynamic tool resolution
    public function tools(): array
    {
        return [...$this->tools, new CustomTool(auth()->user())];
    }

    // Step callback — fired after each reasoning step
    public function onStep(AgentStep $step): void
    {
        Log::debug("Agent step: {$step->thought}");
    }
}

// Fluent builder (for dynamic/inline agents)
$agent = Agent::make()
    ->role('Senior Research Analyst')
    ->goal('Uncover developments in {topic}')
    ->backstory('Expert researcher...')
    ->llm('openai', 'gpt-4o')
    ->tools([WebSearchTool::class, new DatabaseQueryTool()])
    ->allowDelegation()
    ->maxIterations(25)
    ->withMemory()
    ->verbose()
    ->build();
```

| Property | Type | Description |
|---|---|---|
| `role` | `string` | Agent's job title / persona |
| `goal` | `string` | What the agent tries to achieve (supports `{var}` interpolation) |
| `backstory` | `string` | Context shaping personality and expertise |
| `llm` | `string` | LLM provider key from `config/crew.php` |
| `model` | `string` | Specific model identifier |
| `temperature` | `float` | LLM creativity (0.0–2.0) |
| `tools` | `array` | Tool class names or instances |
| `verbose` | `bool` | Enable detailed step logging |
| `allowDelegation` | `bool` | Can delegate to other agents in the crew |
| `maxIter` | `int` | Maximum reasoning iterations (default: 25) |
| `maxRpm` | `?int` | Rate limit (requests per minute) |
| `useMemory` | `bool` | Enable memory for this agent |
| `maxExecutionTime` | `?int` | Timeout in seconds |
| `systemTemplate` | `?string` | Custom Blade/string template for system prompt |

---

### 2. Task

```php
// Class-based
class ResearchTask extends Task
{
    protected string $description    = 'Conduct thorough research on {topic}. Find recent trends, statistics, expert opinions, and emerging developments. Cite all sources.';
    protected string $expectedOutput = 'A comprehensive research report with at least 10 data points, properly cited in markdown format.';
    protected string $agent          = ResearchAgent::class;
    protected array  $context        = [];               // Task classes that feed context
    protected bool   $asyncExecution = false;
    protected ?string $outputFile    = null;             // storage_path('outputs/research.md')
    protected ?string $outputJson    = null;             // StructuredOutput subclass
    protected bool   $humanInput     = false;            // pause for human review

    // Dynamic context — resolved at runtime
    public function context(): array
    {
        return [MarketAnalysisTask::class];
    }

    // Callback on completion
    public function onComplete(TaskOutput $output): void
    {
        Article::create(['content' => $output->raw]);
    }
}

// Fluent builder
$task = Task::make()
    ->description('Research the AI market in {industry}')
    ->expectedOutput('Detailed report with market size, top players, and trends')
    ->assignTo(ResearchAgent::class)
    ->withContext([MarketSizingTask::class])
    ->async()
    ->outputTo(storage_path('reports/ai-market.md'))
    ->outputStructure(MarketReportOutput::class)
    ->requireHumanInput()
    ->onComplete(fn(TaskOutput $out) => Report::create(['data' => $out->json]))
    ->build();
```

| Property | Type | Description |
|---|---|---|
| `description` | `string` | Task instructions (supports `{variable}` interpolation) |
| `expectedOutput` | `string` | Quality benchmark for the LLM |
| `agent` | `string\|Agent` | Responsible agent class or instance |
| `context` | `array` | Task classes whose outputs are provided as context |
| `asyncExecution` | `bool` | Dispatch to queue instead of inline |
| `outputFile` | `?string` | Save raw output to this file path |
| `outputJson` | `?string` | `StructuredOutput` subclass for typed JSON |
| `humanInput` | `bool` | Pause crew and emit `HumanInputRequested` event |

---

### 3. Crew

```php
// Class-based
class ContentCreationCrew extends Crew
{
    protected array  $agents   = [ResearchAgent::class, WriterAgent::class, EditorAgent::class];
    protected array  $tasks    = [ResearchTask::class, WriteTask::class, EditTask::class];
    protected string $process  = Process::SEQUENTIAL;
    protected bool   $verbose  = true;
    protected bool   $memory   = true;
    protected string $managerLlm = 'openai';       // for hierarchical
    protected string $managerModel = 'gpt-4o';
    protected int    $maxRpm   = 100;
    protected ?string $language = 'English';

    // Dynamic resolution
    public function agents(): array { ... }
    public function tasks(): array { ... }
}

// Execution API
$crew = ContentCreationCrew::make();

// Synchronous
$result = $crew->kickoff(['topic' => 'AI in Healthcare 2025']);
echo $result->raw;               // Full final output string
echo $result->tokenUsage->total; // Total tokens used
echo $result->tasks[0]->raw;     // Individual task output

// Asynchronous (dispatches RunCrewJob to queue)
$jobId = $crew->kickoffAsync(['topic' => 'AI in Healthcare']);
$result = Swarm::getResult($jobId); // Poll or listen to CrewCompleted event

// Batch execution (runs for each input set)
$results = $crew->kickoffForEach([
    ['topic' => 'AI in Healthcare'],
    ['topic' => 'AI in Finance'],
    ['topic' => 'AI in Education'],
]);
```

---

### 4. Process Types

#### Sequential (default)
```
Input → [Task 1 / Agent A] → [Task 2 / Agent B] → [Task 3 / Agent C] → Output
                Output 1 ──→ Context              Output 2 ──→ Context
```

#### Hierarchical
```
                    [Manager LLM]
                   /      |      \
         [Agent A]    [Agent B]   [Agent C]
          Task 1        Task 2      Task 3
             ↘             ↓          ↙
                   [Manager LLM]       ← Reviews & finalizes
```
The manager LLM dynamically assigns tasks, reviews outputs, and can re-delegate.

#### Parallel *(LaravelSwarm extension — not in Python CrewAI)*
```
[Agent A / Task 1] ─┐
[Agent B / Task 2] ─┼── Bus::batch() ──→ [Aggregator Task] → Output
[Agent C / Task 3] ─┘
```
Tasks run as concurrent Laravel Queue jobs via `Bus::batch()`. An aggregation step combines all results.

---

### 5. LLM Abstraction (Driver Manager Pattern)

```php
// Extends Laravel's built-in Manager pattern
class LLMManager extends Manager
{
    public function getDefaultDriver(): string
    {
        return config('crew.default_llm', 'openai');
    }

    public function createOpenaiDriver(): LLMProviderInterface
    {
        return new OpenAIProvider(config('crew.llm.openai'));
    }

    public function createAnthropicDriver(): LLMProviderInterface
    {
        return new AnthropicProvider(config('crew.llm.anthropic'));
    }

    public function createGeminiDriver(): LLMProviderInterface
    {
        return new GeminiProvider(config('crew.llm.gemini'));
    }

    public function createOllamaDriver(): LLMProviderInterface
    {
        return new OllamaProvider(config('crew.llm.ollama'));
    }
}

// All providers implement this contract
interface LLMProviderInterface
{
    public function chat(array $messages, array $tools = [], array $options = []): LLMResponse;
    public function embed(string $text): array;
    public function stream(array $messages): \Generator;
    public function supports(string $feature): bool; // 'tools', 'vision', 'streaming'
}

// Readonly DTOs
readonly class LLMResponse
{
    public function __construct(
        public string     $content,
        public array      $toolCalls,
        public TokenUsage $usage,
        public string     $model,
        public string     $finishReason,
    ) {}
}

readonly class TokenUsage
{
    public function __construct(
        public int $inputTokens,
        public int $outputTokens,
    ) {}

    public int $total { get => $this->inputTokens + $this->outputTokens; }
}
```

> **Implementation note**: Each provider uses Laravel's HTTP client (`Http::withHeaders()->post()`) — no extra dependencies like openai-php. This keeps the package dependency-light. However, users can optionally configure it to use `prism-php/prism` as the HTTP adapter.

---

### 6. Tool System

```php
// Method 1: Class-based tool (recommended for complex tools)
class WebSearchTool extends BaseTool
{
    protected string $name        = 'web_search';
    protected string $description = 'Search the web for current, real-time information. Use when you need facts, news, or data not in your training. Input: the search query.';

    // JSON Schema for function calling
    protected function inputSchema(): array
    {
        return [
            'type' => 'object',
            'properties' => [
                'query'       => ['type' => 'string', 'description' => 'The search query'],
                'num_results' => ['type' => 'integer', 'description' => 'Number of results', 'default' => 5],
            ],
            'required' => ['query'],
        ];
    }

    protected function execute(array $input): ToolResult
    {
        try {
            $results = Http::withHeaders(['X-API-KEY' => config('crew.tools.web_search.api_key')])
                ->get('https://google.serper.dev/search', ['q' => $input['query'], 'num' => $input['num_results'] ?? 5])
                ->throw()
                ->json();

            return ToolResult::success($this->formatResults($results));
        } catch (\Exception $e) {
            return ToolResult::failure("Search failed: {$e->getMessage()}");
        }
    }
}

// Method 2: PHP 8.2 Attribute on any class method
class MyService
{
    #[Tool(
        name: 'get_weather',
        description: 'Get current weather for a city. Input: city name as string.'
    )]
    public function getWeather(string $city): string
    {
        return WeatherApi::fetch($city);
    }
}

// Register attribute-based tools
$agent->withTools([MyService::class]); // ToolRegistry reflects on methods
```

**Built-in Tools:**
| Tool | Search Provider | Description |
|---|---|---|
| `WebSearchTool` | Serper/Tavily/DuckDuckGo | Real-time web search |
| `ScrapeWebsiteTool` | Laravel HTTP | Scrape & parse web pages |
| `FileReadTool` | Laravel Storage | Read files from any disk |
| `FileWriteTool` | Laravel Storage | Write files to any disk |
| `DirectoryReadTool` | Laravel Storage | List directory contents |
| `PDFReadTool` | smalot/pdfparser | Extract text from PDFs |
| `DatabaseQueryTool` | Laravel DB | Safe read-only DB queries |
| `HttpRequestTool` | Laravel HTTP | Make arbitrary HTTP requests |
| `RagSearchTool` | pgvector | Semantic knowledge base search |
| `CodeInterpreterTool` | PHP sandbox | Execute code safely |
| `GithubSearchTool` | GitHub API | Search repositories/code |

---

### 7. Memory System

```
┌─────────────────────────────────────────────────────────┐
│                    Memory Architecture                  │
│                                                         │
│  ShortTermMemory  → Laravel Cache, TTL-based            │
│                     (conversation window per run)        │
│                                                         │
│  LongTermMemory   → DB table + vector embeddings        │
│                     (recalled across separate runs)      │
│                                                         │
│  EntityMemory     → Extracted named entities            │
│                     (people, orgs, concepts, facts)      │
│                                                         │
│  UserMemory       → Per-user_id scoped store            │
│                     (personalization across sessions)    │
└─────────────────────────────────────────────────────────┘
```

**Vector Storage Strategy**: Uses pgvector (primary). Driver-based system allows Pinecone, ChromaDB, or Weaviate as alternatives.

```php
// Embedder contract — supports OpenAI, Gemini, Ollama
interface EmbedderInterface
{
    public function embed(string $text): array;     // returns float[]
    public function embedBatch(array $texts): array; // returns float[][]
    public function dimensions(): int;
}
```

---

### 8. Knowledge (RAG)

```php
class ProductDocumentationKB extends KnowledgeBase
{
    protected array $sources = [
        PDFKnowledge::class    => ['path' => storage_path('knowledge/product-manual.pdf')],
        WebsiteKnowledge::class => ['url' => 'https://docs.myproduct.com', 'max_depth' => 3],
        DatabaseKnowledge::class => [
            'model'   => Product::class,
            'columns' => ['name', 'description', 'specifications'],
        ],
    ];

    protected string $embedder   = 'openai';
    protected string $embedModel = 'text-embedding-3-small';
    protected int    $chunkSize  = 1000;
    protected int    $chunkOverlap = 200;
}

// Attach to crew
$crew->withKnowledge(ProductDocumentationKB::class);

// Attach to individual agent
$agent->withKnowledge(ProductDocumentationKB::class);
```

---

### 9. Flows (Pipeline Orchestration)

Flows are higher-level coordinators that chain multiple crews and PHP operations:

```php
class ContentMarketingFlow extends Flow
{
    #[Start]
    public function research(FlowState $state): FlowState
    {
        $output = ContentResearchCrew::make()->kickoff(['topic' => $state->topic]);
        return $state->merge(['research' => $output->raw]);
    }

    #[Listen('research')]
    public function write(FlowState $state): FlowState
    {
        $output = ArticleWritingCrew::make()
            ->kickoff(['research' => $state->research, 'topic' => $state->topic]);
        return $state->merge(['article' => $output->raw]);
    }

    #[Router('write')]
    public function qualityGate(FlowState $state): string
    {
        return strlen($state->article) > 800 ? 'publish' : 'rewrite';
    }

    #[Listen('publish')]
    public function publish(FlowState $state): FlowState
    {
        $article = Article::create(['content' => $state->article, 'topic' => $state->topic]);
        return $state->merge(['published_id' => $article->id]);
    }

    #[Listen('rewrite')]
    public function rewrite(FlowState $state): FlowState
    {
        // Loop back: send to write step
        return $this->runMethod('write', $state->merge(['feedback' => 'Article too short, expand.']));
    }
}

// Execute
$flow   = new ContentMarketingFlow(['topic' => 'AI in Healthcare']);
$result = $flow->kickoff();

// Async
$jobId  = $flow->kickoffAsync();
```

---

### 10. Structured Output

Type-safe output that forces the LLM to return JSON matching a PHP class schema:

```php
class BlogPostOutput extends StructuredOutput
{
    public string $title;
    public string $introduction;
    public string $body;
    public array  $tags;            // string[]
    public string $conclusion;
    public string $metaDescription;
    public int    $estimatedReadingMinutes;
}

// Attach to task
$task = Task::make()
    ->description('Write a blog post about {topic}')
    ->outputStructure(BlogPostOutput::class)
    ->build();

// Access typed result
$output = ContentCrew::make()->kickoff(['topic' => 'AI']);
$post   = $output->tasks[0]->structured; // BlogPostOutput instance
echo $post->title;
echo implode(', ', $post->tags);
```

The `JsonSchemaBuilder` auto-generates the JSON schema from the PHP class properties and type hints using reflection, which is passed to the LLM as a structured output constraint.

---

### 11. Events & Real-Time Broadcasting

```php
// All events are readonly classes implementing ShouldDispatchAfterCommit

readonly class TaskCompleted
{
    use Dispatchable, SerializesModels;

    public function __construct(
        public string     $executionId,
        public string     $taskClass,
        public string     $agentClass,
        public TaskOutput $output,
    ) {}
}

// Listen in app
Event::listen(TaskCompleted::class, function(TaskCompleted $e) {
    broadcast(new AgentUpdateBroadcast($e))->toOthers();
});

// Full observability via Telescope/Horizon tags
class RunTaskJob implements ShouldQueue
{
    public function tags(): array
    {
        return ['crew', "crew:{$this->crewClass}", "task:{$this->taskClass}"];
    }
}
```

---

### 12. Human-in-the-Loop

```php
// Task requests human input before finalizing
class SensitivePublishTask extends Task
{
    protected bool $humanInput = true;
}

// Crew pauses and dispatches HumanInputRequested event
// Your app handles notification to user (Slack, Email, Pusher, etc.)
Event::listen(HumanInputRequested::class, function($event) {
    Notification::send($reviewer, new ReviewRequiredNotification($event->executionId));
});

// User provides input via your UI → resume crew
Swarm::provideHumanInput(
    executionId: $executionId,
    input: 'Looks great! Please publish with these minor changes: ...'
);
```

---

## ⚙️ Configuration (`config/crew.php`)

```php
return [
    'default_llm' => env('CREW_DEFAULT_LLM', 'openai'),

    'llm' => [
        'openai' => [
            'driver'      => 'openai',
            'api_key'     => env('OPENAI_API_KEY'),
            'model'       => env('OPENAI_MODEL', 'gpt-4o'),
            'temperature' => 0.7,
            'max_tokens'  => 4096,
            'timeout'     => 60,
        ],
        'anthropic' => [
            'driver'      => 'anthropic',
            'api_key'     => env('ANTHROPIC_API_KEY'),
            'model'       => env('ANTHROPIC_MODEL', 'claude-3-5-sonnet-20241022'),
            'temperature' => 0.7,
            'max_tokens'  => 4096,
        ],
        'gemini' => [
            'driver'  => 'gemini',
            'api_key' => env('GEMINI_API_KEY'),
            'model'   => env('GEMINI_MODEL', 'gemini-2.0-flash'),
        ],
        'ollama' => [
            'driver' => 'ollama',
            'host'   => env('OLLAMA_HOST', 'http://localhost:11434'),
            'model'  => env('OLLAMA_MODEL', 'llama3.3'),
        ],
        'groq' => [
            'driver'  => 'groq',
            'api_key' => env('GROQ_API_KEY'),
            'model'   => env('GROQ_MODEL', 'llama-3.3-70b-versatile'),
        ],
        'azure' => [
            'driver'       => 'azure',
            'api_key'      => env('AZURE_OPENAI_API_KEY'),
            'endpoint'     => env('AZURE_OPENAI_ENDPOINT'),
            'deployment'   => env('AZURE_OPENAI_DEPLOYMENT', 'gpt-4o'),
            'api_version'  => '2024-02-01',
        ],
    ],

    'memory' => [
        'enabled'   => env('CREW_MEMORY_ENABLED', true),
        'driver'    => env('CREW_MEMORY_DRIVER', 'database'),
        'embedder'  => env('CREW_EMBEDDER', 'openai'),
        'embed_model' => env('CREW_EMBED_MODEL', 'text-embedding-3-small'),
    ],

    'vector' => [
        'driver'     => env('CREW_VECTOR_DRIVER', 'pgvector'), // pgvector|pinecone|chroma|weaviate
        'dimensions' => env('CREW_VECTOR_DIMS', 1536),
        'metric'     => env('CREW_VECTOR_METRIC', 'cosine'),   // cosine|l2|inner_product
        'pgvector' => [
            'connection' => env('CREW_VECTOR_CONNECTION', 'pgsql'),
            'table'      => 'crew_memories',
        ],
        'pinecone' => [
            'api_key'     => env('PINECONE_API_KEY'),
            'index'       => env('PINECONE_INDEX'),
            'environment' => env('PINECONE_ENVIRONMENT'),
        ],
    ],

    'tools' => [
        'web_search' => [
            'driver'  => env('CREW_SEARCH_DRIVER', 'serper'), // serper|tavily|duckduckgo
            'api_key' => env('SERPER_API_KEY'),
        ],
    ],

    'queue' => [
        'connection' => env('CREW_QUEUE_CONNECTION', config('queue.default')),
        'queue'      => env('CREW_QUEUE', 'crew'),
        'timeout'    => env('CREW_JOB_TIMEOUT', 300),
        'tries'      => env('CREW_JOB_TRIES', 3),
    ],

    'execution' => [
        'max_iterations'  => env('CREW_MAX_ITER', 25),
        'timeout_seconds' => env('CREW_TIMEOUT', 300),
        'max_rpm'         => env('CREW_MAX_RPM', 60),
    ],

    'logging' => [
        'enabled' => env('CREW_LOGGING', true),
        'channel' => env('CREW_LOG_CHANNEL', 'stack'),
        'level'   => env('CREW_LOG_LEVEL', 'debug'),
    ],

    'broadcasting' => [
        'enabled'  => env('CREW_BROADCAST', false),
        'channel'  => env('CREW_BROADCAST_CHANNEL', 'crew-updates'),
    ],

    // User-extensible pipeline pipes
    'pipeline' => [
        'agent_pipes' => [],  // App\CrewPipes\MyCustomPipe::class
    ],
];
```

---

## 🗄️ Database Schema

### `crew_executions`
| Column | Type | Notes |
|---|---|---|
| `id` | `uuid` | Primary key |
| `crew_class` | `string` | e.g. `App\Crews\ContentCrew` |
| `status` | `enum` | `pending\|running\|completed\|failed\|paused` |
| `process` | `string` | `sequential\|hierarchical\|parallel` |
| `inputs` | `json` | Input variables |
| `output` | `longtext` | Final raw output |
| `token_usage` | `json` | `{input, output, total, cost}` |
| `started_at` | `timestamp` | |
| `completed_at` | `timestamp` | |
| `error` | `text` | Exception message if failed |
| `metadata` | `json` | User tags, labels, etc. |

### `crew_task_outputs`
| Column | Type | Notes |
|---|---|---|
| `id` | `uuid` | |
| `execution_id` | `uuid` | FK → crew_executions |
| `task_class` | `string` | |
| `agent_class` | `string` | |
| `output` | `longtext` | Raw text output |
| `structured_output` | `json` | Typed structured output |
| `tool_calls` | `json` | All tool invocations |
| `token_usage` | `json` | |
| `started_at` | `timestamp` | |
| `completed_at` | `timestamp` | |

### `crew_memories`
| Column | Type | Notes |
|---|---|---|
| `id` | `uuid` | |
| `agent_class` | `string` | Owner agent |
| `crew_class` | `string` | Associated crew |
| `user_id` | `nullable` | For user-scoped memories |
| `type` | `enum` | `short_term\|long_term\|entity\|user` |
| `content` | `text` | Memory text |
| `embedding` | `vector(1536)` | pgvector column |
| `score` | `float` | Relevance score when retrieved |
| `metadata` | `json` | |
| `expires_at` | `timestamp?` | TTL for short-term |

### `crew_entity_memories`
| Column | Type | Notes |
|---|---|---|
| `id` | `uuid` | |
| `entity_type` | `string` | `person\|org\|concept\|product` |
| `entity_name` | `string` | The entity's name |
| `description` | `text` | What we know |
| `embedding` | `vector(1536)` | pgvector |
| `metadata` | `json` | |

---

## 🎨 Artisan Commands

```bash
# Setup
php artisan crew:install                               # Publish config, run migrations

# Scaffolding (generates from stubs)
php artisan crew:make-agent ResearchAgent              # → app/Agents/ResearchAgent.php
php artisan crew:make-task   ResearchTask              # → app/Tasks/ResearchTask.php
php artisan crew:make-crew   ContentCrew               # → app/Crews/ContentCrew.php
php artisan crew:make-tool   WebScraperTool            # → app/Tools/WebScraperTool.php
php artisan crew:make-flow   MarketingFlow             # → app/Flows/MarketingFlow.php

# Execution
php artisan crew:run App\\Crews\\ContentCrew           # Run synchronously
php artisan crew:run App\\Crews\\ContentCrew --async   # Dispatch to queue
php artisan crew:run App\\Crews\\ContentCrew --input='{"topic":"AI"}'

# Introspection
php artisan crew:tools                                 # List all registered tools
php artisan crew:executions                            # List recent executions + status
php artisan swarm:output {execution-uuid}               # View a specific run's output
```

---

## 🚀 Complete Usage Example

```php
// 1. Agents (app/Agents/)
class ResearchAgent extends Agent {
    protected string $role      = 'Senior Research Analyst';
    protected string $goal      = 'Find accurate, up-to-date data on {topic}';
    protected string $backstory = 'Expert researcher with access to current information.';
    protected array  $tools     = [WebSearchTool::class, ScrapeWebsiteTool::class];
}

class WriterAgent extends Agent {
    protected string $role      = 'Content Writer';
    protected string $goal      = 'Write engaging, SEO-optimized articles';
    protected string $backstory = 'Award-winning content creator specializing in tech.';
}

// 2. Tasks (app/Tasks/)
class ResearchTask extends Task {
    protected string $description    = 'Research {topic}. Find 10+ recent data points, cite sources.';
    protected string $expectedOutput = 'Detailed research report in markdown with citations.';
    protected string $agent          = ResearchAgent::class;
}

class WriteTask extends Task {
    protected string $description    = 'Write a 1500-word SEO article on {topic} using the research.';
    protected string $expectedOutput = 'A polished article with title, intro, body, and conclusion.';
    protected string $agent          = WriterAgent::class;
    protected array  $context        = [ResearchTask::class];
    protected string $outputJson     = ArticleOutput::class;
}

// 3. Structured Output (app/Outputs/)
class ArticleOutput extends StructuredOutput {
    public string $title;
    public string $introduction;
    public string $body;
    public string $conclusion;
    public array  $tags;
    public string $metaDescription;
}

// 4. Crew (app/Crews/)
class ContentCrew extends Crew {
    protected array  $agents  = [ResearchAgent::class, WriterAgent::class];
    protected array  $tasks   = [ResearchTask::class, WriteTask::class];
    protected string $process = Process::SEQUENTIAL;
    protected bool   $memory  = true;
    protected bool   $verbose = true;
}

// 5. Execute
$result  = ContentCrew::make()->kickoff(['topic' => 'The Future of AI Agents']);
$article = $result->tasks[1]->structured; // ArticleOutput instance

Post::create([
    'title'            => $article->title,
    'content'          => $article->body,
    'meta_description' => $article->metaDescription,
    'tags'             => $article->tags,
]);
```

---

## 📦 composer.json

```json
{
    "name": "laravelswarm/laravelswarm",
    "description": "Production-ready multi-agent AI swarm orchestration for Laravel — a full CrewAI equivalent",
    "keywords": ["laravel", "ai", "agents", "llm", "crewai", "multi-agent", "swarm", "openai", "anthropic"],
    "homepage": "https://github.com/laravelswarm/laravelswarm",
    "license": "MIT",
    "require": {
        "php": "^8.2",
        "illuminate/support": "^11.0|^12.0",
        "illuminate/contracts": "^11.0|^12.0",
        "illuminate/http": "^11.0|^12.0",
        "illuminate/queue": "^11.0|^12.0",
        "illuminate/events": "^11.0|^12.0",
        "illuminate/database": "^11.0|^12.0",
        "spatie/laravel-package-tools": "^1.16"
    },
    "require-dev": {
        "orchestra/testbench": "^9.0",
        "pestphp/pest": "^3.0",
        "pestphp/pest-plugin-laravel": "^3.0",
        "nunomaduro/larastan": "^2.0",
        "laravel/pint": "^1.0",
        "mockery/mockery": "^1.6"
    },
    "suggest": {
        "pgvector/pgvector": "Required for vector-based long-term memory (^0.2)",
        "smalot/pdfparser": "Required for PDFReadTool and PDF knowledge sources",
        "ext-pcntl": "Required for parallel process execution"
    },
    "autoload": {
        "psr-4": {
            "LaravelSwarm\\": "src/"
        }
    },
    "autoload-dev": {
        "psr-4": {
            "LaravelSwarm\\Tests\\": "tests/"
        }
    },
    "extra": {
        "laravel": {
            "providers": ["LaravelSwarm\\LaravelSwarmServiceProvider"],
            "aliases": {"Swarm": "LaravelSwarm\\Support\\Facades\\Swarm"}
        }
    },
    "scripts": {
        "test": "vendor/bin/pest",
        "test:coverage": "vendor/bin/pest --coverage",
        "analyse": "vendor/bin/phpstan analyse",
        "format": "vendor/bin/pint"
    }
}
```

---

## 🔧 Tech Stack Decisions

| Decision | Choice | Rationale |
|---|---|---|
| **PHP minimum** | 8.2 | Readonly classes, enums, first-class callables |
| **Service Provider** | `spatie/laravel-package-tools` | Industry standard, fluent config, install commands |
| **LLM HTTP** | Laravel HTTP Client | Zero extra deps, pooled concurrent requests via `Http::pool()` |
| **Vector DB** | pgvector (primary) + driver pattern | Best PHP support, zero new infra for PostgreSQL users |
| **Async** | Laravel Queue (`Bus::batch()` for parallel) | Native, monitored via Horizon, retry support |
| **Events** | Laravel Events + `ShouldDispatchAfterCommit` | Transaction-safe, user-extensible |
| **Testing** | Pest v3 + Orchestra Testbench v9 | Best Laravel package DX |
| **Static Analysis** | Larastan level 6 | Type safety without being oppressive |
| **Code Style** | Laravel Pint | Standard PHP style |
| **DTOs** | PHP 8.2 `readonly` classes | Immutable, self-documenting |
| **Enums** | PHP 8.1 backed enums | Type-safe Process, Status, MemoryType, etc. |
| **CI/CD** | GitHub Actions (PHP 8.2/8.3 × L11/L12) | Industry standard matrix testing |

---

## 🗓️ Implementation Roadmap

### Phase 1 — Core Foundation (Week 1–2)
Deliverable: A working sequential crew that can call LLMs and run tasks.

- [ ] Package scaffold (composer.json, ServiceProvider via package-tools, Facades)
- [ ] `LLMManager` with OpenAI + Anthropic + Gemini + Ollama drivers
- [ ] Readonly DTOs: `LLMRequest`, `LLMResponse`, `TokenUsage`, `Message`
- [ ] `Agent` abstract class + `AgentBuilder` fluent API
- [ ] `Task` abstract class + `TaskBuilder` fluent API
- [ ] `TaskOutput` + `CrewOutput` readonly classes
- [ ] `SequentialProcess` — core execution engine
- [ ] `Crew` abstract class + `CrewBuilder` + `kickoff()`
- [ ] `BaseTool` + `ToolRegistry` + `#[Tool]` attribute
- [ ] Built-in tools: `WebSearchTool`, `FileReadTool`, `FileWriteTool`
- [ ] Enums: `Process`, `ExecutionStatus`, `MessageRole`
- [ ] Events: `CrewStarted`, `TaskStarted`, `TaskCompleted`, `CrewCompleted`
- [ ] Artisan: `crew:install`, `crew:make-agent`, `crew:make-task`, `crew:make-crew`, `crew:run`
- [ ] Migrations: `crew_executions`, `crew_task_outputs`

### Phase 2 — Advanced Processes & Memory (Week 3–4)
Deliverable: Hierarchical + parallel processes, full memory system.

- [ ] `HierarchicalProcess` with manager LLM and dynamic delegation
- [ ] `ParallelProcess` via `Bus::batch()` + `RunParallelTasksJob`
- [ ] `RunCrewJob` + `RunTaskJob` queue jobs
- [ ] `kickoffAsync()` + `kickoffForEach()` on Crew
- [ ] `ShortTermMemory` (Laravel Cache backed)
- [ ] `LongTermMemory` (DB + pgvector backed)
- [ ] `EntityMemory` with LLM-powered entity extraction
- [ ] `UserMemory` (user-scoped, Eloquent backed)
- [ ] Embedder contracts + OpenAI + Ollama embedders
- [ ] Migrations: `crew_memories`, `crew_entity_memories`
- [ ] `RateLimiter` + `TokenCounter` support utilities
- [ ] Built-in tools: `DatabaseQueryTool`, `HttpRequestTool`, `PDFReadTool`

### Phase 3 — Knowledge, Flows & Structured Output (Week 5–6)
Deliverable: RAG, flow pipelines, typed outputs, human-in-the-loop.

- [ ] `KnowledgeBase` + `TextKnowledge`, `FileKnowledge`, `PDFKnowledge`, `WebsiteKnowledge`, `DatabaseKnowledge`
- [ ] `SimilarityRetriever` + `Chunker`
- [ ] `RagSearchTool`
- [ ] `Flow` abstract class + `FlowState` DTO
- [ ] `FlowRunner` (reflection-based: `#[Start]`, `#[Listen]`, `#[Router]`)
- [ ] PHP attributes: `Start`, `Listen`, `Router`
- [ ] `StructuredOutput` base class + `JsonSchemaBuilder`
- [ ] Human-in-the-loop: `HumanInputRequested` event + `Crew::provideHumanInput()`
- [ ] `UserMemory` + `kickoffAsync()` for Flows
- [ ] Artisan: `crew:make-flow`, `crew:make-tool`, `crew:tools`, `crew:executions`

### Phase 4 — Production Hardening (Week 7–8)
Deliverable: Production-ready, fully tested, published.

- [ ] Complete Unit + Feature test suite (Pest, Orchestra Testbench)
- [ ] `CrewFake` testing helper (mock LLM calls like `PrismFake`)
- [ ] Error handling: retry strategies, graceful degradation
- [ ] Broadcasting support (`crew.broadcasting.enabled`)
- [ ] Built-in tools: `ScrapeWebsiteTool`, `GithubSearchTool`, `CodeInterpreterTool`
- [ ] Streaming response support (generators)
- [ ] Larastan static analysis (level 6 pass)
- [ ] GitHub Actions CI matrix (PHP 8.2/8.3 × Laravel 11/12)
- [ ] Full README + API documentation
- [ ] Packagist publication + GitHub release

---

## 🌟 LaravelSwarm vs CrewAI

| Feature | CrewAI (Python) | LaravelSwarm |
|---|---|---|
| Sequential process | ✅ | ✅ |
| Hierarchical process | ✅ | ✅ |
| Parallel process | ❌ | ✅ via `Bus::batch()` |
| Memory (4 types) | ✅ | ✅ |
| RAG Knowledge | ✅ | ✅ |
| Flow pipelines | ✅ | ✅ with PHP attributes |
| Structured output | ✅ Pydantic | ✅ PHP readonly classes |
| Human-in-the-loop | ✅ | ✅ |
| Tool system | ✅ | ✅ + `#[Tool]` attribute |
| Streaming | ✅ | ✅ generators |
| **Laravel Queue** | ❌ | ✅ native |
| **Eloquent models** | ❌ | ✅ agents can be Eloquent |
| **Horizon monitoring** | ❌ | ✅ tagged jobs |
| **Reverb broadcasting** | ❌ | ✅ real-time events |
| **Artisan commands** | CLI scripts | ✅ native Artisan |
| **Facades** | ❌ | ✅ Laravel facades |
| **PHP Attributes** | Python decorators | ✅ `#[Tool]`, `#[Start]`, `#[Listen]` |
| **Telescope integration** | ❌ | ✅ tagged queries/jobs |

---

## ❓ Open Questions

> [!IMPORTANT]
> **Q1: Package & Vendor Name** — What should the Packagist vendor/package name be? Options: `laravelcrew/laravelcrew`, `your-name/laravel-crew`, or something else?

> [!IMPORTANT]
> **Q2: Build Scope** — Should I build all 4 phases (complete package) or deliver Phase 1+2 as a solid MVP first and iterate from there?

> [!IMPORTANT]
> **Q3: Vector Database** — For memory/knowledge, start with **(a)** pgvector only (simpler, requires PostgreSQL), **(b)** pluggable driver system supporting pgvector + Pinecone + ChromaDB from day one, or **(c)** skip vectors and use plain SQL full-text search initially?

> [!NOTE]
> **Q4: LLM Abstraction** — Build our own HTTP-based provider layer (zero extra deps) or wrap `prism-php/prism` as the LLM transport (gives us providers for free but adds dependency)?

> [!NOTE]
> **Q5: Ollama / Local LLMs** — Is first-class local LLM support (Ollama) a priority for v1, or can it be added later?

> [!NOTE]
> **Q6: Broadcasting** — Include real-time agent step broadcasting (Laravel Reverb/Echo) in v1 or defer to v1.1?
