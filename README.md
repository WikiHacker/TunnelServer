# TunnelServer - Complete User Guide

## Quick Reference

### 1. Generate Configuration
```bash
# Generate server config
.\build\generate-key.exe config\server-config.yaml server

# Generate client config
.\build\generate-key.exe config\client-config.yaml client
```

### 2. Run the Application
```bash
# Server (Windows)
.\build\tunnelserver.exe -server -config=config\server-config.yaml

# Client (Windows)
.\build\tunnelserver.exe -config=config\client-config.yaml

# Server (Linux)
./tunnelserver -server -config=config/server-config.yaml

# Client (Linux)
./tunnelserver -config=config/client-config.yaml
```

## Configuration Quick Start

### Server Configuration
```yaml
mode: "server"
p2p:
  enabled: true
  listen_port: 9000
  enable_ipv6: true
proxy:
  listen_address: "0.0.0.0:8080"
  type: "http"
  enable_ipv6: true
dns:
  servers:
    - "8.8.8.8:53"
    - "1.1.1.1:53"
logging:
  level: "info"
  file: "tunnel-server.log"
```

### Client Configuration
```yaml
mode: "client"
p2p:
  enabled: true
  listen_port: 9001
  peer_address: "SERVER_IP:9000/SERVER_PEER_ID"  # UPDATE THIS
  enable_ipv6: false
proxy:
  listen_address: "127.0.0.1:8080"
  type: "http"
  enable_ipv6: false
dns:
  servers:
    - "8.8.8.8:53"
    - "1.1.1.1:53"
logging:
  level: "info"
  file: "tunnel-client.log"
```

## Key Features

### IPv6 Support
- **Enable IPv6 Listening**: `p2p.enable_ipv6: true`
- **Enable IPv6 Connections**: `proxy.enable_ipv6: true`
- **Prefer IPv6 Addresses**: `proxy.prefer_ipv6: true`

### DNS Configuration
- **Custom DNS Servers**: Add to `dns.servers` list
- **DNS Caching**: `dns.cache_enabled: true`
- **Cache TTL**: `dns.cache_ttl: 300` (5 minutes)

### Instance Management
- **Single Instance per Config**: Prevents conflicts
- **Lock File**: `<logfile>.lock` tracks running instances
- **Error Message**: "Another instance is already running with this config"

## Common Tasks

### 1. Start a Server
```bash
# Windows GUI
.\build\tunnelserver.exe -server -config=config\server-config.yaml

# Linux Headless
./tunnelserver -server -config=config/server-config.yaml

# Linux as Service
sudo systemctl start tunnelserver.service
```

### 2. Start a Client
```bash
# Windows GUI
.\build\tunnelserver.exe -config=config\client-config.yaml

# Linux Headless
./tunnelserver -config=config/client-config.yaml

# Linux in Background
nohup ./tunnelserver -config=config/client-config.yaml > client.log 2>&1 &
```

### 3. Configure Applications
- **System Proxy**: `127.0.0.1:8080`
- **Browser**: Settings → Network → Manual proxy
- **Command Line**: `curl --proxy http://127.0.0.1:8080 http://example.com`

### 4. Check Status
```bash
# Windows: Check system tray icon
# Linux: Check logs
tail -f /var/log/tunnelserver/tunnel-server.log

# Check running instances
ps aux | grep tunnelserver

# Check lock files
ls -la *.lock
```

### 5. Stop the Application
```bash
# Windows: Right-click system tray → Quit
# Linux: Kill process
pkill tunnelserver

# Linux Service
sudo systemctl stop tunnelserver.service
```

## Troubleshooting Checklist

### Connection Issues
1. ✅ Verify server IP and peer ID in client config
2. ✅ Check firewall (ports 9000 and 8080)
3. ✅ Ensure server is running in server mode
4. ✅ Check server logs for errors
5. ✅ Test network connectivity

### IPv6 Issues
1. ✅ Verify network supports IPv6
2. ✅ Check `enable_ipv6` settings
3. ✅ Test with IPv4 first (`enable_ipv6: false`)
4. ✅ Check IPv6 firewall rules

### DNS Issues
1. ✅ Check `dns.servers` configuration
2. ✅ Test DNS servers: `dig @8.8.8.8 google.com`
3. ✅ Try different DNS servers
4. ✅ Enable debug logging

### Instance Lock Issues
1. ✅ Delete lock file: `rm tunnel.log.lock`
2. ✅ Check for running instances: `ps aux | grep tunnelserver`
3. ✅ Use different config file
4. ✅ Use different log file name

## Configuration Examples

### Basic Server
```yaml
mode: "server"
p2p:
  enabled: true
  listen_port: 9000
proxy:
  listen_address: "0.0.0.0:8080"
  type: "http"
logging:
  level: "info"
  file: "tunnel-server.log"
```

### Advanced Server with IPv6/DNS
```yaml
mode: "server"
p2p:
  enabled: true
  listen_port: 9000
  enable_ipv6: true
proxy:
  listen_address: "0.0.0.0:8080"
  type: "http"
  enable_ipv6: true
  prefer_ipv6: false
dns:
  servers:
    - "8.8.8.8:53"
    - "1.1.1.1:53"
    - "9.9.9.9:53"
  cache_enabled: true
  cache_ttl: 300
logging:
  level: "info"
  file: "/var/log/tunnelserver/tunnel-server.log"
```

### Basic Client
```yaml
mode: "client"
p2p:
  enabled: true
  listen_port: 9001
  peer_address: "192.168.1.100:9000/12D3KooWExamplePeerID"
proxy:
  listen_address: "127.0.0.1:8080"
  type: "http"
logging:
  level: "info"
  file: "tunnel-client.log"
```

### Advanced Client with IPv6
```yaml
mode: "client"
p2p:
  enabled: true
  listen_port: 9001
  peer_address: "[2001:db8::1]:9000/12D3KooWExamplePeerID"
  enable_ipv6: true
proxy:
  listen_address: "127.0.0.1:8080"
  type: "http"
  enable_ipv6: true
  prefer_ipv6: true
dns:
  servers:
    - "1.1.1.1:53"
    - "2606:4700:4700::1111:53"  # Cloudflare IPv6 DNS
  cache_enabled: true
  cache_ttl: 300
logging:
  level: "debug"
  file: "tunnel-client.log"
```

## Command Reference

### tunnelserver
```
Usage:
  tunnelserver [options]

Options:
  -config string
        Path to configuration file (default "config/config.yaml")
  -help
        Show help
  -server
        Run in server mode
```

### generate-key
```
Usage:
  generate-key.exe <config-file> <mode>

Arguments:
  config-file: Output configuration file path
  mode: "server" or "client"

Examples:
  generate-key.exe server-config.yaml server
  generate-key.exe client-config.yaml client
```

## Platform-Specific Notes

### Windows
- Runs with system tray GUI
- Use `tunnelserver.exe`
- Configuration: `config\*.yaml`
- Logs: `tunnel.log` (configurable)

### Linux
- Runs headless (no GUI)
- Use `tunnelserver-linux-amd64` or `tunnelserver-linux-arm64`
- Configuration: `/etc/tunnelserver/*.yaml`
- Logs: `/var/log/tunnelserver/*.log`
- Service: `systemctl`

### macOS
- Runs headless (no GUI)
- Use `tunnelserver-macos-amd64` or `tunnelserver-macos-arm64`
- Configuration: `~/.config/tunnelserver/*.yaml`
- Service: `launchctl`

## Security Best Practices

1. **Use Strong Keys**: Generate with `generate-key.exe`
2. **Firewall**: Only expose necessary ports (9000, 8080)
3. **Non-Root User**: Run as dedicated user on Linux
4. **Regular Updates**: Keep application updated
5. **Log Monitoring**: Regularly check logs
6. **Network Isolation**: Run in isolated network if possible

## Performance Tips

1. **Server Location**: Choose geographically close server
2. **Bandwidth**: Ensure sufficient upload bandwidth
3. **DNS Caching**: Enable for faster resolution
4. **Connection Limits**: Adjust based on usage
5. **Log Level**: Use "info" in production

## Getting Help

### Check Logs
```bash
# Windows
type tunnel.log

# Linux
tail -f /var/log/tunnelserver/tunnel-server.log

# All platforms (debug mode)
# Set logging.level: "debug" in config
```

### Common Error Messages
- **"Another instance is already running with this config"**: Delete lock file or use different config
- **"Connection refused"**: Check server IP, port, and firewall
- **"Failed to resolve hostname"**: Check DNS configuration
- **"Address already in use"**: Port conflict, change port or kill existing process

### Resources
- **README.md**: Overview and quick start
- **GUIDE.md**: Complete user guide
- **LINUX_USAGE_GUIDE.md**: Linux-specific instructions
- **Configuration Files**: Well-documented examples in `config/` directory
