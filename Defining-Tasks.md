```markdown
# Defining Tasks

Tasks are the specific activities participants will perform, such as AATs or questionnaires. They are defined in the `tasks.json` file.

## Task Parameters

- **type**: The type of task (e.g., "aat", "questionnaire").
- **blocks**: The blocks included in the task.

## Example (tasks.json)

```json
{
  "pull_alcohol_aat": {
    "id": "pull_alcohol_aat",
    "type": "aat",
    "blocks": [
      "practice_pull_alcohol_1",
      "pull_alcohol_1"
    ]
  },
  "questionnaire": {
    "type": "questionnaire",
    "questions": [
      {
        "text": "What's your age?",
        "type": {"format": "text_input"}
      }
    ]
  }
}
