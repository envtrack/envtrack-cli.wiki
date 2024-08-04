# EnvTrack CLI Usage Guide

This guide provides an overview of how to use EnvTrack CLI to manage your development environments.

## Command Overview

EnvTrack CLI provides the following main commands:

- `envtrack organizations`: List and manage organizations
- `envtrack projects`: List and manage projects within an organization
- `envtrack environments`: List and manage environments within a project
- `envtrack variables`: List and manage variables within an environment

## Global Flags

- `--format, -f`: Specify the output format (json, yaml, csv)
- `--help, -h`: Display help for any command

## Basic Workflow

1. List Organizations:
   ```bash
   envtrack organizations
   ```

2. List Projects for an Organization:
   ```bash
   envtrack projects --organizationId <org-id>
   ```

3. List Environments for a Project:
   ```bash
   envtrack environments --organizationId <org-id> --projectId <project-id>
   ```

4. List Variables for an Environment:
   ```bash
   envtrack variables --organizationId <org-id> --projectId <project-id> --environmentId <env-id>
   ```

For detailed information on each command, please refer to the specific sections in this guide:

- [Organizations](Organizations)
- [Projects](Projects)
- [Environments](Environments)
- [Variables](Variables)