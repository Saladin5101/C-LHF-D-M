# C-LHF&D-M Configuration File Handling

## Overview

C-LHF&D-M uses an INI-formatted configuration file to manage various settings. This file is created automatically upon the first run and is stored at `~/.clhfm/config.ini`.

## Configuration File Location

```bash
~/.clhfm/config.ini       # Main configuration file (created automatically)
~/.clhfm/                 # Configuration directory
├── packages/             # Installed packages
├── cache/                # Package cache
├── registry/             # Package registry
└── config.ini            # Configuration file
```

## Configuration Management Commands

### Display Current Configuration

```bash
clhfm config show
```

Example output:
```
=== Current Configuration ===
Registry URL:        https://saladin510-orangeyouhome-erath.online
Timeout:             30 seconds
Max Concurrent Ops:  32
Config Directory:    /home/user/.clhfm
Packages Directory:  /home/user/.clhfm/packages
Cache Directory:     /home/user/.clhfm/cache
Registry Directory:  /home/user/.clhfm/registry
```

### Retrieve a Specific Configuration Parameter

```bash
clhfm config get registry_url
clhfm config get connection_timeout
clhfm config get max_concurrent_ops
```

### Set a Configuration Parameter

```bash
# Modify the Registry URL
clhfm config set registry_url https://new-registry.example.com

# Modify the connection timeout (in seconds)
clhfm config set connection_timeout 60

# Modify the maximum number of concurrent operations
clhfm config set max_concurrent_ops 64
```

### Initialize Default Configuration

```bash
clhfm config init
```

This command creates the configuration file or resets it to its default values. ## Configuration File Format

The configuration file uses the INI format and consists of the following sections:

```ini
# Registry Configuration
[registry]
registry_url=https://saladin510-orangeyouhome-erath.online
connection_timeout=30

# Performance Settings
[performance]
max_concurrent_ops=32

# Directory Configuration (usually set automatically)
[directories]
packages_dir=/home/user/.clhfm/packages
cache_dir=/home/user/.clhfm/cache
registry_dir=/home/user/.clhfm/registry
```

## Configuration Parameters in Detail

### Registry Configuration

| Parameter | Type | Default Value | Description |
|-----------|------|---------------|-------------|
| registry_url | String | https://saladin510-orangeyouhome-erath.online | URL of the package registry |
| connection_timeout | Integer | 30 | HTTP connection timeout (in seconds) |

### Performance Configuration

| Parameter | Type | Default Value | Description |
|-----------|------|---------------|-------------|
| max_concurrent_ops | Integer | 32 | Maximum number of concurrent operations (utilizing a lock-free architecture) |

### Directory Configuration

| Parameter | Type | Default Value | Description |
|-----------|------|---------------|-------------|
| packages_dir | String | ~/.clhfm/packages | Directory for storing installed packages |
| cache_dir | String | ~/.clhfm/cache | Directory for package caching |
| registry_dir | String | ~/.clhfm/registry | Directory for the package registry |

## Common Scenarios

### Scenario 1: Switching to a Custom Registry

```bash
# View the current registry URL
$ clhfm config get registry_url
https://saladin510-orangeyouhome-erath.online

# Switch to a local registry
$ clhfm config set registry_url http://localhost:8080/registry

# Verify the changes
$ clhfm config get registry_url
http://localhost:8080/registry
```

### Scenario 2: Optimizing Performance for High Concurrency

```bash
# Increase the concurrency limit when performing a large number of simultaneous installations
$ clhfm config set max_concurrent_ops 128

# Verify
$ clhfm config get max_concurrent_ops
128
```

### Scenario 3: Adjusting Network Timeouts

If the network is slow, you can increase the timeout duration:

```bash
clhfm config set connection_timeout 60
```

### Scenario 4: Viewing All Configurations

```bash
$ clhfm config show

=== Current Configuration ===
Registry URL:        https://saladin510-orangeyouhome-erath.online
Timeout:             30 seconds
Max Concurrent Ops:  32
Config Directory:    /home/user/.clhfm
Packages Directory:  /home/user/.clhfm/packages
Cache Directory:     /home/user/.clhfm/cache
Registry Directory:  /home/user/.clhfm/registry
```

## Configuration File Example

See `config/config.ini.example` for a complete example. ## Automatic Configuration Management

- **First Run**: Automatically creates `~/.clhfm/config.ini`.
- **If Missing**: Uses built-in default values.
- **Manual Modification**: Edit the `~/.clhfm/config.ini` file directly.
- **Command-Line Modification**: Use the `clhfm config set` command.

## Configuration File Path Resolution

The system determines the configuration directory based on the following priority:

1. The `.clhfm` directory under the `$HOME` environment variable.
2. If `$HOME` is not set, the user's home directory is retrieved via `getpwuid()`.
3. As a final fallback, it defaults to `/tmp/.clhfm`.

## Configuration Notes

- **Registry URL**: Must be a valid URL; supports both HTTP and HTTPS.
- **Timeout**: Specified in seconds; a recommended range is 10–300.
- **Max Concurrent Ops**: Subject to system file descriptor limits; it is recommended not to exceed 1024.
- **Comments**: Lines beginning with `#` or `;` are treated as comments.

## Configuration Hot-Reloading

Configuration parameters are loaded at the following times:

1. **Program Startup**: `config.ini` is loaded automatically.
2. **Command-Line Updates**: Changes take effect immediately and are saved to the file.
3. **Manual Editing**: Changes are loaded upon the next program execution.

## Troubleshooting Configuration Issues

If you encounter issues with your configuration file, you can:

1. Delete the configuration file: `rm ~/.clhfm/config.ini`
2. Re-initialize: `clhfm config init`
3. View the current configuration: `clhfm config show`

## Configuration Optimization Suggestions

### For Development Environments
```bash
clhfm config set max_concurrent_ops 16
clhfm config set connection_timeout 30
```

### For CI/CD Environments
```bash
clhfm config set max_concurrent_ops 64
clhfm config set connection_timeout 10
```

### For Production Environments
```bash
clhfm config set max_concurrent_ops
``` 32
clhfm config set connection_timeout 60
```

## Future Extensions

Planned configuration features:

- [ ] Support for multiple registries (fallback mechanism)
- [ ] Mirror configuration
- [ ] Toggle for package signature verification
- [ ] Log level configuration
- [ ] Cache policy configuration
- [ ] Proxy settings