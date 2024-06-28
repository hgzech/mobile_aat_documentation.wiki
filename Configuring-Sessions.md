```markdown
# Configuring Sessions

Sessions group tasks together and are defined in the `sessions.json` file. Each session can include multiple tasks.

## Session Parameters

- **name**: The name of the session.
- **tasks**: The tasks included in the session.

## Example (sessions.json)

```json
{
  "single_session": {
    "name": "Single Session",
    "tasks": [
      "pull_alcohol_aat"
    ]
  }
}
