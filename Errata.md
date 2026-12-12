## When this branch is exposed as a submodule

Adjust the `.devcontainer/devcontainer.json` or open as solo clone.

```json
"workspaceMount": "source=${localWorkspaceFolder}/..,target=/workspaces,type=bind",
"workspaceFolder": "/workspaces/${localWorkspaceFolderBasename}"
```