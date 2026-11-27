This is a Docker Sandbox mixin kit (v3) that provides Microsoft Visual Studio Code.

It does *not* start VSCode Server for you, but it does register a port publication, by default 4200. You are expected to start VSCode Server on this port only.

The network policy whitelists relevant VSCode CDNs.

## Usage

Add me to your Docker Sandbox allowed sources, like this:

```bash
sbx settings set kit.allowedSources '["docker.io/","dhi.io/","github.com/FooBarWidget/"]'
```

Then in your `sbxenv.yaml`:

```yaml
kits:
  # Replace 'v1.0.0' with the latest Git tag
  - source: "git+https://github.com/FooBarWidget/docker-sandbox-vscode-mixin-kit.git#ref=v1.0.0"
    args:
      port: 4200 # is also the default
```
