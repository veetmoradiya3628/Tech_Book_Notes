
### Basics of AI Agents

What is Agentic AI ?
- Agentic AI is a type of AI that can take up a task or goal from a user and then work toward completing it on its own, with minimal human guidance. It plans, takes action, adapts to changes, and seeks help only when necessary.

AI Agent is an application of Generative AI
LLM
- Llama
- GPT
- Mistal
- Gemini

Prompt --> Model --> Response
Task like
- Translation
- Summarization
- Chat operation
- NER - NLP task
- Image generation

LLM 
- Knowledge cutoff - Till the date on which the model is trained from internet data
Fine tuning model

RAG
- Retrieval Augmented Generation
- Knowledge base / Database - Vector database

Agent with Tool
- Internet search tool

Characteristics of Agentic AI
- Autonomous
	- Ability to make decision and take actions on its own to achieve a given goal, without needing step-by-step human instructions
	- Controlled via
		- Permission scope
		- Human-in-the-loop (HITL)
		- Override controls
		- Guardrails / Policies
- Goal oriented
	- Goals acts as a compass for Autonomy
	- Goals can come with constraints
	- Goals are stored in core memory
- Planning
	- It is an agent's ability to breakdown a high-level goal into a structured sequence of actions or subgoals and decide the best path to achieve the desired outcome
	- Evaluate plan by
		- Efficiency - which is faster ?
		- Tool availability - Which tools are available ?
		- Cost - does it require premium tools ?
		- Risk - Will it fail if we get no applications ?
		- Alignment - with constraints (remote-only? budget ?)
- Reasoning
	- Cognitive process through which an agentic AI system interprets information, draws conclusions, and makes decisions - both while planning ahead and while executing actions in real time.
	- During planning
		- Goal decomposition
		- Tool selection
		- Resource estimation
	- During execution
		- Decision-making
		- HITL handling
		- Error handling
- Adaptability
	- Agent's ability to modify its plans, strategies, or actions in response to unexpected conditions, all while staying aligned with the goal.
	- Failure
	- External feedback
	- Changing goals
- Context Awareness
	- Short term memory
	- Long term memory

Components
- Brain
	- LLM
	- Goal interpretation
	- Planning
	- Reasoning
	- Tool selection
- Orchestrator
	- AI agent building framework
	- Task sequencing
	- Conditional routing
	- Retry logic
	- Looping & Iteration
	- Delegation
- Tool
	- External access
	- Knowledge base access
- Memory
	- Short-term memory
	- Long-term memory
	- State tracking
- Supervisor
	- Approval requests (HITL)
	- Guardrails Enforcement
	- Edge case escalation
	- HITL

Async programming
Sub-routine vs. Co-routine
Parallelism vs. Concurrency

### Pydantic
- Widely used data validation & settings management library for python, utilizing type hints to ensure data structure integrity.
- Features
	- Data validation & parsing
	- Type hint integration
	- Fast performance
	- strict and lex modes
	- clear error handling
	- JSON schema generation

### LangChain

UV package manager
- uv init
- uv venv
- uv add -r <req.txt>

