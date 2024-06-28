# Folder Structure

This page describes the folder structure used for creating and running experiments in the mobile AAT.

## Overview

The folder structure organizes all the necessary files for defining and running the experiments. Below is an overview of the structure and the purpose of each file and folder.

## Structure

- **project-root/**
  - **blocks.json**: Defines the blocks used in the tasks, including instructions and stimuli.
  - **conditions.json**: Specifies the conditions for the experiments, including the sessions for each condition.
  - **google-services.json**: Contains server specifications downloaded from Firebase, used for backend services and authentication.
  - **sessions.json**: Defines the sessions, grouping together various tasks.
  - **stimuli/**: Contains all the image files used as stimuli in the experiments. Each file should be referenced in `stimulus_sets.json`.
    - *alcohol_1.webp*
    - *alcohol_2.webp*
    - *alcohol_10.webp*
    - *alcohol_12.webp*
    - *rock_1.webp*
    - *rock_2.webp*
    - *rock_10.webp*
    - *rock_11.webp*
  - **stimulus_sets.json**: Specifies sets of stimuli that can be used in blocks.
  - **tasks.json**: Defines the tasks that participants will perform, such as AATs or questionnaires.

## File and Folder Descriptions

- **blocks.json**: Defines the blocks used in the tasks, including instructions and stimuli.
- **conditions.json**: Specifies the conditions for the experiments, including the sessions for each condition.
- **google-services.json**: Contains server specifications downloaded from Firebase, used for backend services and authentication.
- **sessions.json**: Defines the sessions, grouping together various tasks.
- **stimuli/**: Contains all the image files used as stimuli in the experiments. Each file should be referenced in `stimulus_sets.json`.
- **stimulus_sets.json**: Specifies sets of stimuli that can be used in blocks.
- **tasks.json**: Defines the tasks that participants will perform, such as AATs or questionnaires.

Make sure that all image files referenced in `stimulus_sets.json` are stored in the `stimuli` folder.

[Previous: Overview](Overview) | [Next: Creating Blocks](Creating-Blocks)
