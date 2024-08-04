# Getting Started with EnvTrack CLI

This guide will help you install EnvTrack CLI and set up your initial configuration.

## Installation

Choose your preferred installation method:

### Using Go Install

```bash
go install github.com/envtrack/envtrack-cli/cmd/envtrack@latest
```

### Homebrew (macOS and Linux)

```bash
brew tap envtrack/tap
brew install envtrack
```

### Scoop (Windows)

```powershell
scoop bucket add yourbucket https://github.com/envtrack/scoop-bucket.git
scoop install envtrack
```

### Docker

```bash
docker pull envtrack/envtrack:latest
```

For more detailed installation instructions, see the [Installation](Installation) page.

## Authentication

Before using EnvTrack CLI, you need to authenticate with the EnvTrack service:

1. Obtain an authentication token from your EnvTrack service administrator.
2. Run the following command:

```bash
envtrack auth <your-auth-token>
```

3. Your authentication token will be securely stored for future use.

For more information on authentication, see the [Authentication](Authentication) page.

## Next Steps

- Learn about basic usage in our [Usage Guide](Usage-Guide)
- Configure your CLI preferences in [Configuration](Configuration)
- Explore available commands in the [API Reference](API-Reference)