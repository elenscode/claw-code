# Claw Code Harness Turn Sequence

This diagram shows the runtime path for a typical single turn in the Rust harness: user input enters the CLI, the runtime updates session state, the model responds with text or tool calls, permissions and hooks gate tool execution, and results are fed back into the conversation loop.

Primary code references:

- [`rust/crates/rusty-claude-cli/src/main.rs`](../rust/crates/rusty-claude-cli/src/main.rs)
- [`rust/crates/runtime/src/conversation.rs`](../rust/crates/runtime/src/conversation.rs)
- [`rust/crates/runtime/src/permissions.rs`](../rust/crates/runtime/src/permissions.rs)
- [`rust/crates/tools/src/lib.rs`](../rust/crates/tools/src/lib.rs)

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant CLI as claw CLI
    participant Runtime as ConversationRuntime
    participant Session as Session
    participant API as API Client
    participant Model as Provider API
    participant Hooks as Hook Runner
    participant Policy as Permission Policy
    participant Tools as Tool Registry
    participant MCP as MCP Runtime
    participant Plugin as Plugin Runtime

    User->>CLI: prompt or REPL input
    CLI->>Runtime: run_turn(user_input)
    Runtime->>Session: append user message
    Runtime->>API: stream(request with system prompt + session history)
    API->>Model: send provider request
    Model-->>API: streaming assistant output
    API-->>Runtime: assistant message
    Runtime->>Session: append assistant message

    alt assistant returns plain text only
        Runtime-->>CLI: turn summary + output
        CLI-->>User: rendered response
    else assistant includes tool calls
        loop for each tool call
            Runtime->>Hooks: pre-tool hook
            Hooks-->>Runtime: updated input or deny/cancel
            Runtime->>Policy: authorize(tool, input)

            alt permission denied
                Policy-->>Runtime: deny
                Runtime->>Session: append tool_result error
            else permission allowed
                Policy-->>Runtime: allow
                Runtime->>Tools: execute tool

                alt built-in file or bash tool
                    Tools-->>Runtime: tool result
                else MCP-backed tool
                    Tools->>MCP: dispatch request
                    MCP-->>Tools: MCP result
                    Tools-->>Runtime: tool result
                else plugin-provided tool
                    Tools->>Plugin: dispatch request
                    Plugin-->>Tools: plugin result
                    Tools-->>Runtime: tool result
                end

                Runtime->>Hooks: post-tool hook
                Hooks-->>Runtime: post-hook status
                Runtime->>Session: append tool result
            end
        end

        Runtime->>API: continue loop with updated session
        API->>Model: follow-up request including tool results
        Model-->>API: final assistant response
        API-->>Runtime: final assistant message
        Runtime->>Session: append final assistant message
        Runtime-->>CLI: turn summary + usage
        CLI-->>User: rendered final response
    end
```
