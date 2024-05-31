# Job Search RPG Project Report

## Introduction

The Job Search RPG project aims to simulate the job search process in a role-playing game format. Players create a character, navigate through various scenarios, and engage in battles with enemies such as recruiters and interviewers. The project leverages data structures and algorithms taught in the Data Structures and Algorithms II course to provide a rich and interactive user experience. This report outlines the implementation details, objectives met, and the overall structure of the solution.

## Project Objectives

### Mandatory Objectives Met

#### Character Creation

In the Job Search RPG, character creation is a fundamental feature where players define their character's attributes and skills. This process involves the following steps:

- **Attributes**: Players enter their character's name and select 4 skills from a predefined list of 10 skills. The `Character` structure stores these attributes, including HP, ATK, and DEF.
- **Data Structures and Algorithms**: The `Character` and `Skill` structures are used to manage character attributes. The selection and validation of skills ensure that players choose unique skills within valid indices.
- **Implementation Details**:
  - **Variables Used**: `Character` structure to store character attributes and `skills` array for available skills.
  - **Location**: The implementation resides in the `create_character` function in `character.c`.

#### Scenarios and Narrative

The game features a set of interconnected scenarios forming a narrative. Each scenario presents a narrative and decisions that affect the game's flow and battles:

- **Graph Structure**: Scenarios are connected using a graph structure, allowing non-linear navigation through different storylines.
- **Data Structures and Algorithms**: The `Scenario`, `Decision`, and `GraphNode` structures manage scenario data, while the `ScenarioGraph` facilitates graph traversal.
- **Implementation Details**:
  - **Variables Used**: `Scenario`, `Decision`, `GraphNode`.
  - **Location**: The `load_scenarios_into_graph` and `get_next_scenario` functions in `graph.c`.

#### Battle System

The battle system in Job Search RPG simulates turn-based combat using queues and stacks:

- **Turn Order**: The queue-based system determines the order of turns.
- **Special Moves**: The "Time Strike" special move uses a stack to manage its execution.
- **Data Structures and Algorithms**: Queues manage the turn order, and stacks handle special moves.
- **Implementation Details**:
  - **Variables Used**: `Character`, `Enemy`, `Stack`.
  - **Location**: The `initiate_battle` and `execute_battle` functions in `battle.c`.

#### Enemies

The game features predefined enemies with unique skills:

- **Enemy Attributes**: Each enemy type has distinct attributes and skills.
- **Data Loading**: Enemy data, including skills, is loaded from JSON files.
- **Implementation Details**:
  - **Variables Used**: `Enemy`, `Skill`.
  - **Location**: The `load_scenarios` function in `json_loader.c`.

#### Data Loading

Data loading from JSON files ensures that characters, scenarios, skills, and enemies are dynamically populated:

- **JSON Parsing**: The cJSON library is used for parsing JSON files and populating respective structures.
- **Implementation Details**:
  - **Variables Used**: `cJSON`, file pointers.
  - **Location**: The `load_skills` and `load_scenarios` functions in `json_loader.c`.

#### Unit Tests

Unit tests ensure the correctness of critical functions:

- **Test Cases**: Implemented for character creation, battle system, and scenario navigation.
- **Implementation Details**:
  - **Location**: `tests/test_character.c`, `tests/test_battle.c`, `tests/test_scenario.c`.

### Desirable Objectives Met

#### UI/UX Improvements

- **Enhanced Interface**: Improved the user interface with clearer prompts and feedback.
- **Implementation Details**:
  - **Location**: Throughout the project using enhanced print statements.

## Solution

### System Architecture

The system architecture comprises several interconnected modules:

1. **Main Module**: Handles the main game loop and user interactions.
2. **Character Module**: Manages character creation and attributes.
3. **Scenario Module**: Manages the loading and traversal of scenarios.
4. **Battle Module**: Manages the battle mechanics.
5. **JSON Loader Module**: Handles data loading from JSON files.
6. **Graph Module**: Manages the graph structure for scenario navigation.

The architecture ensures modular design and clear separation of concerns.

### Error Handling

Errors are managed through validation checks and appropriate error messages. For example, invalid skill selections prompt the user to choose again, and JSON parsing errors are handled with error messages.

### Data Model Design

The data model includes structures such as `Character`, `Scenario`, `Decision`, `Enemy`, and `Skill`. These structures facilitate the flow of data from JSON files to in-game mechanics.

### Dataset Description and Processing

Datasets consist of JSON files for skills, scenarios, and enemies. These files are parsed and loaded into respective structures at the game's start, ensuring dynamic content management.

## Ethical Considerations

All content and code in this project are original or appropriately cited where external sources were used. GitHub Copilot was used as an AI assistance tool during the development of this project.

## References

1. cJSON Library Documentation: [cJSON GitHub](https://github.com/DaveGamble/cJSON)