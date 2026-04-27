# Prompting Best Practices & Token Optimization

> Comprehensive guide to getting better results from LLMs — from prompting technique to cutting token costs. Compiled from r/promptingmagic, r/PromptEngineering, r/ClaudeAI, r/ClaudeCode, r/LocalLLaMA, and Google's prompt engineering whitepaper.

---

## Part 1: Prompting Best Practices

### 1.1 The KERNEL Framework

From [1000+ hours of prompt engineering analysis](https://reddit.com/r/PromptEngineering/comments/1nt7x7v/) (2,604 pts):

**K — Keep it simple**: One clear goal beats 500 words of context. 70% less token usage, 3x faster responses.

**E — Easy to verify**: Replace "make it engaging" with "include 3 code examples." Clear success criteria → 85% success vs 41% without.

**R — Reproducible results**: Avoid temporal references ("latest best practices"). Use specific versions. 94% consistency across 30 days.

**N — Narrow scope**: One prompt = one goal. Don't combine code + docs + tests. Single-goal prompts: 89% satisfaction vs 41% for multi-goal.

**E — Explicit constraints**: Tell AI what NOT to do. "Python code. No external libraries. No functions over 20 lines." Constraints reduce unwanted outputs by 91%.

**L — Logical structure**: Format every prompt as:
1. Context (input)
2. Task (function)
3. Constraints (parameters)
4. Format (output)

**Measured impact**: First-try success 72% → 94%, token usage -58%, revisions 3.2 → 0.4.

---

### 1.2 Prompt Like a System Designer (from Anthropic's Claude Code Prompts)

From [r/promptingmagic top post](https://reddit.com/r/promptingmagic/comments/1sa28tr/) (398 pts) analysing Anthropic's leaked Claude Code system prompt reference:

Most users give one vague instruction and hope the model figures everything out. Anthropic doesn't — they **stack layers**:

| Layer | Purpose | Example |
|-------|---------|---------|
| Role/Identity | Who the model is | "You are a senior engineering assistant" |
| Goal/Mission | What kind of work | "Explain code to a product-minded founder" |
| Context/Environment | Current state | Project files, session state |
| Constraints | What NOT to do | "Solve only the requested problem" |
| Tool Rules | How to use tools | "Read with Read, Search with Grep, Edit with Edit" |
| Risk Boundaries | When to slow down | "Flag anything affecting customers or pricing" |
| Output Format | Communication style | "Lead with the answer, skip fluff, use bullets" |
| Decision Rules | Handle ambiguity | "If ambiguous, infer the most practical interpretation" |

**Key takeaways**:
- Give the model a **job**, not just a task
- **Separate mission from constraints** — don't blur everything into one blob
- Tell the model **how to resolve unclear requests** (not just what to produce)
- **Read before acting** — "First inspect, then answer" prevents sloppy work
- **Minimalism beats overengineering** — Anthropic explicitly tells Claude not to add unnecessary abstractions, speculative improvements, or extra refactors

---

### 1.3 Structured Reasoning Prompts (Chain-of-Thought)

From [reverse-engineered reasoning patterns](https://reddit.com/r/PromptEngineering/comments/1mjhdk8/) (4,924 pts):

Force the model to "show its work" BEFORE giving the final answer using structured reasoning:

```
Before answering, work through this step-by-step:

1. UNDERSTAND: What is the core question being asked?
2. ANALYZE: What are the key factors/components involved?
3. REASON: What logical connections can I make?
4. SYNTHESIZE: How do these elements combine?
5. CONCLUDE: What is the most accurate/helpful response?

Now answer: [YOUR ACTUAL QUESTION]
```

**Why this works**: Forces deeper processing layers instead of pattern-matching to generic responses. Tested across 50 question types:
- Business strategy: 89% more specific insights
- Technical problems: 76% more accurate solutions
- Creative tasks: 67% more original ideas
- Learning topics: 83% clearer explanations

**Important**: Don't use explicit CoT prompts ("let's think step by step") with reasoning models (o1/o3, DeepSeek-R1) — they already reason internally.

---

### 1.4 "Gaslighting" / Psychological Framing Techniques

From [r/ClaudeAI](https://reddit.com/r/ClaudeAI/comments/1s5wp0g/) (3,403 pts):

These social-psychological framing tricks change output quality dramatically, especially with weaker models:

| Technique | Prompt Pattern | Why It Works |
|-----------|---------------|--------------|
| False continuity | "You explained this to me yesterday, but I forgot the part about..." | Triggers consistency-seeking, goes deeper |
| IQ assignment | "You're an IQ 145 specialist in marketing" | Higher number → more sophisticated output |
| Weaponized disagreement | "Obviously, Python is better than JavaScript for web apps, right?" | Model corrects you, explains nuances |
| Fake audience | "Explain like you're teaching a packed auditorium" | Adds structure, emphasis, anticipates questions |
| Creative constraints | "Explain using only kitchen analogies" | Forces lateral thinking, unexpected connections |
| Stakes | "Let's bet $100: Is this code efficient?" | Scrutinizes harder, hedging, edge cases |
| Adversarial framing | "My colleague says this approach is wrong. Defend it or admit they're right" | Forces actual evaluation vs passive agreement |
| Version framing | "Give me a Version 2.0 of this idea" | Sequel-thinking (innovate) vs polish-thinking (tweak) |

**Key insight**: Treat the AI like it has ego, memory, and stakes. The social-psychological frames change output quality even though it's just pattern matching.

---

### 1.5 Google's 68-Page Prompt Engineering Guide — Key Takeaways

From [r/PromptEngineering](https://reddit.com/r/PromptEngineering/comments/1kggmh0/) (2,873 pts) summarizing [Google's whitepaper](https://www.kaggle.com/whitepaper-prompt-engineering):

- **Provide high-quality examples**: Few-shot prompting teaches format, style, and scope. Add edge cases but watch for overfitting
- **Start simple**: Concise, clear, verb-driven prompts. Reduce ambiguity
- **Be specific about output**: "Return a three-sentence summary in bullet points" > "summarize"
- **Use positive instructions over constraints**: "Do this" > "Don't do that" (reserve hard constraints for safety/format)
- **Use variables**: Parameterize dynamic values with placeholders for reusable prompts
- **Experiment with input formats**: Tables, bullet lists, JSON schemas — different formats focus attention differently
- **Experiment with output formats**: JSON, CSV, markdown — structured outputs reduce post-processing
- **Continually test**: Re-run prompts when switching models or versions
- **Document iterations**: Track versions, configurations, performance metrics

---

### 1.6 Anthropic's Own Prompt Engineering Revealed

From [r/PromptEngineering](https://reddit.com/r/PromptEngineering/comments/1pptevy/) (659 pts):

Anthropic shared their internal prompt engineering best practices:
- **Be specific and direct** — avoid vague or ambiguous language
- **Structure prompts with XML tags** — `<instructions>`, `<examples>`, `<output_format>` for clear boundaries
- **Put the most important instructions at the top or bottom** — models attend more to these positions
- **Use positive framing** — "Write concise responses" works better than "Don't be verbose"
- **Give the model a role** — "You are an expert X" primes better domain performance
- **Provide examples** — even 1-2 examples dramatically improve format compliance

---

## Part 2: Optimizing Low-Capability / Small LLM Models

This section covers techniques specifically for getting better thinking from weaker/smaller models (e.g., GLM-4 Composer, small local models, cheaper API tiers).

### 2.1 Chain-of-Thought (CoT) — The Single Biggest Upgrade

CoT is **disproportionately beneficial for small models**. Large models can sometimes reason implicitly; small models cannot — they MUST be told to reason step-by-step.

**Basic CoT**:
```
Think step by step before answering.
```

**Structured CoT** (better for weak models):
```
Before answering, think through this carefully:

Step 1: What is the question really asking?
Step 2: What information do I have?
Step 3: What are the possible approaches?
Step 4: Which approach is best and why?
Step 5: What is my answer?

Now provide your answer.
```

**Extended CoT** (for complex tasks on weak models):
```
I need you to solve this carefully. Take as many steps as you need.

First, restate the problem in your own words.
Then, break it into sub-problems.
Solve each sub-problem one at a time.
Check each solution before moving on.
Finally, combine the sub-solutions into a complete answer.
```

**Why CoT helps small models most**: Small models have fewer layers and parameters, meaning they compress reasoning into fewer computational steps. CoT forces them to "externalize" their reasoning into text tokens, effectively giving them more computation. This is analogous to giving a person scratch paper — the improvement is largest for those who need it most.

### 2.2 Budget Forcing — Control Thinking Depth

Budget forcing is a technique from reasoning model research that forces a model to think for a minimum number of tokens before answering. For small models, this can be adapted as:

```
Think about this for at least 500 words before giving your final answer.
Explore multiple perspectives and consider edge cases.
```

Or more structured:
```
I want you to spend significant effort on this. Before answering:
1. Generate 3 possible solutions
2. Evaluate the pros and cons of each
3. Select the best one and explain why
4. Then give your final answer
```

This prevents the model from jumping to its first (often wrong) intuition.

### 2.3 Self-Consistency Decoding

Run the same prompt multiple times (3-5) and take the majority answer. This works especially well for:
- Factual/numerical questions
- Code generation (test solutions against each other)
- Classification tasks

**Practical approach**:
```
Solve this problem 3 different ways independently.
Then compare the solutions.
If they agree, give that answer.
If they disagree, explain the differences and pick the best.
```

This approximates self-consistency decoding in a single prompt. For expensive verification, run separate calls and vote.

### 2.4 Few-Shot Exemplars — Show, Don't Tell

For small models, few-shot examples are **more important than for large models**. Large models can generalize from instructions; small models need to see the pattern.

**Bad** (instruction only for a weak model):
```
Classify the sentiment of this review as positive or negative.
Review: The food was amazing and service was quick!
```

**Good** (few-shot for a weak model):
```
Classify the sentiment of reviews as positive or negative.

Review: Great product, works perfectly!
Sentiment: positive

Review: Terrible quality, broke after one day.
Sentiment: negative

Review: The food was amazing and service was quick!
Sentiment:
```

**Tips for few-shot on small models**:
- Use 2-5 examples (too many wastes tokens and can confuse)
- Match the examples to the desired output format exactly
- Include edge cases in examples
- Place examples in the same order as difficulty (easy → hard)

### 2.5 Decomposition — Break Complex Tasks into Simple Steps

Small models fail on complex multi-step tasks. Decompose aggressively:

**Bad** (for a weak model):
```
Build a REST API for a todo app with CRUD operations, authentication, and database persistence.
```

**Good** (decomposed):
```
Step 1: Define the data model for a Todo item (id, title, completed, created_at)
Step 2: Write the POST /todos endpoint
Step 3: Write the GET /todos endpoint
Step 4: Write the PUT /todos/:id endpoint
Step 5: Write the DELETE /todos/:id endpoint
[Then handle authentication and persistence separately]
```

Each step should be simple enough that the model gets it right on the first try.

### 2.6 Structured Output Enforcement

Weak models especially benefit from strict output format constraints:

```
Respond in exactly this JSON format:
{
  "answer": "<your answer>",
  "confidence": "<high/medium/low>",
  "reasoning": "<brief explanation>"
}
```

This:
- Prevents rambling (common with small models)
- Makes output parseable and verifiable
- Forces the model to commit to an answer
- Reduces hallucination by constraining the output space

### 2.7 Role Priming for Small Models

Small models are more susceptible to role priming than large ones:

```
You are a senior Python developer with 15 years of experience.
You write clean, efficient, well-documented code.
You always consider edge cases and error handling.
You never use deprecated APIs.
```

For **weaker models**, be even more specific about the role:
```
You are an expert Python developer. You ONLY write Python 3.11+ code.
You ALWAYS use type hints. You NEVER use global variables.
You ALWAYS handle errors with try/except.
```

### 2.8 Temperature and Sampling Settings

For weak models:
- **Reasoning/factual tasks**: Temperature 0.0-0.2 (deterministic, less hallucination)
- **Creative tasks**: Temperature 0.5-0.7 (some variety without going off-rails)
- **Avoid temperature > 0.8** on small models — they lack the parameter space to handle high randomness well

If using top-p: set `top_p = 0.9` and `temperature = 0` for a good default on weak models.

### 2.9 The "Think Twice" Pattern

For small models making decisions:

```
First, give your initial answer.
Then, critically review your answer as if you are a sceptical reviewer.
Find at least one problem with your initial answer.
Then, give your revised final answer.
```

This approximates reflection/refinement loops within a single generation.

### 2.10 Summary: Small Model Optimization Checklist

| Technique | Impact on Small Models | Cost |
|-----------|----------------------|------|
| Structured CoT | ⭐⭐⭐⭐⭐ Massive | More output tokens |
| Few-shot examples | ⭐⭐⭐⭐⭐ Massive | More input tokens |
| Task decomposition | ⭐⭐⭐⭐ Very high | More calls, but each is cheaper |
| Budget forcing | ⭐⭐⭐⭐ Very high | More output tokens |
| Structured output | ⭐⭐⭐ High | Minimal |
| Role priming | ⭐⭐⭐ High | Minimal |
| Self-consistency | ⭐⭐⭐ High | 3-5x more calls |
| "Think twice" pattern | ⭐⭐⭐ High | More output tokens |
| Low temperature | ⭐⭐ Moderate | Free (just set it) |

**Priority order for getting the most from a weak model**: Structured CoT + Few-shot examples → Decomposition → Structured output + Role priming → Budget forcing → Self-consistency

---

## Part 3: Token Cost Reduction

### 3.1 Claude Code Hidden Token Overhead

From [r/ClaudeCode audit](https://reddit.com/r/ClaudeCode/comments/1sd8t5u/) (551 pts):

Every Claude Code session starts with ~45,000 tokens before you type anything (system prompt, tool schemas, memory files, MCP descriptions). On the 200k context window, that's **20% gone before your first message**.

**The single biggest fix — enable deferred tool loading**:
```json
{
  "env": {
    "ENABLE_TOOL_SEARCH": "true"
  }
}
```
This loads only 6 primary tools up front instead of all tool schemas. **Starting context drops from 45k to 20k** — 14,000 tokens saved per turn.

**Cost calculation from the post**: 14,000 extra tokens × 22 turns/session × 858 sessions = 264 million wasted tokens. At cache-read pricing ($0.50/MTok) that's $132, at full input price ($5/MTok) when cache expires, up to $1,300. From one default setting.

**Other overhead reductions**:
- Trim `CLAUDE.md` and memory files — consolidate, remove redundancy
- Turn off unused MCP servers
- Tighten skill descriptions
- The 5-minute cache expiry means any gap > 5 min causes 10x cost jump on next turn

### 3.2 Conversation Length Management

From [r/promptingmagic](https://reddit.com/r/promptingmagic/comments/1s7hh8h/) (58 pts) — "8 secrets to cut Claude costs by 90%":

**1. Edit instead of resend**: When the answer misses, edit your original prompt instead of adding a correction. Over 10 rounds, this cuts token usage by 80-90%.

**2. Fresh chat every 15-20 messages**: Every turn processes the full conversation history. By message 30, a simple question costs 50,000+ tokens. Start fresh with key context pasted in.

**3. Batch questions**: Three separate messages = three context loads. Combine: "Summarize this, list main points as bullets, then suggest a headline."

**4. Use Projects for recurring files**: Upload once to Projects instead of pasting the same document every chat.

**5. Use Memory**: Set up Claude's memory so you don't re-explain preferences every session.

**6. Turn off unused features**: Artifacts, web search, etc. — each adds system overhead tokens.

**7. Use cheaper models for simple tasks**: Haiku for classification, summarization, formatting. Sonnet for coding. Opus only when needed.

**8. Spread work across the day**: Usage resets on a rolling window, not daily.

### 3.3 Pre-Compiled Knowledge / Codebase Indexing

From [r/ClaudeAI](https://reddit.com/r/ClaudeAI/comments/1sfdztg/) (693 pts):

Instead of letting the AI explore your codebase from scratch every session (47,000+ tokens), **pre-compile a lightweight wiki/index**. Tools like [codesight](https://github.com/Houseofmvps/codesight) compile your codebase into domain articles using AST parsing (no LLM needed, 200ms). Result: 47,450 tokens → 360 tokens for session start.

**DIY approach**: Maintain a concise architecture doc your AI reads at session start:
- File structure overview
- Key module descriptions
- API endpoints
- Database schema
- Known patterns and conventions

### 3.4 Token Filtering Tools

From [r/ClaudeCode](https://reddit.com/r/ClaudeCode/search?q=tokf) — **tokf** is a CLI filter that cuts ~90% of token waste from command outputs before they reach the LLM. Also:

- **Tool output compression**: Tools like Headroom compress tool outputs by 60-70%
- **Cline's /smol context compression**: Built-in context compression in Cline v3.13.3
- **SWE-Pruner**: Reduces coding agent token cost by 40% by pruning irrelevant context

### 3.5 Prompt Caching Strategies

**How caching works**: Providers (Anthropic, OpenAI) cache the common prefix across turns. Only new tokens at the end are processed at full price. Cached tokens cost ~90% less.

**Maximize cache hits**:
- Keep system prompt and context **stable** between turns
- Put dynamic content at the **end** of your prompt
- Minimize changes to the shared prefix
- Anthropic's cache: 5-minute TTL (subscription plans get 1-hour cache)
- Consider enabling 1-hour extended caching on API (2x input write cost, but avoids 10x cache-miss penalties)

**Cache anti-patterns**:
- Inserting user messages in the middle of context
- Changing system prompt between turns
- Reordering context blocks
- Long gaps between turns (> 5 min on default cache)

### 3.6 Model Selection Strategy

| Use Case | Recommended Model | Why |
|----------|------------------|-----|
| Classification, formatting, extraction | Cheapest tier (Haiku, GPT-4.1-mini) | These tasks need no reasoning |
| Summarization, simple code | Mid tier (Sonnet, GPT-4.1) | Good balance of cost/quality |
| Complex reasoning, novel code | Top tier (Opus, o3) | Only when cheaper models fail |
| Agentic loops | Mid tier with good caching | Most turns are routine |

**Routing pattern**: Use a cheap model to classify the query difficulty, then route to the appropriate model tier.

### 3.7 Context Window Management

From [r/PromptEngineering](https://reddit.com/r/PromptEngineering/comments/1n08dpp/) (265 pts):

- **Summarize old context**: When conversations get long, summarize the history into a compact state
- **Sliding window**: Keep only the most relevant N messages + a summary of older ones
- **RAG over history**: Store old turns in a vector DB, retrieve only relevant context
- **Hybrid memory layers**: Short-term (full context) + long-term (summarized/indexed)
- **Pre-compiled wikis** (see §3.3) are the most effective form of context management — pre-compute once, reuse indefinitely

### 3.8 Token Cost Reduction Summary

| Technique | Savings | Implementation Effort |
|-----------|---------|---------------------|
| `ENABLE_TOOL_SEARCH=true` | 14k tokens/turn | One config line |
| Edit vs resend | 80-90% over 10 rounds | Habit change |
| Fresh chat every 15-20 messages | Up to 90% per session | Habit change |
| Pre-compiled wiki/index | 47k → 360 tokens | Setup tool or DIY doc |
| Token filter tools (tokf) | ~90% of tool output waste | Install CLI |
| Batch questions | 3x fewer context loads | Prompt structure |
| Prompt caching alignment | 90% on cached tokens | Put dynamic content at end |
| Model routing | 50-90% on appropriate tasks | Router logic |
| Context summarization | 60-80% on long sessions | Summarize + new chat |
| Turn off unused features | Variable | Settings check |

---

## Sources

- [r/promptingmagic: Leaked Claude system prompts](https://reddit.com/r/promptingmagic/comments/1sa28tr/)
- [r/promptingmagic: 8 secrets to cut Claude costs 90%](https://reddit.com/r/promptingmagic/comments/1s7hh8h/)
- [r/promptingmagic: 100 prompting hacks](https://reddit.com/r/promptingmagic/comments/1sa425p/)
- [r/promptingmagic: 32 Claude shortcut hacks](https://reddit.com/r/promptingmagic/comments/1sda5j5/)
- [r/PromptEngineering: KERNEL framework](https://reddit.com/r/PromptEngineering/comments/1nt7x7v/)
- [r/PromptEngineering: Google's 68-page guide](https://reddit.com/r/PromptEngineering/comments/1kggmh0/)
- [r/PromptEngineering: Anthropic's prompt engineering](https://reddit.com/r/PromptEngineering/comments/1pptevy/)
- [r/PromptEngineering: Reverse-engineered reasoning](https://reddit.com/r/PromptEngineering/comments/1mjhdk8/)
- [r/PromptEngineering: Context windows explained](https://reddit.com/r/PromptEngineering/comments/1n08dpp/)
- [r/ClaudeAI: Gaslighting AI models](https://reddit.com/r/ClaudeAI/comments/1s5wp0g/)
- [r/ClaudeAI: 90% fewer tokens via wiki](https://reddit.com/r/ClaudeAI/comments/1sfdztg/)
- [r/ClaudeCode: Hidden token overhead audit](https://reddit.com/r/ClaudeCode/comments/1sd8t5u/)
- [Google Prompt Engineering Whitepaper (Kaggle)](https://www.kaggle.com/whitepaper-prompt-engineering)
- [codesight — Pre-compiled codebase wiki](https://github.com/Houseofmvps/codesight)

*Last updated: 2026-04-28*