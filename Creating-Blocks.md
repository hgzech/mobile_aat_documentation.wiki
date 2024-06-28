# Creating Blocks

Blocks are segments of the task that contain specific instructions and stimuli. They are defined in the `blocks.json` file.

## Block Parameters

- **instructions**: Instructions for the participant.
- **pull**: Stimuli to be pulled (approached). Contains:
  - **from**: The stimulus set from which to select stimuli.
  - **pick**: The number of stimuli to select from the specified set.
  - **repeat** (optional): The number of times to repeat the selected stimuli within the block.
- **push**: Stimuli to be pushed (avoided). Contains the same structure as `pull`.
- **give_feedback**: Whether to give feedback after each trial (`true` or `false`).
- **non_repeat**: Ensures certain stimuli are not repeated within the same session. Specifies other blocks whose stimuli should not overlap with the current block's stimuli.

## Example (blocks.json)

```json
{
  "practice_pull_alcohol_1": {
    "instructions": "In this first part, we ask you to <b>pull alcohol</b> toward yourself and to <b>push other objects</b> away from yourself. You will now begin some practice trials. Please react as fast as possible.",
    "pull": {
      "stimuli": [
        {
          "from": "practice_alcohol",
          "pick": 2
        }
      ]
    },
    "push": {
      "stimuli": [
        {
          "from": "practice_rocks",
          "pick": 2
        }
      ]
    },
    "give_feedback": true
  },
  "pull_alcohol_1": {
    "instructions": "Now comes the real game. Again, we ask you to <b>pull alcohol</b> toward yourself and to <b>push other objects</b> away from yourself. Please react as fast as possible.",
    "pull": {
      "stimuli": [
        {
          "from": "alcohol",
          "pick": 5,
          "repeat": 2
        }
      ]
    },
    "push": {
      "stimuli": [
        {
          "from": "rocks",
          "pick": 5,
          "repeat": 2
        }
      ]
    },
    "give_feedback": false,
    "non_repeat": [
      "pull_alcohol_2",
      "push_alcohol_1",
      "push_alcohol_2"
    ]
  }
}
