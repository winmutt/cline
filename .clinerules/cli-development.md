# Cline CLI Development Guide

This guide outlines the architecture and development practices for the Cline CLI, which provides command-line interface access to Cline's core functionality and integrates with the VSCode extension through the host bridge pattern.

## Overview

The Cline CLI is a Go-based command-line application that serves as the frontend for Cline's core features, providing a terminal interface to interact with AI models and tools. It shares the same core extension functionality as the VSCode extension but through different communication channels.

## Architecture Overview

The CLI follows a similar architecture pattern to the VSCode extension but with a focus on terminal-based interactions:

```mermaid
graph TB
    subgraph CLIFrontend[CLI Frontend]
        CLIApp[CLI Main App<br/>cli/cmd/cline/main.go]
        CLICommands[CLI Commands<br/>cli/cmd/cline/commands/]
        CLITerminal[Terminal Interface]
    end

    subgraph HostBridge[Host Bridge Layer]
        HostBridgeClient[Host Bridge Client<br/>cli/pkg/hostbridge/]
        HostBridgeServer[Host Bridge Server<br/>src/hosts/]
    end

    subgraph CoreExtension[Core Extension]
        ExtensionEntry[Extension Entry<br/>src/extension.ts]
        Controller[Controller<br/>src/core/controller/index.ts]
        Task[Task<br/>src/core/task/index.ts]
        GlobalState[VSCode Global State]
        SecretsStorage[VSCode Secrets Storage]
    end

    subgraph APIProviders[API Providers]
        AnthropicAPI[Anthropic]
        OpenRouterAPI[OpenRouter]
        BedrockAPI[AWS Bedrock]
        OtherAPIs[Other Providers]
    end

    CLIApp --> HostBridgeClient
    HostBridgeClient --> HostBridgeServer
    HostBridgeServer --> Controller
    Controller --> Task
    Task --> |API Requests| APIProviders
```

## Key Components

### 1. CLI Package Structure

```
cli/
├── cmd/
│   ├── cline/           # Main CLI command
│   └── cline-host/      # Host bridge server
├── pkg/
│   ├── cli/             # CLI business logic
│   ├── common/          # Shared common types
│   ├── generated/       # Generated protobuf code
│   └── hostbridge/      # Host bridge communication layer
└── README.md            # CLI documentation
```

### 2. Host Bridge Communication

The CLI uses the same host bridge pattern as the VSCode extension for communication with the core extension:

- **Host Bridge Client**: Located in `cli/pkg/hostbridge/` - handles CLI-to-extension communication
- **Host Bridge Server**: Located in `src/hosts/` - runs in the extension host and handles communication
- **Protobuf Definitions**: Shared communication protocol in `proto/` directory

### 3. Core CLI Structure

The main CLI entry point is in `cli/cmd/cline/main.go` and includes:

```go
// CLI main entry point
func main() {
    // Initialize host bridge client
    client := hostbridge.NewClient()
    
    // Create command root
    rootCmd := &cobra.Command{
        Use:   "cline",
        Short: "Cline CLI - AI assistance from the terminal",
        Long:  "Cline CLI provides terminal-based access to AI features and tools",
    }
    
    // Add commands
    rootCmd.AddCommand(NewTaskCommand(client))
    rootCmd.AddCommand(NewConfigCommand(client))
    rootCmd.AddCommand(NewMcpCommand(client))
    
    // Execute
    if err := rootCmd.Execute(); err != nil {
        fmt.Println(err)
        os.Exit(1)
    }
}
```

## CLI Development Patterns

### 1. Command Structure

CLI commands follow the Cobra pattern:

```go
// Example command
func NewTaskCommand(client *hostbridge.Client) *cobra.Command {
    return &cobra.Command{
        Use:   "task [description]",
        Short: "Create a new task",
        Args:  cobra.MaximumNArgs(1),
        Run: func(cmd *cobra.Command, args []string) {
            // Command logic here
            task := args[0]
            result, err := client.ExecuteTask(task)
            if err != nil {
                fmt.Printf("Error: %v\n", err)
                return
            }
            fmt.Printf("Result: %s\n", result)
        },
    }
}
```

### 2. Configuration Management

The CLI uses the same configuration patterns as the VSCode extension:

```go
// CLI config management
func NewConfigCommand(client *hostbridge.Client) *cobra.Command {
    cmd := &cobra.Command{
        Use:   "config",
        Short: "Manage Cline configuration",
        Run: func(cmd *cobra.Command, args []string) {
            // Use hostbridge client to interact with extension config
            config, err := client.GetConfig()
            if err != nil {
                fmt.Printf("Error getting config: %v\n", err)
                return
            }
            // Display config
            fmt.Printf("Current config: %v\n", config)
        },
    }
    return cmd
}
```

### 3. Error Handling

Consistent error handling follows the same patterns:

```go
// Error handling in CLI
func handleCLIError(err error) {
    if err != nil {
        // Log error to stderr
        fmt.Fprintf(os.Stderr, "Cline CLI Error: %v\n", err)
        
        // Handle specific error types
        var apiErr *APIError
        if errors.As(err, &apiErr) {
            fmt.Fprintf(os.Stderr, "API Error: %v\n", apiErr.Message)
        }
        
        // Exit with appropriate code
        os.Exit(1)
    }
}
```

## Integration with Core Extension

### 1. Communication Layer

The CLI uses the host bridge for communication with the extension:

```go
// Host bridge usage example
type HostBridgeClient struct {
    connection *grpc.ClientConn
    service    hostbridge.HostBridgeServiceClient
}

func NewClient() *HostBridgeClient {
    // Connect to extension host bridge
    conn, err := grpc.Dial("localhost:50051", grpc.WithInsecure())
    if err != nil {
        panic(err)
    }
    
    return &HostBridgeClient{
        connection: conn,
        service:    hostbridge.NewHostBridgeServiceClient(conn),
    }
}

func (c *HostBridgeClient) ExecuteTask(task string) (string, error) {
    // Use gRPC to communicate with extension
    response, err := c.service.ExecuteTask(context.Background(), &hostbridge.TaskRequest{
        Task: task,
    })
    
    if err != nil {
        return "", err
    }
    
    return response.Result, nil
}
```

### 2. Shared Protobuf Definitions

All communication is based on shared protobuf definitions that are automatically generated:

```protobuf
// proto/hostbridge.proto
service HostBridgeService {
    rpc ExecuteTask(TaskRequest) returns (TaskResponse);
    rpc GetConfig(ConfigRequest) returns (ConfigResponse);
    rpc ListMcpServers(McpRequest) returns (McpResponse);
}

message TaskRequest {
    string task = 1;
    string mode = 2;
}

message TaskResponse {
    string result = 1;
    repeated string messages = 2;
}
```

## Development Workflow

### 1. Setting up CLI Development

To develop the CLI locally:

```bash
# Build CLI
cd cli
go build -o cline cmd/cline/main.go

# Install CLI
go install ./cmd/cline

# Build host bridge server
cd ..
npm run build:hostbridge
```

### 2. Testing CLI Commands

The CLI includes comprehensive testing patterns:

```go
// CLI command testing
func TestTaskCommand(t *testing.T) {
    // Test command execution
    cmd := NewTaskCommand(nil)
    
    // Test with valid input
    err := cmd.SetArgs([]string{"test task"})
    assert.NoError(t, err)
    
    // Test execution
    err = cmd.Execute()
    assert.NoError(t, err)
}
```

### 3. Debugging CLI

Debug CLI development using:

```bash
# Run CLI with debug output
cline --debug task "your task"

# Check configuration
cline config

# Test connection to extension
cline ping
```

## Best Practices

### 1. Command Design

- Follow Cobra command conventions
- Use descriptive help text
- Implement proper argument validation
- Provide clear error messages
- Support common flags like `--help`, `--version`, `--verbose`

### 2. Communication

- Always use the host bridge for extension communication
- Handle connection errors gracefully
- Implement retry logic for connection failures
- Follow protobuf patterns for all data exchange
- Use proper context for gRPC calls

### 3. Configuration

- Support environment variables for configuration
- Handle configuration file loading consistently
- Validate configuration before use
- Provide configuration defaults
- Support configuration hot-reloading

### 4. Error Handling

- Use consistent error types across CLI and extension
- Provide meaningful error messages to users
- Handle network errors and connection timeouts
- Implement proper logging
- Graceful degradation when extension is not available

## CLI Command Examples

### 1. Task Creation
```bash
# Create a new task
cline task "Create a React component for user login"

# Create task with file context
cline task "Add error handling to the API client" --file src/api/client.go
```

### 2. Configuration Management
```bash
# View current configuration
cline config

# Set API key
cline config set api-key "sk-..."

# Switch model
cline config set model "claude-3-5-sonnet"
```

### 3. MCP Management
```bash
# List MCP servers
cline mcp list

# Install MCP server
cline mcp install github.com/modelcontextprotocol/servers/tree/main/src/github

# Remove MCP server
cline mcp remove my-server
```

## Version Management

The CLI follows the same versioning strategy as the main extension:

- Version numbers are managed through `cli/package.json`
- Release process uses standard semantic versioning
- Development builds support `--debug` and `--verbose` flags
- Configuration includes version information in all commands

## Troubleshooting

### Common Issues

1. **Connection Errors**: Ensure extension host bridge server is running
2. **Authentication Issues**: Check API key configuration
3. **Network Problems**: Verify proxy settings in `.clineignore`
4. **Permission Errors**: Ensure proper file permissions

### Debug Commands

```bash
# Check CLI version
cline --version

# Test connection
cline ping

# Show debug info
cline debug info

# Clear cache
cline cache clear
