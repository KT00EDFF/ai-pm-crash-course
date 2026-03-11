# AI Product Management — Quick Reference

> This is the condensed quick-reference companion to the [full AI PM Course](index.html). For complete narrative content, worked examples, and the Shopify AutoWrite case study, start with the [course modules](index.html).

---

## Module 1: The AI Paradigm Shift

### What is AI?

**AI is any system designed to perform tasks that mimic human intelligence.** This definition focuses on outcomes, not technology -- keeping you focused on what matters as a PM.

### The AI Family Tree

Each generation builds on the last:

| Layer | What It Does | Limitation |
|-------|-------------|------------|
| **Rule-Based AI** | Hardcoded if/then decisions (e.g., 1980s chess programs) | Can't handle messy, unpredictable real-world problems |
| **Machine Learning** | Learns patterns from thousands of examples | Struggled with complex, multi-layered problems |
| **Neural Networks** | Weighted pattern recognition inspired by the brain | Only solved specific, contained problems |
| **Deep Learning** | Stacked neural network layers detecting patterns within patterns | Worked for images/audio but struggled with language |
| **LLMs** | Attention-based, multi-layer prediction engines | Probabilistic outputs that can hallucinate |

### LLMs Are Prediction Engines

**Core concept:** LLMs don't "know" things. They predict the most probable next token based on patterns learned from training data.

- **Plausible does not equal true.** Fluent does not equal factual.
- Every response is generated token-by-token through statistical probability
- This probabilistic nature fundamentally changes how you build and test AI products

### The IPO Framework

| Stage | What Happens |
|-------|-------------|
| **Input** | User provides a prompt (the starting point for everything) |
| **Process** | Model runs prompt through billions of parameters, performing pattern matching at scale |
| **Output** | Text generated token-by-token, each selected based on probability |

### Why LLMs Emerged Now

Three forces converged simultaneously:

1. **Deep Learning Advances** -- The 2017 "Attention Is All You Need" paper introduced the Transformer architecture, enabling parallel text processing and long-range context
2. **Big Data** -- The internet provided humanity's collective written output as training material
3. **Compute Power** -- GPUs from Nvidia, AMD, and Intel enabled the massive parallel processing these models require

### The Four Dimensions of AI Disruption

**Dimension 1: Market** -- "Time to scale has collapsed." Differentiation erodes faster, speed advantages disappear, entry barriers fall, switching accelerates. Real casualties: Chegg (-93%), BuzzFeed (-69%), Shutterstock (-48%).

**Dimension 2: Business** -- "Scale is no longer proportional to headcount." Cursor hit $100M ARR with 20 people. Midjourney hit $200M with 10. The one-person billion-dollar company is becoming possible.

**Dimension 3: Product** -- Discovery becomes the differentiator. The question shifts from "what can we build?" to "what should we build?" Basic features get commoditized; unique value on top is the moat.

**Dimension 4: User** -- "From doing to done." Users no longer want to drive; they want to arrive. Five expectation shifts: creation to generation, manual to automated, generic to personalized, complex to simple, visualization to insights.

### The PM as Orchestrator of Intelligence

**Deterministic vs. Probabilistic:** Traditional software gives the same output every time. AI products are probabilistic -- the same input can produce different outputs. Variability is a feature to shape, not a bug to fix.

**8 LLM Constraints:**
- *Model-intrinsic:* Hallucination, Knowledge Cutoff, Context Limits, Inconsistency, Reasoning Gaps, Safety Risks
- *Operational:* Cost & Latency, Model Drift

**6 Levers of AI PM:** Instructions (how to behave), Knowledge (what to know), Memory (what to remember), Tools (what to do), Guardrails (what to avoid), Evaluation (how to measure quality)

> The PM's role shifts from "what should we build?" to "how should AI behave?"

---

## Module 2: The AI Product Stack

### Why Technical Literacy Matters

As an AI PM, you now own **intelligence feasibility** -- validating whether AI can perform a task well enough. This used to be deferred entirely to engineering. Now PMs can prototype with prompts, making technical decisions part of the Discovery phase.

### Product Risk Framework

AI products carry five types of risk:

| Risk | Question |
|------|----------|
| **Value Risk** | Will users want this? |
| **Usability Risk** | Can users figure it out? |
| **Viability Risk** | Does the business model work? |
| **Intelligence Feasibility** | Can the AI perform well enough? (NEW -- PM owns this) |
| **Production Feasibility** | Can engineering build and scale it? |

### How LLMs Are Built

**Tokenization:** LLMs don't process words -- they process tokens (word fragments). Tokens are the fundamental unit affecting API pricing, context windows, and latency.

**Two Training Phases:**

| Phase | What Happens | Result |
|-------|-------------|--------|
| **Pre-training** | Massive unsupervised learning on internet-scale data | Foundation capabilities (broad but unrefined) |
| **Post-training** | Instruction-following examples + RLHF (Reinforcement Learning from Human Feedback) | Aligned behavior (follows instructions, is helpful/safe) |

**Key PM-relevant concepts:**
- **Context window** -- Maximum input length the model can process (measured in tokens); constrains what knowledge you can provide per query
- **Parameters/weights** -- Billions of learned values encoding the model's knowledge
- **Embeddings** -- Internal representations mapping tokens to vectors, enabling semantic understanding
- **Time-to-first-token** -- Latency metric critical for user experience
- **Throughput** -- Tokens per second; affects perceived responsiveness

### Lever 1: Instructions & System Prompts

The **system prompt** (developer prompt) is your most accessible lever. It defines the AI's identity, rules, tone, constraints, and output format.

**Without a system prompt:** Unpredictable outputs, no brand voice, no guaranteed behavior.
**With a system prompt:** Controlled baseline behavior, reduced variance, consistent persona.

Key components of effective system prompts:
- Persona/role definition
- Behavioral constraints
- Output format requirements
- Tone and style guidelines
- Few-shot examples demonstrating desired behavior

### Lever 2: Knowledge & RAG (Deep Dive)

**The problem:** LLMs have broad training knowledge but lack specific/proprietary organizational knowledge.

**Three approaches to giving AI knowledge:**

| Approach | How It Works | Trade-off |
|----------|-------------|-----------|
| **Prompt Stuffing** | Include knowledge directly in the prompt | Limited by context window |
| **Fine-tuning** | Retrain model with your data | Expensive, inflexible, hard to update |
| **RAG (Retrieval Augmented Generation)** | Retrieve relevant knowledge at query time | Dynamic, cost-effective, traceable |

**RAG is the recommended approach for most products.** More products fail from bad knowledge architecture than from bad models.

#### RAG Ingestion Pipeline

Four steps to make your data AI-ready:

1. **Parsing** -- Convert documents (PDFs, HTML, databases) into processable text
2. **Chunking** -- Break documents into meaningful pieces
3. **Embedding** -- Convert text chunks into vectors (numerical representations)
4. **Indexing** -- Organize embeddings for fast semantic search

#### Chunking Strategies

| Strategy | How It Works | Best For |
|----------|-------------|----------|
| **Fixed-size** | Split at consistent character/token counts | Simple implementation |
| **Semantic** | Group by meaning boundaries | Better quality retrieval |
| **Structural** | Use document structure (headers, sections) | Well-structured docs |
| **Overlapping** | Chunks share content at boundaries | Ideas spanning boundaries |
| **Parent-Child** | Small chunks for retrieval, larger parent for context | Precision + context |

**Key trade-off:** Smaller chunks = more precision, less context. Larger chunks = more context, less precision.

#### RAG Failure Modes

**Retrieval failures:**
- Missing context -- knowledge exists but isn't retrieved
- Incomplete context -- relevant info split across chunks
- Irrelevant context -- wrong information retrieved, wastes tokens

**Generation failures:**
- Hallucination -- model invents info not in retrieved context (most dangerous)
- Refusal -- model won't answer when it should
- Inconsistency -- model contradicts retrieved context

**System-level failures:**
- Latency problems, permission/access leakage, cost explosion

#### RAG Evaluation (Two Levels)

| Level | Metrics | Purpose |
|-------|---------|---------|
| **Component-level** | Retrieval quality, faithfulness, relevance | Diagnose WHERE things break |
| **End-to-end** | Correctness, completeness, hallucination rate, user satisfaction | Measure WHETHER the system works |

Both levels are needed. Component metrics without end-to-end metrics miss the user's experience. End-to-end metrics without component metrics make debugging impossible.

---

## Module 3: Building LLM-Powered Products

### LLM Advantages Over Traditional AI

1. **Ease of integration** -- Pre-trained models, low barrier to prototype
2. **Generalizability** -- One model, many tasks across domains
3. **Cost-effective scaling** -- Automate complex tasks, distribute expertise
4. **Reduced need for specialists** -- PMs can prototype without ML engineers

### The Four D Method

The structured methodology for building AI products:

| Phase | Goal | Key Question |
|-------|------|-------------|
| **Discovery** | De-risk value | Is this the right problem? Does it need AI? |
| **Design** | De-risk usability | How should the experience look and feel? |
| **Develop** | De-risk feasibility | Can we build it? How do we optimize quality? |
| **Deploy** | De-risk business | How do we launch, scale, and monitor? |

### Running Case Study: Shopify AutoWrite

Used throughout the course to illustrate the 4D method:
- **Context:** Shopify organized into Core, Merchant Services, and Shop groups
- **Problem:** Merchants struggle to write product descriptions -- a friction point in onboarding that impacts activation and conversions
- **Solution:** AI-powered product description generation
- **Why it's a good AI problem:** Text generation from limited input is an LLM-native task; early in user journey (affects activation); high severity (affects conversions)

---

## Module 4: Discovery Phase

### Step 1: UX Mapping (5-Step Process)

1. **Pick the persona** -- Start with the highest-value user
2. **Break the journey into 3-5 stages** -- e.g., "Start my store," "Run my store," "Grow my store"
3. **List activities at each stage** -- What does the user actually do?
4. **Identify pain points** -- Where does friction live? Overlay quantitative data (NPS, support tickets)
5. **Prioritize** -- Use structured framework or team voting

### Step 2: Pain Point Evaluation (5-Question Framework)

| Question | What It Measures |
|----------|-----------------|
| **Magnitude** | How many users are affected? |
| **Frequency** | How often does this pain occur? |
| **Severity** | How intense is the emotional/practical impact? |
| **Competition** | Who else is solving this? |
| **Contrast** | How different would our solution be? |

### Step 3: Ideation (Diverge-Converge Pattern)

**Diverge:** Generate quantity over quality. No censoring, no "that won't work." Capture every idea.

**Converge:** Apply critical thinking with two criteria:
- **Impact** -- Business and user impact (scored 1-10)
- **Technical Feasibility** -- LLM capabilities, data needs, accuracy requirements, volume estimates (scored 1-10)

### Five AI-Suitable Pain Point Patterns

1. **Translation** -- Format conversion (e.g., spec sheet to description)
2. **Scaling** -- Where human processing breaks at volume
3. **Consistency** -- Where human variance degrades quality
4. **Expertise** -- Where expert bottlenecks slow everything down
5. **Combination** -- Compounds of the above

### Step 4: The AI PRD

The AI PRD extends a traditional PRD with AI-specific sections:

- Business context and goals
- Problem statement and success metrics
- AI solution approach and lever configuration
- Constraints and risk management
- Quality evaluation methods and failure modes
- Fallback strategies for when AI fails

---

## Module 5: Design Phase

### Design Means Two Things in AI

You're designing two things simultaneously:
1. **The container** -- User experience (UI, flows, interactions)
2. **The brain** -- Intelligence behavior (prompts, constraints, knowledge)

### The Overton Window for AI

Define what your AI *should* do vs. what it *can* do. Just because the LLM can generate anything doesn't mean it should. Constrain the solution space deliberately.

### Three P Framework

| Principle | Question |
|-----------|----------|
| **Prioritization** | Which AI features matter most? |
| **Placement** | Where in the UX does AI appear? |
| **Prominence** | How visible/dominant is the AI interaction? |

### Golden Rules of AI UX

- Never force users to accept AI output as final truth
- Always offer control and ability to edit
- Design for wait/latency -- show status ("reading documents," "analyzing data")
- Show explainability -- why did the AI produce this? Confidence indicators.

### Design for Error

AI will be wrong some percentage of the time. Your design must account for this:
- Human review loops (Approve / Suggest Edits / Regenerate / Manual Fallback)
- RLHF signals from edits (user corrections improve the system)
- Clear escalation paths when AI fails

### Data Hierarchy Model

| Data Type | Scope | Where It Goes |
|-----------|-------|---------------|
| **Catalog-wide** | Brand voice, audience, style | System prompt |
| **Per-product** | Individual item details | User prompt |
| **User-configurable** | Tone preferences, format settings | Parameter overrides |

### Prompt Anatomy (7 Components)

1. **Voice & Style** -- Brand DNA (fixed)
2. **Opening** -- How the output leads
3. **Feature Highlights** -- What to emphasize
4. **Sensory/Contextual** -- Reduce returns through visualization
5. **Format** -- Structure, word count, style
6. **Constraints** -- Anti-hallucination rules
7. **Available Information** -- Variables to inject

---

## Module 6: Develop Phase

### Start Simple, Escalate Deliberately

| Technique | When to Use | Complexity |
|-----------|-------------|------------|
| **Prompt Engineering** | Always start here (prompt as MVP) | Low |
| **RAG** | When model needs knowledge beyond training data | Medium |
| **Fine-tuning** | When behavior needs to be deeply customized | High |

### Prompt Engineering Techniques

Core strategies for optimizing LLM output quality:
- Clear role and directive definition
- Explicit constraints (what to avoid, word limits, format)
- Few-shot examples showing desired behavior
- Chain-of-thought prompting for complex reasoning
- Temperature control (lower = more focused/consistent, higher = more creative/varied)

### The Iron Triangle of AI

**Cost x Speed x Quality** -- You can optimize for two, but the third will suffer. This is a product decision, not just an engineering decision.

- Want cheap and fast? Quality drops.
- Want high quality and fast? Cost increases.
- Want high quality and cheap? Latency increases.

### Evals as QA for AI

Traditional software has unit tests. AI products have **evals** -- systematic evaluation frameworks for probabilistic systems.

**Why evals are different from tests:**
- Same input does not guarantee same output
- Need evaluation *ranges* and quality *thresholds*, not pass/fail
- Must test across many examples, not just one

**Two Types of Evaluation:**

| Type | How It Works |
|------|-------------|
| **Graders** | Assign labels (pass/fail) -- e.g., "Is every claim supported by the source data?" |
| **Scorers** | Assign numeric values (1-5 scale) -- e.g., "Rate tone consistency from 1-5" |

### LLM-as-Judge Pattern

Use a stronger model (e.g., GPT-5) to evaluate outputs from the model you're using (e.g., GPT-4.1). Smaller models generate; larger models evaluate.

### Eval Categories

| Eval | What It Checks |
|------|---------------|
| **Factuality** | Is every claim supported by input data? |
| **Hallucination** | Are features described that don't exist in the source? |
| **Tone Match** | Does output match the brand voice? (1-5 scale) |
| **Completeness** | Are all required attributes mentioned? |
| **SEO Readiness** | Are keywords naturally integrated? |

### The Prompt Refinement Loop

1. Generate outputs with your chosen model
2. Evaluate with a stronger model (or human reviewers)
3. Analyze failures -- **error analysis is the most important step**
4. Update prompts based on failure patterns
5. Re-evaluate and measure improvement
6. Repeat

**Real example from the course:** Initial prompt scored 34% on factuality. Error analysis revealed the prompt asked to "focus on silhouette" but the spec sheet had no silhouette data, causing hallucination. Adding "do not invent or infer any features" improved factuality to 71% -- 2x improvement from one prompt change.

---

## Module 7: Deploy Phase

### Three Levels of AI System Complexity

| Level | What It Is | Example |
|-------|-----------|---------|
| **Assistant** | Single-step: one input, one output | Shopify AutoWrite (product name in, description out) |
| **Agent** | Multi-step with autonomy and self-correction | Research agent that searches, synthesizes, fact-checks, and produces a report |
| **Orchestration** | System of systems coordinating multiple AI components | Customer service triage routing to specialized agents |

**Key distinction:** "An agent can reason about what needs to happen next." Assistants execute; agents plan and adapt.

### Three Orchestration Patterns

| Pattern | How It Works | Best For |
|---------|-------------|----------|
| **Handoffs** | Sequential relay -- each component passes to the next | Clear linear workflows |
| **Nested Calls** | Manager delegates to multiple systems in parallel | Gathering info from multiple sources |
| **Manager Role** | Central agent strategically coordinates specialists | Complex tasks requiring dynamic strategy |

### Four Pillars of Deploy

**1. Readiness**
- Technical checklist (API scaling, rate limits)
- Support and legal sign-off
- Kill switch criteria defined

**2. Rollout Strategy**

| Strategy | Risk Level | When to Use |
|----------|-----------|-------------|
| **Pilot** | Low | High trust needed, low volume; binding unknowns |
| **Staged** | Medium | 10% --> 50% --> 100%; control blast radius |
| **Full Release** | High | Only with rigorous evals and rollback tools |

**3. Success Definition**
- **Business metrics:** Adoption, retention, conversion
- **AI metrics:** Accuracy, hallucination rate, latency, reliability
- You need both. Business metrics without AI metrics hide quality problems. AI metrics without business metrics miss whether users care.

**4. Monitoring & Feedback**
- Thumbs up/down for dataset generation
- Automated alerts (latency spikes, error rate thresholds)
- Assign an owner to read negative feedback
- Monthly prompt reviews and eval set updates

### Production Safety

- **Red teaming** -- Try to break the model before the internet does
- **Take-down protocol** -- Procedure for rogue AI behavior
- **Kill switch criteria** -- e.g., "If hallucination rate hits 10%, rollback automatically"
- **Cascading failure planning** -- Multi-agent systems can have chain-reaction failures

### Four Critical Production Considerations for Multi-Agent Systems

1. **Error conditions** -- Cascading failures need fallback mechanisms
2. **Outage scenarios** -- Plan for degraded operation (slow/unavailable agents)
3. **Abuse vectors** -- Prompt injection across agents, unauthorized access
4. **Data collection & monitoring** -- TPM/RPM tracking, interaction data, real-time performance

---

## Module 8: Agentic AI

### What is an AI Agent?

A system designed to autonomously perceive its environment, make decisions, and take actions to achieve specific goals. Operates independently within defined parameters.

> "While conventional AI might tell you what to do, an AI agent can actually do it, observe results, and refine its approach over time."

### Assistants vs. Agents

| Dimension | Assistant | Agent |
|-----------|----------|-------|
| **Steps** | Single step | Multi-step |
| **Autonomy** | Executes what you ask | Plans, decides, adapts |
| **Error handling** | Returns output as-is | Self-corrects and retries |
| **Scope** | One focused task | Complex workflows |
| **Risk** | Lower (bounded output) | Higher (autonomous action) |

### When to Use Agents vs. Assistants

- **Use assistants** for single focused tasks: generating content, answering questions, classifying input
- **Use agents** for workflows requiring multiple steps with built-in reasoning and self-correction
- **Use orchestration** when no single agent can manage the full complexity

### Agent Implementation Challenges

- Defining clear boundaries for autonomous action
- Building reliable self-correction mechanisms
- Managing the increased risk surface (agents can take real actions)
- Monitoring and observability across multi-step workflows
- Cost management (agents use more tokens through reasoning chains)

---

## The Capstone: Putting It All Together

The capstone project applies all four D phases to a real problem:

| Phase | Key Deliverable |
|-------|----------------|
| **Discovery** | Validated problem statement + AI opportunity statement + prioritized pain points |
| **Design** | Target state workflow + wireframes + master prompt V1 + quality rubric |
| **Develop** | Model selection + evaluation set + tested/iterated prompts + error analysis |
| **Deploy** | Readiness checklist + rollout strategy + metrics dashboard + monitoring plan |

### Five AI-Suitable Pain Point Patterns (Capstone Selection Guide)

1. **Translation pattern** -- Format conversion
2. **Scaling pattern** -- Human processing breaks at volume
3. **Consistency pattern** -- Human variance in outputs
4. **Expertise pattern** -- Expert bottlenecks
5. **Combination patterns** -- Compounds of the above

**Best projects target:** High-frequency + high-severity pain points (the "Goldilocks zone" of the prioritization matrix).

---

## Quick Reference: Key Takeaways

1. **LLMs are prediction engines**, not knowledge bases -- they predict probable next tokens, not truth
2. **Four dimensions of disruption**: Market (scale collapsed), Business (tiny teams, huge revenue), Product (discovery > delivery), User (doing --> done)
3. **AI doesn't replace PMs** -- it amplifies your impact and expands what's possible
4. **PMs now own intelligence feasibility** -- validating whether AI can perform well enough is a PM responsibility, not just engineering's
5. **Probabilistic =/= broken** -- variability is a feature to shape, not a bug to fix
6. **8 constraints to manage**: hallucination, knowledge cutoff, context limits, inconsistency, reasoning gaps, safety, cost/latency, model drift
7. **6 levers to control**: instructions, knowledge, memory, tools, guardrails, evaluation
8. **RAG is the knowledge architecture of choice** -- dynamic, cost-effective, traceable; more products fail from bad knowledge architecture than bad models
9. **The Four D Method**: Discovery (de-risk value) --> Design (de-risk usability) --> Develop (de-risk feasibility) --> Deploy (de-risk business)
10. **Start simple**: Prompt engineering first, RAG if needed, fine-tuning as last resort
11. **Evals are QA for AI** -- systematic evaluation frameworks replace traditional pass/fail testing
12. **The Iron Triangle**: Cost x Speed x Quality -- pick two
13. **Design for error** -- AI will be wrong; build human review loops and fallback paths
14. **Three system levels**: Assistant (single-step) --> Agent (multi-step + reasoning) --> Orchestration (system of systems)
15. **Deploy is a strategy, not an event** -- pilot/staged/full rollout, monitoring, kill switches, and continuous improvement
