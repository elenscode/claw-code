# Claw Code Harness Architecture Flowchart

This diagram summarizes the implemented Rust harness architecture centered on the `claw` CLI, runtime loop, tool system, and external integrations.

Primary code references:

- [`rust/crates/rusty-claude-cli/src/main.rs`](../rust/crates/rusty-claude-cli/src/main.rs)
- [`rust/crates/runtime/src/lib.rs`](../rust/crates/runtime/src/lib.rs)
- [`rust/crates/runtime/src/conversation.rs`](../rust/crates/runtime/src/conversation.rs)
- [`rust/crates/tools/src/lib.rs`](../rust/crates/tools/src/lib.rs)

```mermaid
flowchart LR
    U["User / Automation"] --> CLI["claw CLI<br/>rusty-claude-cli"]
    CLI --> CMD["commands crate<br/>slash commands / help / command surface"]
    CLI --> RT["runtime crate<br/>ConversationRuntime / session / policy / MCP / sandbox"]
    CLI --> PL["plugins crate<br/>plugin registry / install / enable / hooks"]
    CLI --> TEL["telemetry crate<br/>usage / trace payloads"]

    RT --> CONV["Conversation Loop<br/>push user msg -> call model -> inspect tool calls -> execute tools -> append results"]
    CONV --> API["api crate<br/>Anthropic / OpenAI-compatible provider clients<br/>SSE / OAuth / request types"]
    CONV --> TOOLREG["tools crate<br/>GlobalToolRegistry / tool dispatch"]
    CONV --> SESS["Session State<br/>messages / resume / compaction / usage"]
    CONV --> PERM["Permission Policy<br/>permission mode / enforcer / prompts"]
    CONV --> HOOK["Hooks / Recovery / Worker Boot"]
    CONV --> MCPRT["MCP Runtime<br/>server manager / stdio client / lifecycle"]

    TOOLREG --> FILE["Built-in file tools<br/>read / write / edit / glob / grep"]
    TOOLREG --> BASH["Execution tools<br/>bash / shell surfaces"]
    TOOLREG --> WEB["Network-style tools<br/>web search / fetch"]
    TOOLREG --> TASK["Runtime-backed tools<br/>task / team / cron / LSP / agent"]
    TOOLREG --> MCPTOOLS["MCP-exposed tools"]
    TOOLREG --> PLUGTOOLS["Plugin tools"]

    FILE --> PERM
    BASH --> PERM
    TASK --> PERM
    MCPTOOLS --> MCPRT
    PLUGTOOLS --> PL

    API --> PROVIDER["Model Providers / Remote APIs"]
    MCPRT --> MCPSRV["External MCP Servers"]
    PL --> BUNDLED["Bundled / Installed Plugins"]
    TEL --> CLI

    PY["Python src/ + tests<br/>reference / audit workspace<br/>not primary runtime"] -. reference only .-> CLI
```
