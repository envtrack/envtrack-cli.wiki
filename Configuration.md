# EnvTrack CLI Configuration

EnvTrack CLI allows you to customize various settings to suit your workflow.

## Output Formats

You can specify the output format for any command using the `--format` or `-f` flag:

```bash
envtrack organizations --format yaml
```

Supported formats:
- json (default)
- yaml
- csv
- bash

## Default Settings

You can set default values for various options:

### Set Default Output Format

```bash
envtrack configure set default_format yaml
```

### Set API Endpoint

If you need to use a different API endpoint:

```bash
envtrack configure set api_endpoint https://your-custom-endpoint.com
```

## Configuration File

EnvTrack CLI stores its configuration in `~/.envtrack-cli/config.yaml`. You can manually edit this file, but it's recommended to use the `envtrack configure` command to make changes.

## Environment Variables

You can also use environment variables to override settings:

- `ENVTRACK_FORMAT`: Set the output format
- `ENVTRACK_API_ENDPOINT`: Set the API endpoint

Example:
```bash
ENVTRACK_FORMAT=csv envtrack organizations
```

For more advanced configuration options, please refer to our [Advanced Configuration](Advanced-Configuration) guide.