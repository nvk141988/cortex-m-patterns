# cortex-m-patterns

To run the container:

```bash
docker run -it --rm -v "${PWD}:/workspace" cortex-m-snippets /bin/bash
```

To build the container:

```bash
cd cortex-m-snippets
docker build -t cortex-m-snippets .devcontainer/
```

Or
```
Go to the Command Palette (Ctrl+Shift+P / Cmd+Shift+P)
Search for Tasks: Run Task
Select Start Dev Container
``` 

