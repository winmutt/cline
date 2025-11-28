# Cline Protobuf Development Guide

This guide outlines how to add new gRPC endpoints for communication between the webview (frontend) and the extension host (backend), including CLI-specific patterns.

## Overview

Cline uses [Protobuf](https://protobuf.dev/) to define a strongly-typed API, ensuring efficient and type-safe communication. All definitions are in the `/proto` directory. The compiler and plugins are included as project dependencies, so no manual installation is needed.

## Key Concepts & Best Practices

-   **File Structure**: Each feature domain should have its own `.proto` file (e.g., `account.proto`, `task.proto`, `cli.proto`).
-   **Message Design**:
    -   For simple, single-value data, use the shared types in `proto/common.proto` (e.g., `StringRequest`, `Empty`, `Int64Request`). This promotes consistency.
    -   For complex data structures, define custom messages within the feature's `.proto` file (see `task.proto` for examples like `NewTaskRequest`).
-   **Naming Conventions**:
    -   Services: `PascalCaseService` (e.g., `AccountService`, `CliService`).
    -   RPCs: `camelCase` (e.g., `accountEmailIdentified`, `cliExecuteTask`).
    -   Messages: `PascalCase` (e.g., `StringRequest`, `CliTaskRequest`).
-   **Streaming**: For server-to-client streaming, use the `stream` keyword on the response type. See `subscribeToAuthCallback` in `account.proto` for an example.

---

## 4-Step Development Workflow

Here's how to add a new RPC, using `cliExecuteTask` as an example.

### 1. Define the RPC in a `.proto` File

Add your service method to the appropriate file in the `proto/` directory.

**File: `proto/cli.proto`**
```proto
service CliService {
  // Execute a task from CLI
  rpc cliExecuteTask(CliTaskRequest) returns (CliTaskResponse);
  
  // Get CLI configuration
  rpc cliGetConfig(CliConfigRequest) returns (CliConfigResponse);
  
  // List MCP servers for CLI
  rpc cliListMcpServers(CliMcpRequest) returns (CliMcpResponse);
}
```

**File: `proto/cli.proto`**
```proto
message CliTaskRequest {
  string task = 1;
  string mode = 2;
  string file = 3;
}

message CliTaskResponse {
  string result = 1;
  repeated string messages = 2;
  string taskId = 3;
}

message CliConfigRequest {
  string key = 1;
}

message CliConfigResponse {
  string value = 1;
  map<string, string> config = 2;
}

message CliMcpRequest {
  string serverId = 1;
}

message CliMcpResponse {
  string serverName = 1;
  string status = 2;
  repeated string tools = 3;
}
```

### 2. Compile Definitions

After editing a `.proto` file, regenerate the TypeScript code. From the project root, run:
```bash
npm run protos
```
This command compiles all `.proto` files and outputs the generated code to `src/generated/` and `src/shared/`. Do not edit these generated files manually.

### 3. Implement the Backend Handler

Create the RPC implementation in the backend. Handlers are located in `src/core/controller/[service-name]/`.

**File: `src/core/controller/cli/cliExecuteTask.ts`**
```typescript
import { Controller } from ".."
import { CliTaskRequest, CliTaskResponse } from "../../../shared/proto/cli"

/**
 * Executes a CLI task
 * @param controller The controller instance
 * @param request The request containing the task details
 * @returns CliTaskResponse with result and messages
 */
export async function cliExecuteTask(controller: Controller, request: CliTaskRequest): Promise<CliTaskResponse> {
    // Handle task execution through controller
    const result = await controller.executeTask(request.task, request.mode, request.file)
    
    return CliTaskResponse.create({
        result: result.result,
        messages: result.messages || [],
        taskId: result.taskId || "",
    })
}
```

**File: `src/core/controller/cli/cliGetConfig.ts`**
```typescript
import { Controller } from ".."
import { CliConfigRequest, CliConfigResponse } from "../../../shared/proto/cli"

/**
 * Gets CLI configuration
 * @param controller The controller instance
 * @param request The request containing config key or empty for all
 * @returns CliConfigResponse with config values
 */
export async function cliGetConfig(controller: Controller, request: CliConfigRequest): Promise<CliConfigResponse> {
    const config = await controller.getConfig(request.key)
    
    return CliConfigResponse.create({
        value: config.value || "",
        config: config.config || new Map(),
    })
}
```

### 4. Call the RPC from CLI

Call the new RPC from CLI commands. The generated client makes this simple.

**File: `cli/pkg/hostbridge/cli_client.go`**
```go
// CLI host bridge client
import (
    "cline/pkg/generated/proto/cli"
    "cline/pkg/hostbridge"
)

type CliClient struct {
    client hostbridge.HostBridgeServiceClient
}

func NewCliClient(client hostbridge.HostBridgeServiceClient) *CliClient {
    return &CliClient{client: client}
}

func (c *CliClient) ExecuteTask(task string) (*cli.CliTaskResponse, error) {
    response, err := c.client.CliExecuteTask(context.Background(), &cli.CliTaskRequest{
        Task: task,
        Mode: "act",
    })
    
    if err != nil {
        return nil, err
    }
    
    return response, nil
}
```

**File: `cli/cmd/cline/commands/task.go`**
```go
// CLI task command implementation
import (
    "cline/pkg/hostbridge"
    "cline/pkg/cli"
    "github.com/spf13/cobra"
)

func NewTaskCommand(client *hostbridge.Client) *cobra.Command {
    return &cobra.Command{
        Use:   "task [description]",
        Short: "Create a new task from CLI",
        Args:  cobra.MaximumNArgs(1),
        Run: func(cmd *cobra.Command, args []string) {
            task := args[0]
            result, err := client.ExecuteTask(task)
            if err != nil {
                fmt.Printf("Error: %v\n", err)
                return
            }
            fmt.Printf("Result: %s\n", result.Result)
        },
    }
}
```

**File: `cli/cmd/cline/commands/config.go`**
```go
// CLI config command implementation
import (
    "cline/pkg/hostbridge"
    "github.com/spf13/cobra"
)

func NewConfigCommand(client *hostbridge.Client) *cobra.Command {
    return &cobra.Command{
        Use:   "config",
        Short: "Manage Cline configuration from CLI",
        Run: func(cmd *cobra.Command, args []string) {
            config, err := client.GetConfig()
            if err != nil {
                fmt.Printf("Error getting config: %v\n", err)
                return
            }
            fmt.Printf("Current config: %v\n", config)
        },
    }
}
```
