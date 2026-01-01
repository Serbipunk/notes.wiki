## configure python

https://code.visualstudio.com/docs/python/environments


## python settings.json

```json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/venv/bin/python",
  "python.terminal.activateEnvironment": true,
  "terminal.integrated.env.linux": {
    "VIRTUAL_ENV": "${workspaceFolder}/venv",
    "PATH": "${workspaceFolder}/venv/bin:${env:PATH}"
  }
}
```