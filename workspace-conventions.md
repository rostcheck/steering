---
description: Conventions for where to write temporary and scratch files during a session.
inclusion: auto
---

# Workspace Conventions

## Temp Files

Never write temporary or scratch files to `/tmp` (or other paths outside the workspace). Files outside the workspace require approval for read/write access, which blocks execution unnecessarily.

Instead:
- Write temp files inside the current project/workspace directory, in a `tmp/` subdirectory (create it if it doesn't exist, e.g. `mkdir -p tmp`).
- Prefer a project-local `tmp/` over the workspace root itself, to keep scratch output separate from real project files.
- This applies to command output redirection, intermediate script artifacts, downloaded files for inspection, and any other throwaway file needed mid-task.
- Clean up temp files when done, per the verification guidelines (don't leave scratch clutter behind), unless the user asks to keep them.
