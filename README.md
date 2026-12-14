<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Atharva Vichare, GenAI / ML Engineer: agents, RAG and open source" />
</p>

<p align="center">
  <a href="https://github.com/atty57/moonlight"><img src="https://img.shields.io/badge/☾_moonlight-v0.2.1-7C5CFF?style=flat-square&labelColor=0A0B10" /></a>
  <a href="https://github.com/atty57/issue-scout-app"><img src="https://img.shields.io/badge/🔭_issue_scout-v0.2.0_beta-22D3EE?style=flat-square&labelColor=0A0B10" /></a>
  <a href="https://www.linkedin.com/in/atharva-vichare-68739a213"><img src="https://img.shields.io/badge/LinkedIn-connect-0A66C2?style=flat-square&labelColor=0A0B10&logo=linkedin" /></a>
  <a href="https://portfolio-atty57s-projects.vercel.app"><img src="https://img.shields.io/badge/portfolio-visit-22D3EE?style=flat-square&labelColor=0A0B10&logo=vercel" /></a>
</p>

### 👋 Hi, I'm Atharva Vichare!
I'm a software developer with a passion for building efficient, scalable solutions. My expertise spans backend engineering, cloud computing, and AI-driven technologies. I enjoy tackling complex problems and continually learning new skills to build impactful software.

<br />

## 🌙 Moonlight

<a href="https://github.com/atty57/moonlight"><img src="assets/moonlight.svg" width="100%" alt="Moonlight: give your leftover AI usage a night job" /></a>

Your weekly Claude usage resets on a fixed day, and whatever you haven't used is gone. **Moonlight** is a Claude Code plugin that spends it on your backlog: on the last night before the reset, a cloud agent works through your task queue while you sleep and leaves **draft pull requests** for the morning. Version 0.2.1 adds extra runs on quiet weeks, a local mode for work that needs your machine, and queueing from your phone.

| | |
|---|---|
| **Queue anything** | `/moonlight:add <task>` for code, or research, writing, documents, spreadsheets and email drafts with `repo: none`. Results land in `outputs/`; nothing is ever sent |
| **Queue from your phone** | In the Claude app, pick your queue repo and say what you want done. The session queues it instead of doing it. Setup gives you a link to bookmark |
| **Runs in the cloud** | Scheduled as cloud routines inside your sleep window, so your laptop can be off |
| **Extra runs** | `/moonlight:extra` adds a run tonight. The status line flags weeks on pace to use under 60% of the limit while tasks are waiting |
| **Local mode** | `/moonlight:local` runs `where: local` tasks on this computer, for a GPU or files that are not on GitHub. Code tasks use their own worktree |
| **Safe by default** | Works on its own branches, opens draft PRs only, never merges. Setup attaches none of your connectors |
| **Loses nothing** | Pushes after every step, so hitting the usage limit never loses work |

```text
/plugin marketplace add atty57/moonlight
/plugin install moonlight@moonlight
/reload-plugins
/moonlight:setup
```

<br />

## 🔭 Issue Scout

<p align="left">
  <a href="https://github.com/atty57/issue-scout-app/releases/tag/v0.2.0"><img src="https://img.shields.io/badge/🔭_issue_scout-v0.2.0_beta-7C5CFF?style=flat-square&labelColor=0A0B10" /></a>
  <a href="https://github.com/atty57/issue-scout-app"><img src="https://img.shields.io/badge/license-MIT-7C5CFF?style=flat-square&labelColor=0A0B10" /></a>
</p>

**Find your next contribution. Review the evidence. Make it yours.** **Issue Scout** finds an open-source issue that fits your skills, drafts a fix, tests it, and hands you the evidence. It never claims an issue, comments, or opens a pull request for you. The Windows app (Electron · React · TypeScript) runs each scout in your own private repository on GitHub Actions, with models you choose independently for picking and fixing (Groq · OpenAI · Anthropic · OpenAI-compatible · Claude Code · Codex).

| | |
|---|---|
| **Finds a fit** | Matches open issues to your languages, skills and labels across Python, JavaScript / TypeScript, C#, C, Go, Rust, Java and C++, then checks each one is still unclaimed, has no open PR, and allows AI-assisted contributions |
| **Drafts & validates** | Writes the fix in a throwaway container; a code fix ships only with a regression test that fails before the fix and passes after it |
| **You stay the author** | Delivers a review brief and patch in the app (or by email): you review the diff and validation, then claim and submit it yourself |
| **New in v0.2.0** | Experimental **Explain** tab: a Before / After / Changes diagram of how the bug happens, where the fix steps in, and the recorded checks behind each step |

**[⬇ Download v0.2.0 for Windows](https://github.com/atty57/issue-scout-app/releases/download/v0.2.0/Issue-Scout-Setup-0.2.0-x64.exe)** · [release notes & checksum](https://github.com/atty57/issue-scout-app/releases/tag/v0.2.0) · Windows x64 beta (unsigned) · MIT

<br />

## 🛰️ Open Source · `microsoft/agent-framework`

Microsoft's SDK for building AI agents and multi-agent workflows in **Python** and **.NET**. I work where agents meet the real world: the approval loops, protocol adapters and state handoffs where things quietly break.

> [!NOTE]
> **Focus:** human-in-the-loop tool approval · AG-UI / A2A protocol interop · memory · observability

#### ✅ Merged

| PR | Stack | What broke → what I fixed |
|---|---|---|
| [#7271](https://github.com/microsoft/agent-framework/pull/7271) | Python | **Double execution on approval.** After a human approved a tool call, the round-trip ran the function a second time. Now an approved call runs exactly once. |
| [#7474](https://github.com/microsoft/agent-framework/pull/7474) | .NET | **Unbounded auto-approval loop.** Put a hard bound on the tool-approval auto-approval loop so an agent can't spin without limit. |
| [#7635](https://github.com/microsoft/agent-framework/pull/7635) | Python | **Broken memory provider.** The Cosmos DB memory provider was still calling a renamed `add_cosmos` toolkit API; rewired it to the current one. |
| [#7655](https://github.com/microsoft/agent-framework/pull/7655) | Python | **Lost attachments over AG-UI.** File attachments were silently dropped when the URL arrived in `source.value`; they now make it through. |
| [#7951](https://github.com/microsoft/agent-framework/pull/7951) | Python | **Crash on shutdown.** `A2AAgent` threw an `AttributeError` on exit when the caller supplied their own `http_client`; fixed the teardown path. |
| [#8265](https://github.com/microsoft/agent-framework/pull/8265) | .NET | **Lost continuation token under telemetry.** Background-response continuation tokens were dropped when an agent was wrapped with `UseOpenTelemetry`, so a resume threw; the token now survives the telemetry pipeline. |
| [#9176](https://github.com/microsoft/agent-framework/pull/9176) | Python | **Swallowed formula tail.** The declarative evaluator matched `Concat` / `Concatenate` / `MessageText` against the *whole* formula, so anything after the call's own closing paren, e.g. `Concat("a") & Lower("B")`, got pulled into its arguments and silently mis-evaluated (or threw a spurious PowerFx error). It now scans for the parenthesis that actually closes the call, so only the call itself is matched. |
| [#7920](https://github.com/microsoft/agent-framework/pull/7920) | .NET | **Explicit `null`s in AG-UI events.** SSE events were serialized with every unset field written as `null`, bloating the stream and tripping strict AG-UI clients. Null properties are now omitted, so events go out in the shape the protocol expects. |
| [#10106](https://github.com/microsoft/agent-framework/pull/10106) | Python | **Dropped `redacted_thinking` in tool loops.** Anthropic `redacted_thinking` blocks were dropped while parsing a Claude response, so the follow-up request carrying the `tool_result` went out missing reasoning Anthropic requires returned unmodified. They now round-trip in order: streaming, non-streaming and `pause_turn` continuations included. |
| [#8018](https://github.com/microsoft/agent-framework/pull/8018) | .NET | **Masked workflow failure.** A workflow registered as an agent threw, but clients saw a JSON serialization error about `MethodBase` instead of the real exception. Closed as superseded after the fix landed via [#10255](https://github.com/microsoft/agent-framework/pull/10255), which surfaces the workflow error while honoring `includeExceptionDetails`. |

#### 🔄 In review

| PR | Stack | Change |
|---|---|---|
| [#10362](https://github.com/microsoft/agent-framework/pull/10362) | Python | **Plain text rejected over A2A.** Cards advertising `text/plain` / `text/*` rejected ordinary text and routed it through the JSON parser when JSON was also advertised. Generic text modes now match as text. *(draft)* |
| [#10324](https://github.com/microsoft/agent-framework/pull/10324) | .NET | **Lost failure on fast-failing background runs.** If execution failed before creation returned, the handler answered 500 with no response ID to poll. It now returns the queued response (202) so the stored failure stays reachable. *(draft)* |
| [#10285](https://github.com/microsoft/agent-framework/pull/10285) | Python | **Dropped tool restrictions.** `allowed_tools` was dropped and only `auto` / `required` sent, letting the model pick any declared tool. The caller's restriction now survives in streaming and non-streaming Chat Completions requests. |
| [#8465](https://github.com/microsoft/agent-framework/pull/8465) | .NET | Fix AG-UI `Unknown chat role: reasoning` error on follow-up turns |

<a href="https://github.com/microsoft/agent-framework/pulls?q=is%3Apr+author%3Aatty57"><img src="https://img.shields.io/badge/all_my_PRs_→-7C5CFF?style=flat-square&logo=github&labelColor=0A0B10" /></a>

<br />

## 🌐 Open Source · elsewhere

The same bug-hunting, pointed at other projects I use: Node.js and ClickHouse clients, DocumentDB, Google's fuzzing platform, the Mermaid diagrams-as-code library, Signet's memory layer for agent harnesses, and local inference and voice tooling.

| Project | PR | Status | Change |
|---|---|---|---|
| [PrefectHQ/fastmcp](https://github.com/PrefectHQ/fastmcp) | [#5758](https://github.com/PrefectHQ/fastmcp/pull/5758) | ✅ Merged | **Ignored per-server timeouts.** A `timeout` set on an individual server in the MCP config was ignored; connections now honor each server's configured timeout instead of only the global default. |
| [google/clusterfuzz](https://github.com/google/clusterfuzz) | [#5503](https://github.com/google/clusterfuzz/pull/5503) | ✅ Merged | **Invisible admin action.** Non-admins couldn't see the "remove duplicate" button on a testcase at all. It now shows as disabled with a tooltip explaining it's admin-only, and the server still enforces the check. |
| [OpenWhispr](https://github.com/OpenWhispr/openwhispr) | [#2651](https://github.com/OpenWhispr/openwhispr/pull/2651) | ✅ Merged | Idle-timeout for streaming replies, so local and self-hosted models get time to respond instead of being cut off |
| [OpenWhispr](https://github.com/OpenWhispr/openwhispr) | [#3744](https://github.com/OpenWhispr/openwhispr/pull/3744) | ✅ Merged | **Dead pill buttons on Windows.** After a take that stayed in the pill, its buttons stopped responding: `hide()` had also hidden Chromium's input window, and `showInactive()` did not bring it back. The agent window now restores clicks on every show, as the dictation pill already did. |
| [ClickHouse/clickhouse-js](https://github.com/ClickHouse/clickhouse-js) | [#1178](https://github.com/ClickHouse/clickhouse-js/pull/1178) | 🔄 In review | **Wrong error after partial results.** When a query failed after result rows were already written, the client could report an old row's error code (60) instead of the real failure (395). The shared parser now reads the exception from the final row in both the Node.js and Web clients. |
| [nodejs/undici](https://github.com/nodejs/undici) | [#6191](https://github.com/nodejs/undici/pull/6191) | 🔄 In review | **Hung HTTP/2 aborts.** Aborting a request whose body was still queued behind flow control never sent `RST_STREAM`, looping on empty DATA frames until the process was OOM-killed. Aborts now send `RST_STREAM (CANCEL)` promptly. |
| [documentdb/documentdb](https://github.com/documentdb/documentdb) | [#819](https://github.com/documentdb/documentdb/pull/819) | 🔄 In review | **Sorted cursors starved other reads.** They expired after 60 idle seconds and could pin every data-pool connection. They now default to 600s, reject unsupported `noCursorTimeout`, and always leave one connection for ordinary reads. |
| [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid) | [#8350](https://github.com/mermaid-js/mermaid/pull/8350) | 🔄 In review | **Parentheses broke flowchart labels.** `A[Label (note)]` failed to parse unless quoted. Added a dedicated lexer state so square-bracket labels accept them. |
| [vLLM](https://github.com/vllm-project/vllm) | [#60512](https://github.com/vllm-project/vllm/pull/60512) | 🔄 In review | Keep still-prefilling rows out of full CUDA-graph decode, fixing nondeterministic one-token prompts on Mamba-hybrid models |
| [vLLM](https://github.com/vllm-project/vllm) | [#73707](https://github.com/vllm-project/vllm/pull/73707) | 🔄 In review | **Inflated benchmark speedups.** The fused collective benchmark looked up old baseline names, so a slower compiled baseline could inflate the reported speedup and a valid uncompiled baseline could be missed entirely. It now picks the fastest successful standard timing for unquantized, FP8 and FP4 separately, shared by the console and Markdown reports. |
| [SGLang](https://github.com/sgl-project/sglang) | [#42424](https://github.com/sgl-project/sglang/pull/42424) | 🔄 In review | Reject `--speculative-token-map` when the target `lm_head` is vocab-sharded, instead of a device-side assert at init |
| [Signet-AI/signetai](https://github.com/Signet-AI/signetai) | [#2328](https://github.com/Signet-AI/signetai/pull/2328) | 🔄 In review | **Silently dropped setup flags.** On an existing installation, `signet setup --non-interactive` ignored `--name`, `--embedding-provider`, `--extraction-provider` and `--remote-url`, printed success and exited 0, and `--dry-run` could still write `agent.yaml` and start the daemon. It now refuses flags that branch does not apply, names them, and exits 1 before anything is written. |

<br />

## 🛠️ Skills & Tools

**💻 Languages & Frameworks**
<p align="left"> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" /> <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" /> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" /> <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" /> <img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" /> <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white" /> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" /> <img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white" /> </p>

**☁️ Cloud & Infrastructure**
<p align="left"> <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white" /> <img src="https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=google-cloud&logoColor=white" /> <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoft-azure&logoColor=white" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" /> <img src="https://img.shields.io/badge/Azure%20DevOps-0078D7?style=flat-square" /> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" /> <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" /> </p>

**🧠 Machine Learning & AI**
<p align="left"> <img src="https://img.shields.io/badge/Machine%20Learning-FF6F00?style=flat-square&logo=mlflow&logoColor=white" /> <img src="https://img.shields.io/badge/Deep%20Learning-FF0000?style=flat-square&logo=pytorch&logoColor=white" /> <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" /> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" /> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" /> <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" /> <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" /> <img src="https://img.shields.io/badge/QLoRA%20%2F%20Unsloth-6E40C9?style=flat-square" /> <img src="https://img.shields.io/badge/Reinforcement%20Learning-8A2BE2?style=flat-square" /> <img src="https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white" /> </p>

**🤖 GenAI & Agentic Systems**
<p align="left"> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white" /> <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" /> <img src="https://img.shields.io/badge/Microsoft%20Agent%20Framework-5E5E5E?style=flat-square" /> <img src="https://img.shields.io/badge/Google%20ADK-4285F4?style=flat-square&logo=googlecloud&logoColor=white" /> <img src="https://img.shields.io/badge/Vertex%20AI-4285F4?style=flat-square&logo=googlecloud&logoColor=white" /> <img src="https://img.shields.io/badge/AWS%20Bedrock-FF9900?style=flat-square" /> <img src="https://img.shields.io/badge/LiteLLM-2B2B2B?style=flat-square" /> <img src="https://img.shields.io/badge/RAG-0A66C2?style=flat-square" /> <img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white" /> <img src="https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square" /> <img src="https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white" /> </p>

**📚 Familiar with LLMs**
<p align="left"> <img src="https://img.shields.io/badge/GPT-005571?style=flat-square&logo=openai&logoColor=white" /> <img src="https://img.shields.io/badge/BERT-1F425F?style=flat-square&logo=google&logoColor=white" /> <img src="https://img.shields.io/badge/LLaMA-FF4500?style=flat-square&logo=meta&logoColor=white" /> <img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white" /> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" /> <img src="https://img.shields.io/badge/Qwen-615CED?style=flat-square" /> </p>

<br />

## 🚀 Interests
- Building scalable backend systems.
- Developing cloud-native applications.
- Exploring Large Language Models (LLMs) and their applications.

## 📫 Connect With Me!
Feel free to connect - I'm always excited to collaborate or discuss interesting projects!

Linkedin - https://www.linkedin.com/in/atharva-vichare-68739a213

<br />

## 🌃 Contribution city

<img src="assets/contribution-city.svg" width="100%" alt="An isometric night skyline built from my GitHub contributions: one building per day of the last year, taller and brighter for busier days." />

<p><sub>One building per day of the last year: height and colour track that day's contributions, empty plots are days off. Redrawn nightly by a <a href="/.github/workflows/contribution-city.yml">GitHub Action</a>.</sub></p>

<br />

<p align="center"><sub>☾ built by day · shipped by night</sub></p>
