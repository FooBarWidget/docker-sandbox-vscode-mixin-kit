This is a Docker Sandbox mixin kit (v3) that provides Microsoft Visual Studio Code.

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
```
