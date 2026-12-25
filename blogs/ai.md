# How AI works

**LLM (large language model):** The AI model itself, such as GPT, Claude, or Gemini. It takes input, does logical reasoning, and produces output. It is the brain.

- It remembers nothing between calls, including your conversation. It knows only its weights (what it learned in training) and the current input
- It can write, summarize, explain, and review text and code, work through problems, and follow instructions
- It is non-deterministic: the same input may not give the same response

**Agent:** Software between the user and the LLM. The LLM does the thinking; the agent does the orchestration between the end user and the LLM.

- Stores the conversation history and gives it to the LLM on each call, along with descriptions of the available tools
- Runs the tools the LLM recommends: read and edit files, search, fetch webpages, run terminal commands, delegate to subagents, and more
- Loops: call the LLM, run tools, send back results, repeat until done. One user message can cause many paid LLM calls
- Is usually ordinary, predictable code with no intelligence of its own

**LLM call:** One round trip to the model: the agent sends input, the LLM returns output.

**Session:** A conversation, chat, or thread. The agent keeps its history, not the LLM. (Some provider APIs can store it, but still feed it to the LLM as input.)

**Context:** Everything the LLM can see on a call.

**Context window:** The most tokens a model can handle in one call, counting input, reasoning, and output. Output also has its own smaller limit.

**Token:** a chunk of text, about ¾ of an English word on average. It varies by model. API users pay per token on each LLM call; subscriptions usually turn token use into usage limits.

- Example (illustrative): "Tokenization is unbelievably useful!" → `["Token", "ization", " is", " unbel", "iev", "ably", " useful", "!"]`
- **Input tokens** (billed at the input rate): everything the agent sends the LLM on a call. This often includes:
  - The agent's system prompt, descriptions of available tools, custom instructions, and saved "memories"
  - The whole conversation so far, attached files, images, pasted text, tool results, and your new message
- **Output tokens** (billed at the output rate): everything the LLM generates
  - Reasoning tokens: used while the LLM reasons. Usually not returned in full, though a summary may be
  - Regular output tokens: the response you receive, including any tool calls
- **Cost of one LLM call** = (input tokens × input price) + (output tokens × output price). With caching, parts of the input have different prices
- **Cost of one request** = the total of every LLM call it took to finish

**Prompt caching:** A discount on input that begins exactly the same way as recently processed input.

- Cached input usually costs a small fraction of the normal price. Some providers charge extra to write to the cache, and cached entries expire
- Changing something early in the input (tools, system prompt, model) means nothing after it matches the cache

**Compaction:** The agent has an LLM summarize older history to free up room in the context window. You can tell it what to keep.

- Needed when a session's growing input nears the context window

**Tool:** An action an agent can take, like searching the web, reading a file, or running code.

- The caller can pass the LLM a list of tools. The LLM can only recommend which to run and with what input; it runs nothing itself
- The orchestrator (usually an agent, or the end user) decides whether to run them and passes back any results. Provider built-in tools are run by the provider

**Tool call:** an agent's execution of a tool

**MCP (Model Context Protocol):** A standard way to plug tools into AI apps. Each MCP server adds tools, and tool descriptions add input tokens (some apps load them only when needed).

**MCP servers:** Give agents access to systems beyond your files and terminal (databases, CI, issue trackers, docs). They can handle authentication and authorization, though security depends on their design and access.

**Subagent:** A separate agent your agent can hand work to. It gets a fresh context and returns a short summary, so its intermediate work doesn't fill the main context.

- May use different tools, instructions, or model from the main agent. Several can work in parallel. Its tokens are still billed

**Skill:** A folder with a `SKILL.md` file of instructions for one kind of task, plus optional scripts, references, and templates. An open format many agents support.

- The agent first gives the LLM only names and descriptions, and loads the rest when needed. MCP provides tools; a skill explains how to do something

**AGENTS.md:** An instructions file for AI coding agents, at the root of a repo and optionally in subfolders.

- Support and file names vary by tool. Some tools use their own file name instead
- Typically the root file is read at session start, and subfolder files when the agent works in that folder

**Preferences:** Text the agent adds to the input in every session (file name and location vary by tool), so you don't have to paste it each time. Usually individual preferences and work style, sometimes team information.

**How an agent understands a codebase:** It doesn't normally read the whole repository, which may not fit in context. Like a new teammate, it searches for relevant names, opens a few files, follows references, and builds up an understanding as it goes.

**Knowledge cutoff:** The date the LLM's training data ends. It knows nothing later unless passed in as input, such as by an agent that fetched the information from the web.

**Hallucination:** A confident answer that's wrong.

**Reasoning effort:** A setting that controls how many tokens the model spends on a response. The price per token doesn't change.

- Higher effort means more reasoning, tool calls, and checking, so more latency and cost
- It is a signal, not a strict budget: hard problems can get long reasoning even at low effort
- Common reasoning levels (names and defaults vary by model; some also offer none or minimal):
  - low (fastest, cheapest, simple tasks), medium (balanced), high (complex reasoning and difficult coding), xhigh (long-running agentic and coding tasks), max (only the output limit applies; often a small gain over xhigh)
- Changing effort mid-session can invalidate the prompt cache, depending on the model and how it is changed

**LLM quality:** Larger models are generally better at hard, open-ended, multi-step work. Smaller ones are faster, cheaper, and suit well-defined tasks.

- Price per token can differ by 10x or more between a provider's smallest and largest models
- A cheaper token price doesn't always mean a cheaper task: a weaker model may need more calls or retries

**Worked example of an agent loop:** (token counts are made up; prices are illustrative: $2 per million input tokens, $10 per million output).

- User asks: "Why is `OrderServiceTest` failing?"
- Call 1: the agent sends 10,000 input tokens (system prompt, tools, `AGENTS.md`, question). The LLM returns 200 (reasoning and a tool call recommending the test be run). Cost: $0.022
- The agent runs the test. No tokens are billed for running it
- Call 2: the LLM doesn't remember call 1, so the agent sends it again, plus the 200 output tokens and 3,000 of test output (13,200 input). The LLM returns 500 (the explanation), and the loop ends and the information is returned to the end user. Cost: $0.0314
- Total: $0.0534 without caching. With 5-minute caching, $0.042 (if cache writes cost $2.50 per million and reads $0.20: call 1 caches 10,000; call 2 reads them and caches 3,200)

---

# Advice for using AI

*Provides a subjective opinion about what is a best practice.*

**Three metrics to improve:** latency, cost, and quality of answer. Almost everything in this section and the next are about trying to optimize these.

**Start a new session for each new task:** unrelated history raises latency and cost and makes mistakes more likely.

**Compaction when most (but not all) of the context isn't needed:** if your next work is a bit different, compact to stop paying for history you don't need. If it's entirely unrelated, start fresh instead.

**Plan first, then work in small steps:** one agent writes a requirements document and another reviews it; repeat for a tech design, then for implementation and testing.

- Approve the requirements and design yourself, give reviewers a fresh context, and skip steps for small tasks

**Give the agent a way to check its work:** tests, a build, a linter, or an expected output. Ask to see the results rather than accepting that it works.

**Choosing model and effort:** start at the default effort. Once a task type works reliably, try cheaper. If results are poor, check the context first, then raise effort or model size.

- Bulk classification or extraction (ex: tagging 5,000 log lines): small model, low
- Finding usages or summarizing a file, often as a subagent: small model, low or medium
- Well-specified feature or bug fix (ex: add an API field and tests): mid-size or large model, medium
- Hard debugging or cross-service design (ex: intermittent duplicate Kafka processing): large model, high or xhigh
- Reviewing a design or risky change: large model, high. Use max only if lower levels fall short and the answer justifies the cost

**Ask neutral questions:** models tend to please, so ask "what are your thoughts on this?", not "this looks good, right?", and don't reveal the answer you hope for. If pushback changes its answer, ask for evidence.

**Keep important state in files:** plans, to-do lists, decisions, and notes in files survive compaction and new sessions, and agents can re-read them.

**Tooling integration:** give the agent direct access to your backend tooling where possible (CLIs, APIs, MCP). Otherwise use browser automation, which is slower and more fragile than backend tooling.

**When to use AI vs code:** use plain code where you can and AI only where you must. AI suits language, messy input, and judgment calls; code suits anything exact, auditable, fast, rule-based or deterministic.

**Issues with large contexts** (severity varies by model):

- **Lost in the middle:** information in the middle tends to be used less reliably than at the start or end
- **Context rot:** performance degrades as context grows, especially with distracting or similar-but-irrelevant material
- **Instruction drift:** in long sessions, early instructions lose influence and constraints get dropped

**Building tools to reduce model calls and context bloat:** for common multi-step workflows, write a script that gathers everything in one go and returns only what's relevant. It can also save the full output to a file for later. This can often be done in the form of a Python or Bash script.

---

# How to give AI the right context efficiently

**Individual and team preferences:** put individual preferences in your preferences file, put team preferences in a separate file, and have yours point to it.

**Avoid big preference files:** they load every session, costing money and context, often for nothing. With too little, though, the AI may not know where to look and be very slow.

**Use a map pattern:** preferences files stay small and mostly say "if you need information on \_\_, read \_\_". Those files can point onward until reaching actual content, forming a graph.

- The model reads only what it needs, which should cut cost and latency and improve quality. Say when to follow each link
- Some tools load imported files at startup, so use plain paths the agent reads on demand: `docs/kafka.md`
- Skills already load on demand, so they suit repeatable workflows

**Give each repo a similar AGENTS.md:** it has a brief overview that mostly links out. The agent should be able to reach any team repo from your preferences file, so it needs access (local clones or a GitHub tool).

**What repo context files can cover:** APIs, Kafka producers and consumers (with a short description of each API and topic), and how to build and run.

**Check context files with CI:** job that runs on each PR merge or runs nightly, and opens a fix PR for a person to review. Uses a mix of scripts and AI for execution.

- With code: dead links, files unreachable from the preferences file, and oversized files (ex: over 200 lines). Split large ones into maps
- With AI: content that is out of date or wrong

**Reach files in fewer hops:** each hop can cost an LLM call. In order of effort:

- Keep the map to two or three hops, and have the agent request multiple known paths in one call
- Have CI generate an index of every API and Kafka topic (description, producers, consumers, detail file path). One search returns only the matching lines
- If needed, add a script that returns just the files for a given name, without following every link
- Embedding or vector search is probably overkill until these stop working
