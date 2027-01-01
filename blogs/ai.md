# Helpful information to know when using AI

---

## Important information to know about LLMs

**LLM (large language model):** The AI model itself, such as GPT, Claude, or Gemini. It takes input, does logical reasoning, and produces output. It is the brain.

- It remembers nothing between calls, including your conversation. It knows only its weights (what it learned in training) and the current input.
- It can write, summarize, explain, and review text and code, work through problems, and follow instructions.
- It is non-deterministic: the same input may not give the same response.

**Token:** A chunk of text, about ¾ of an English word on average. It varies by model. API users pay per token on each LLM call; subscriptions usually turn token use into usage limits.

When you call an LLM API, a tokenizer converts your text into tokens. The tokenizer has a fixed vocabulary in which each token maps to a number, its token ID. The token IDs are passed to the LLM as input. The LLM returns its output as token IDs, which the tokenizer converts back to text.

For example, OpenAI's cl100k_base tokenizer (used by GPT-4) converts "I love programming!" into:

|Token|Token ID|
|---|---|
|`I`|40|
|`love`|3021|
|`programming`|15840|
|`!`|0|

Notice that the space before a word is usually part of the token.

The flow of a typical LLM API call: the API receives text → the tokenizer converts it to token IDs → the LLM generates output token IDs → the tokenizer converts them back to text → the API returns the text to the caller.

**Context:** Everything the LLM can see on a call.

**Context window:** The most tokens a model can handle in one call, counting input, reasoning, and output. Output also has its own smaller limit. Apps often show this as used / total, e.g., "102.1K / 328K tokens (31%)": 102.1K is the current context, and 328K is the context window.

**System prompt:** Instructions an app sends to the LLM at the start of every call, before your message. It sets the model's role and rules and often includes useful facts such as today's date. You usually don't see it.

**Pricing:**

- Input tokens (billed at the input rate): everything sent to the LLM on a call. In an AI app, this often includes:
  - The system prompt
  - Your preferences and any repo instructions
  - Descriptions of the available tools and skills
  - The conversation history so far, including tool results, past LLM output, and previous messages you sent
  - Your new message

  (Preferences, tools, and skills are explained in the next section.)
- Output tokens (billed at the output rate): everything the LLM generates, including reasoning tokens (see Reasoning effort). The output rate is usually several times the input rate.
- Cost of one LLM call = (input tokens × input price) + (output tokens × output price). With caching, parts of the input have different prices.

**Prompt caching:** A discount on input that begins exactly the same way as recently processed input.

- Cached input usually costs a small fraction of the normal price and is processed faster. Some providers charge extra to write to the cache, and cached entries expire.
- Changing something early in the input (such as the system prompt or the list of available tools) means nothing after it matches the cache.
- Switching models invalidates the cache entirely, since each model has its own cache.

**Reasoning effort:** A setting that controls how many tokens the model spends thinking through a response. The price per token doesn't change, but reasoning tokens are billed as output tokens (the more expensive rate). You usually don't see them, or you see only a summary.

- Higher effort means more reasoning, tool calls, and checking, so more latency and cost.
- It is a signal, not a strict budget: hard problems can get long reasoning even at low effort.
- Common reasoning levels (names and defaults vary by model; some also offer none or minimal):
  - **Low:** quick answers with little reasoning. Fast and cheap.
  - **Medium:** a balance of quality, speed, and cost. A common default.
  - **High:** more thorough reasoning for harder problems.
  - **Xhigh (extra high):** even more reasoning, on models that offer it.
  - **Max:** the most reasoning available. Slowest and most expensive.
- Changing effort mid-session can invalidate the prompt cache, depending on the model and how it is changed.

**Model size:** Larger models are generally better at hard, open-ended, multi-step work. Smaller ones are faster, cheaper, and suit well-defined tasks.

- Price per token can differ by 10x or more between a provider's smallest and largest models.
- A cheaper token price doesn't always mean a cheaper task: a weaker model may need more calls or retries.

**Knowledge cutoff:** The date the LLM's training data ends. If you ask it about anything later than its knowledge cutoff (such as today's news), it won't know about it. It often won't say so, either: it may guess or assume no time has passed. Apps work around this by putting today's date in the system prompt and searching the web (see the next section).

**Hallucination:** Output that sounds plausible but isn't grounded in facts or in the input, such as an invented API method, config flag, file path, or citation. It's often stated confidently. Reduce it by giving the model the relevant sources, asking it to say where its information came from, and verifying the results (see "Give the agent a way to check its work").

---

## Important information to know about agents

We said earlier that LLMs don't know what happened today or which messages you previously sent. But when you use the ChatGPT or Claude apps, the AI you're talking to seems to know about today and about your earlier messages. How is that? You aren't communicating directly with the LLM. You're communicating with an agent.

**Agent:** Software that does the orchestration between the user and the LLM. Agents are typically designed to:

- Take the message the user sends and send it to the LLM API, along with the conversation history.
- Store all of the user's messages, the output the LLM returns, and tool results.
- Run the tools the LLM requests: read and edit files, search, fetch webpages, run terminal commands, delegate to subagents, and more.
- Loop: call the LLM, run tools, send back results, and repeat until done. One user message can cause many paid LLM calls.
- Be user-friendly, so the end user doesn't need a coding background or need to know which LLM APIs are being used.

The orchestration code itself is usually ordinary, predictable code with no intelligence of its own. Strictly speaking, this code is often called the *harness*. In everyday use, including the rest of this document, "agent" usually means the harness and the LLM working together.

A simple example:

1. You type "Hi" and submit it. The agent sends the LLM the system prompt (which includes today's date) and "Hi". The LLM returns "Hey! How are you?" The agent shows it on your screen and saves both messages.
2. You type "What did I just say?" The LLM remembers nothing, so the agent sends the system prompt, "Hi", "Hey! How are you?", and "What did I just say?" The LLM sees the whole conversation and answers "You said 'Hi'."

That's how the app "remembers": the agent re-sends the history on every call. It knows today's date because the agent puts it in the system prompt, and it can find out about today's news by using a web search tool (tools are explained below).

**Session:** A conversation, chat, or thread. The agent keeps its history, not the LLM.

**Compaction:** The agent stores every user message, every LLM response, and every tool result, so the amount of stored text grows with each message. Eventually it can exceed the LLM's context window. To solve this, agents use compaction. When the session passes a threshold (typically a percentage of the context window), the agent sends the history to the LLM and asks it to summarize. The agent then replaces the older history with that summary in what it sends to the LLM. Many agents keep the most recent messages as they are.

- Compaction loses information: exact error messages, file paths, and decisions can be dropped from the summary. Keep anything important in files (see "Keep important state in files").
- The compaction call itself sends the full history, so it costs one large LLM call.
- Many agents let you give custom instructions for the compaction, such as what to keep.

**Tool:** An action an agent can take, like searching the web, reading a file, searching within a file or folder, writing to a file, executing code, or running a command in a terminal.

- Tools typically have a name, description, parameters, and implementation code.
- Each time a request to an LLM is made, the agent passes in a list of available tools with their names, descriptions, and parameters. These count toward the input tokens of every call. The implementation code isn't passed in, so it doesn't add tokens.
- The LLM sees the tool names, descriptions, and parameters, and based on that information it can request which tools to call with which parameter values. The LLM does not make these tool calls. The agent makes the tool calls.
- After the tool calls run, the agent usually returns the output to the LLM. (Nothing stops an agent from being designed to return the output directly to the user instead.)
- Tool results are added to the conversation history, so they're re-sent as input tokens on every later call in the session. They're often the largest part of the context (file contents, command output, search results) and the main driver of cost.

**MCP (Model Context Protocol):** A standard way to plug tools into AI apps. Each MCP server adds tools and tool descriptions. These also generally add input tokens (some apps load them only when needed). Why was this made?

- Imagine a world with no MCP. Suppose GitHub wants ChatGPT to integrate with GitHub. GitHub may build an integration specifically for ChatGPT. If GitHub also wants Claude to integrate with GitHub, it may need to build a separate integration. That's duplicate work.
- With MCP, GitHub exposes its functionality once, through a GitHub MCP server. Both ChatGPT and Claude understand MCP, so they can communicate with the same server.
- Think of phone chargers before USB-C: each brand had its own connector, so you needed a different cable for every device. USB-C lets one cable work with all of them. MCP aims to be that common connector for AI integrations. Instead of a custom integration for every pairing of AI app and service (M × N), each app and each service implements MCP once (M + N).
- Why not just give the AI a tool that runs commands on the command line? Then wouldn't we no longer need MCP? Anything the AI is allowed to run on the command line should be possible without other tools, right? Sort of. That can work, but there are drawbacks:
  - **Security:** you're giving the AI access to run any command. MCP lets you allow or block individual tools, while command-line access is all-or-nothing.
  - **Clarity:** it may be less clear to the AI which command to run, which arguments to provide, or how to interpret the output.
  - **Availability:** MCP also works in apps that have no command line, such as web and mobile chat apps.

**Subagent:** A separate agent your agent can hand work to. It gets a fresh context and returns a short summary, so its intermediate work doesn't fill the main context.

- May use different tools, instructions, or a different model from the main agent. Several subagents can work in parallel. Their tokens are still billed.

**Skill:** A reusable set of instructions that explains how to perform a particular task and when to perform it.

- Usually contains a name, description, and instructions, and sometimes scripts or reference files. Similar to tools:
  - The name and description are sent to the LLM on every call, so they cost input tokens, just like tool descriptions.
  - The instructions are like a tool's implementation: they aren't sent until they're needed.
- When the skill is invoked, its instructions are loaded into the context. After that, they can be followed without invoking the skill again. Invoking it again may re-read the same instructions and add more tokens (depending on the agent).
- Skills can usually be invoked in two ways: you type a command in your app, or the LLM decides to invoke the skill because its description matches the task.
- Suppose you open a fresh session and have a skill called `code-review` whose description says "Use when asked to review a pull request or code changes." Its instructions explain how to review pull requests and say to first ask the user which pull request to review. Things may happen like this:
  1. You type "Can you review my code?"
  2. The LLM sees that the `code-review` description matches and requests that the agent invoke the skill.
  3. The agent loads the skill's instructions into the context and calls the LLM again.
  4. Following the instructions, the LLM asks you which pull request to review.
  5. You reply with a PR link.
  6. The LLM requests tools to fetch the PR's changes, reviews them following the skill's instructions, and returns its review.
- Note that the description says *when* to use the skill. A vague description like "Used to review code" makes it harder for the LLM to know when to invoke it.
- A skill may seem like the same thing as a tool, but a tool gives the agent capabilities, and a skill gives it instructions. A tool can be used to follow the instructions in a skill.

**AGENTS.md:** An instructions file for AI coding agents, at the root of a repo and optionally in subfolders.

- Support and file names vary by tool. Some tools use their own file name instead, such as `CLAUDE.md` (Claude Code), `.github/copilot-instructions.md` (GitHub Copilot), or `GEMINI.md` (Gemini CLI).
- Typically the root file is read at session start, and subfolder files when the agent works in that folder.
- Its contents are sent on every LLM call, so keep it short.

**Preferences:** Text the agent adds to the input of every LLM call in every session, so you don't have to paste it each time. Depending on the tool, it may be called custom instructions, personal instructions, or something similar, and its file name and location vary. It usually holds individual preferences and work style, sometimes team information. Unlike AGENTS.md, which applies to one repo, preferences apply everywhere you use the agent.

**How an agent understands a codebase:** It doesn't normally read the whole repository, which may not fit in context. Like a new teammate, it searches for relevant names, opens a few files, follows references, and builds up an understanding as it goes.

**Worked example of an agent loop:** Token counts are made up; prices are illustrative: $2 per million input tokens, $10 per million output tokens.

- **User asks:** "Why is OrderServiceTest failing? Check Jira for related issues, investigate the failure, and fix it."
- **Initial setup:** The agent has access to terminal and file-editing tools, a Jira MCP server, and a debugging skill. It also has a repository containing an AGENTS.md file. This is a fresh session.
- **Call 1:** The agent sends 10,000 input tokens to the LLM (system prompt, your preferences, AGENTS.md instructions, available tool descriptions, skill names and descriptions, and your question). The LLM decides to invoke the debugging skill.
- **Skill invocation:** The agent loads the debugging skill's instructions, which describe how to investigate failing tests. The skill tells the agent to reproduce the failure, inspect relevant code, check related Jira issues, implement a fix, and rerun tests. Loading the skill itself doesn't require an LLM call, but its instructions consume input tokens when passed to the LLM.
- **Call 2:** The agent sends 12,000 input tokens (previous context plus the debugging skill instructions). The LLM requests two tool calls: run OrderServiceTest using the terminal and search Jira for related issues using the Jira MCP tool.
- **Tool execution:** The agent runs the terminal command locally. It also communicates with the Jira MCP server, which executes the Jira search. Both tools return their results to the agent. Tool execution itself doesn't incur LLM token charges, although external services may have their own costs.
- **Call 3:** The agent sends 16,000 input tokens (previous context plus test output and Jira search results). The LLM identifies a possible cause and requests tools to read OrderService.java and OrderServiceTest.java.
- **Tool execution:** The agent reads the requested files and collects their contents.
- **Call 4:** The agent sends 22,000 input tokens (previous context plus source code). The LLM identifies the bug and requests a file-editing tool to fix OrderService.java.
- **Tool execution:** The agent applies the requested code changes.
- **Call 5:** The agent sends 24,000 input tokens (previous context plus the editing result). The LLM requests another terminal tool call to rerun the tests.
- **Tool execution:** The agent runs the tests, which now pass.
- **Call 6:** The agent sends 26,000 input tokens (previous context plus successful test results). The LLM generates a 500-token final explanation describing the bug, the fix, the related Jira issue, and the test results. The agent displays the explanation to the user.
- **Total input tokens:** 110,000.
- **Total output tokens:** Assume 2,000 across all six calls, including reasoning, tool calls, and the final response. This is low if the model reasons a lot. At high effort, reasoning alone can take thousands of tokens per call, making output a bigger share of the cost.
- **Total cost:** (110,000 × $2 / 1,000,000) + (2,000 × $10 / 1,000,000) = $0.24 without caching.
- **With prompt caching:** Each call starts with everything from the previous call, so that part can come from the cache. Here, about 84,000 of the 110,000 input tokens would be cached. If cached input costs 10% of the normal price, the total drops to about $0.09 (about $0.10 if the provider charges extra to write to the cache). Actual savings depend on the provider's caching rules and pricing.
- **Takeaway:** Each call re-sends everything before it, so the total input (110,000 tokens) is more than four times the largest single call (26,000). Cost grows roughly quadratically with the number of calls in a session. That's why the advice below recommends fresh sessions, compaction, subagents, and scripts.

---

## Advice for using AI

These are opinionated recommendations, not rules.

**Three metrics to improve:** quality of answer, cost, and latency. Almost everything in this section and the next is about trying to optimize these.

**Give the agent a way to check its work:** tests, a build, a linter, or an expected output. Ask to see the results rather than accepting that it works.

**Start a new session for each new task:** unrelated history raises latency and cost and makes mistakes more likely.

**Compact when most (but not all) of the context isn't needed:** if your next work is a bit different, compact to stop paying for history you don't need. If it's entirely unrelated, start fresh instead. Give an instruction when compacting so the LLM knows what to keep.

**Keep important state in files:** plans, to-do lists, decisions, and notes in files survive compaction and new sessions, and agents can re-read them.

**Avoid changing tools, model, or effort mid-session:** turning tools or MCP servers on or off, switching models, or changing effort can break the prompt cache and make the next calls cost more. If you need a different setup, consider starting a new session.

**Plan first, then work in small steps:** one agent writes a requirements document and another reviews it; repeat for a tech design. Then implement in small steps that can each be checked (e.g., one endpoint and its tests at a time) rather than one large change, and review the tests as well.

- Approve the requirements and design yourself, give reviewers a fresh context so they aren't biased by the author's reasoning, and skip steps for small tasks.

**Ask neutral questions:** models tend to please, so ask "What are your thoughts on this?", not "This looks good, right?", and don't reveal the answer you hope for. If pushback changes its answer, ask for evidence.

**Choose the model and effort:** start at the default effort. Once a task type works reliably, try cheaper. If results are poor, check the context first, then raise effort or model size. As of December 2026 (model lineups and effort levels change often, so revisit this list):

- Bulk classification or extraction (e.g., tagging 5,000 log lines): small model, low.
- Finding usages or summarizing a file, often as a subagent: small model, low or medium.
- Well-specified feature or bug fix (e.g., add an API field and tests): mid-size or large model, medium.
- Hard debugging or cross-service design (e.g., intermittent duplicate Kafka processing): large model, high or xhigh.
- Reviewing a design or risky change: large model, high. Use max only if lower levels fall short and the answer justifies the cost.

**Watch out for large contexts** (severity varies by model):

- Lost in the middle: information in the middle tends to be used less reliably than at the start or end.
- Context rot: performance degrades as context grows, especially with distracting or similar-but-irrelevant material.
- Instruction drift: in long sessions, early instructions lose influence and constraints get dropped.
- To reduce these: keep sessions short and focused, restate key constraints when they matter, and keep important information in files rather than relying on a long chat history.

**Integrate your tooling:** give the agent direct access to your backend tooling where possible (CLIs, APIs, MCP). Where backend integration isn't available, use browser automation, which is slower and more fragile than backend tooling.

**Use code where you can and AI where you must:** AI suits language, messy input, and judgment calls. Code suits anything exact, auditable, fast, rule-based, or deterministic.

**Write scripts to reduce model calls and context bloat:** for common multi-step workflows, write a script that gathers everything in one go and returns only what's relevant. It can also save the full output to a file for later. This can often be done with a Python or Bash script.

**Use custom sub agents for noisy work.** A skill's instructions, and every tool result it leads to, stay in your main agent's context and are re-sent on every later call. For tasks where most of that material isn't relevant to the final answer, hand the work to a subagent instead.

- Like a skill: it has a name, a description saying when to use it, and instructions. It can also have its own model and a restricted tool list (e.g., read-only), depending on the app.
- Unlike a skill: it starts with a fresh context and returns only a summary. Its instructions, tool calls, and results never enter your main context; only its name and description do.
- Its tokens are still billed. The savings come from your main context not carrying that work on every later call.

Use a custom sub-agent instead of a skill when:
- The raw material is much bigger than the answer (logs, chat history, browser pages, searching many repos).
- The work should be independent of your conversation (reviewing a design or PR).
- It needs a different model or restricted tools.
- It can be split and run in parallel.
- Otherwise, use a skill.

For steps with deterministic output, write a script that returns only the important output. A skill or agent can then run it instead of working through the steps itself.

Watch out: the subagent doesn't see your conversation, so give it a self-contained task. Don't delegate small jobs, and ask for evidence (file:line, log links) so the summary doesn't hide mistakes.

**Keep security in mind:** content the agent reads (web pages, Jira tickets, PR comments) can contain instructions the LLM may follow, so review commands before approving them. Give agents least-privilege, read-only credentials where possible, and never put secrets in prompts. Use only tools approved for your company's data.

---

## How to give AI the right context efficiently

When you first use AI, it may have no idea about you, your projects, your team, or your company.

As explained earlier, you can put helpful context in your preferences to give AI context about you, your team, your company, and anything else. Preferences are read every time a new session starts. They take up tokens that count toward the context window and are billed as input tokens on every LLM call (and one message can trigger many calls). Prompt caching reduces this cost but doesn't remove it.

It's tempting to put everything you might ever need into one long preferences file. But that adds a lot of tokens to every call, and most of it won't be relevant to any given task.

You want to distinguish between material read at every session start and material read only when needed. The more likely some context is to apply to every task, the more it belongs at startup. The larger it is, the more it belongs in as-needed context.

Anything in your preferences file is read at startup. How do you get other context read only when needed?

One option is to know where the relevant files are and attach the right one yourself, but it takes effort to find and attach the right file every time. How can we get AI to read it automatically when needed? There are a few options.

Another option is to put links to your content in your preferences, along with instructions telling the agent to read each linked file only when it's relevant. For example:

**Instruction:** Use the following routing table to find task-specific documentation. Only read the referenced files when relevant to the current task. Do not load all documentation at startup.

| When this... | Read this... |
|---|---|
| Querying Cosmos DB | `~/ai-context/docs/cosmos.md` |
| Implementing Kafka producers or consumers | `~/ai-context/docs/kafka.md` |
| Creating Spring Boot REST endpoints | `~/ai-context/docs/rest-api.md` |
| Writing unit or integration tests | `~/ai-context/docs/testing.md` |
| Troubleshooting production incidents | `~/ai-context/docs/debugging.md` |
| Configuring CI/CD pipelines | `~/ai-context/docs/cicd.md` |
| Implementing authentication or authorization | `~/ai-context/docs/security.md` |
| Working with database migrations | `~/ai-context/docs/migrations.md` |

Use absolute paths (or name the repo the files live in). A relative path like `docs/cosmos.md` would be looked up in whatever repo the agent is working in.

We essentially use a map pattern of "when X, read Y." Since the table is read at startup, the tokens it adds at startup equal the length of the text in the table. The content of the referenced files costs no tokens until it's actually read.

The files that this routing table links to can be routing tables too. Or they can be files with context and no routing table, or a combination of both.

The idea is that any content you want AI to potentially have context of should be reachable from the routing table in your preferences, either directly in one hop or in more hops by following what the linked files point to.

Another way to give AI context as needed is with skills. Skills use the same "when X, do Y" concept, but in reverse. Instead of a central location that defines when each file is read, each skill's description says when it should be used. Skill names and descriptions are passed to the LLM on each call; the instructions are read only as needed.

Each row in the routing table could be replaced with a skill. A skill's instructions can reference other skills or even a routing table. Be careful with a skill referencing another skill, though: depending on the agent and setup, someone's agent may not be able to find the skill that yours references.

The token cost is about the same for both approaches.

Another option is to have a custom agent for what would be a row in a table or a skill. The agent basically has the same content as what the skill would have: a name, description, and instructions. But the difference here is the main agent will invoke your subagent and the subagent will do the work as opposed to a skill where the main agent is going to do the work. So use the subagent for noisy work where you don't want the work to pollute the context in the main agent with a bunch of tokens. The custom agent can also be pinned to a particular model, for example, a cheap model if it's mostly busy work that doesn't require much reasoning.

**Individual and team preferences:** put individual preferences in your preferences file, put team preferences in a separate shared file, and have yours point to it.

**Give each repo a consistent AGENTS.md:** a brief overview that mostly links out, with the same structure across the team's repos. The agent should be able to reach any team repo from your preferences file, so it needs access (local clones or a GitHub tool).

**Reach files in fewer hops:** each hop can cost an LLM call. In order of effort:

- Keep the map to two or three hops, and have the agent request multiple known paths in one call.
- Have CI generate an index of every API (name, description, input, output). One search returns only the matching lines.
- If needed, add a script that, given a name or topic, returns just the relevant files, without following every link.

**Check context files with CI:** a job that runs on each PR merge or nightly and opens a fix PR for a person to review. It uses a mix of scripts and AI:

- **With code:** find dead links, files unreachable from the team's root (the team preferences file or root AGENTS.md), and oversized files (e.g., over 200 lines). Split large files into maps.
- **With AI:** find content that is out of date, wrong, or contradicts other files.
