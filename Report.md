# Project Report: Job Search RPG

## Table of Contents
- [Introduction](#introduction)
- [Project Objectives](#project-objectives)
  - [Mandatory Objectives Met](#mandatory-objectives-met)
  - [Desirable Objectives Met](#desirable-objectives-met)
  - [Exploratory Objectives Met](#exploratory-objectives-met)
- [Solution](#solution)
  - [System Architecture](#system-architecture)
  - [Error Handling](#error-handling)
  - [Data Model Design](#data-model-design)
  - [Dataset Description and Processing](#dataset-description-and-processing)
- [Ethical Considerations](#ethical-considerations)
- [References](#references)

## Introduction
Job Search RPG is an interactive text-based game designed to simulate various job search scenarios. Players navigate through these scenarios, make decisions, and engage in battles with recruiters and interviewers using strategic skills. The game aims to provide an engaging and educational experience for players to improve their job search and interview skills. This project explores various data structures and algorithms.

This report details the implementation of the game, focusing on project objectives, system architecture, error handling, data model design, and ethical considerations. The objectives section is divided into mandatory, desirable, and exploratory objectives, each explaining how the objectives were met, the data structures and algorithms used, and their performance and limitations.

## Project Objectives

### Mandatory Objectives Met

#### Character Creation
- **Overview**: Character creation allows players to input a name and select 4 out of 10 possible skills. This setup is crucial for engaging the player and providing a personalized experience.
- **Variables and Purpose**: Key variables include the character's name, hp (health points), atk (attack points), def (defense points), and selected skills.
- **Data Structures**: Arrays for storing skills and character attributes.
- **Algorithm**: Basic input handling and validation to ensure unique skill selection.
- **Limitations**: The current implementation supports only a fixed set of skills.
- **Time**: Approximately 5 hours.
- **Location**: Implemented in `character.c` and `character.h`.

#### Scenario Navigation
- **Overview**: Scenarios present different job search situations with multiple decisions. Each decision leads to different outcomes and potential battles.
- **Variables and Purpose**: Variables include scenario descriptions, decisions, and outcomes.
- **Data Structures**: Linked lists and arrays to manage scenarios and decisions.
- **Algorithm**: Decision-making algorithm with O(1) complexity for accessing decisions and O(n) for navigating through scenarios.
- **Limitations**: Currently, the game has a predefined set of scenarios.
- **Time**: Approximately 10 hours.
- **Location**: Implemented in `scenario.c` and `scenario.h`.

#### Battle System
- **Overview**: The battle system uses a turn-based mechanic where players and enemies take turns using skills. Battles are a core gameplay element.
- **Variables and Purpose**: Variables include player and enemy stats, active skills, and current health points.
- **Data Structures**: Stacks for tracking skill usage, queues for managing turn order.
- **Algorithm**: Turn-based battle algorithm with O(n) complexity per turn cycle.
- **Limitations**: Battles can only occur between a player and a single enemy at a time.
- **Time**: Approximately 10 hours.
- **Location**: Implemented in `battle.c` and `battle.h`.

### Desirable Objectives Met

#### Save/Load Game Functionality
- **Overview**: This feature allows players to save their game progress and load it later, enhancing the user experience.
- **Variables and Purpose**: Variables include game state data like character attributes and current scenario.
- **Data Structures**: File I/O operations for reading and writing game state.
- **Algorithm**: Serialization and deserialization of game state with O(n) complexity, where n is the number of saved attributes.
- **Limitations**: Basic implementation; could be extended to handle more complex game states.
- **Time**: Approximately 8 hours.
- **Location**: Implemented in `main.c` and `json_loader.c`.

#### Improved User Interface
- **Overview**: Enhancements to the UI include clearer prompts, formatted output, and additional feedback to the player.
- **Variables and Purpose**: Variables include user inputs and formatted strings.
- **Data Structures**: Strings and buffers for managing text display.
- **Algorithm**: Input validation and formatted output handling.
- **Limitations**: Limited to text-based improvements; no graphical UI.
- **Time**: Approximately 5 hours.
- **Location**: Implemented throughout various files, including `main.c` and `battle.c`.

### Exploratory Objectives Met

#### Unit Testing
- **Overview**: Comprehensive unit tests were developed to ensure the reliability and correctness of the game.
- **Variables and Purpose**: Test variables to validate different components like character creation, battle mechanics, and scenario navigation.
- **Data Structures**: Test cases and assertions.
- **Algorithm**: Unit testing framework with O(1) complexity per test.
- **Limitations**: Tests cover basic functionality; advanced scenarios can be added for more thorough testing.
- **Time**: Approximately 12 hours.
- **Location**: Implemented in `tests/test_character.c`, `tests/test_battle.c`, `tests/test_scenario.c`, `tests/test_queue.c`, and `tests/test_stack.c`.

## Solution

### System Architecture
The system architecture is designed around modular components, each responsible for different aspects of the game.

![System Architecture Diagram](_________)

#### Main Block
- **Functionality**: Initializes the game, handles the main loop, manages user interactions.
- **Location**: `main.c`

#### Character Module
- **Functionality**: Manages character creation, attributes, and skill selection.
- **Location**: `character.c` and `character.h`

#### Scenario Module
- **Functionality**: Handles scenario loading, navigation, and decision-making.
- **Location**: `scenario.c` and `scenario.h`

#### Battle Module
- **Functionality**: Implements turn-based battle mechanics.
- **Location**: `battle.c` and `battle.h`

#### Data Loader
- **Functionality**: Loads game data from JSON files.
- **Location**: `json_loader.c` and `json_loader.h`

#### Save/Load Module
- **Functionality**: Manages game state saving and loading.
- **Location**: `main.c`

### Error Handling
Error handling is implemented to ensure the game runs smoothly even in the event of incorrect inputs or data file issues.

- **Input Validation**: Checks user inputs for validity and provides feedback.
- **File Operations**: Validates file existence and formats during save/load operations.
- **Graceful Degradation**: Provides default values or skips problematic scenarios to maintain gameplay continuity.

### Data Model Design
The data model is designed to manage game state and interactions efficiently.

![Data Flow Diagram](_________)

- **Character Data**: Includes player attributes and skills.
- **Scenario Data**: Contains scenario descriptions, decisions, and outcomes.
- **Battle Data**: Tracks ongoing battles, including player and enemy states.

### Dataset Description and Processing
The game uses JSON files to store scenario and skill data, which are processed during game initialization.

- **Scenarios**: Stored in `data/scenarios.json`, detailing each scenario's description, decisions, and outcomes.
- **Skills**: Stored in `data/skills.json`, listing available skills and their effects.

The JSON files are parsed using the cJSON library, and the data is loaded into appropriate structures in memory. This allows for efficient access and manipulation of game data during runtime.

## Ethical Considerations
The game is designed and implemented with ethical considerations in mind, ensuring originality and proper acknowledgment of external sources. Any external code or libraries used are cited appropriately, and the game content is created to provide an educational and engaging experience without misleading or harmful content. Github Copilot was used as an AI tool to speed up the development process.

## References
- [cJSON Library](https://github.com/DaveGamble/cJSON)
- [GCC Documentation](https://gcc.gnu.org/)
- [Make Documentation](https://www.gnu.org/software/make/manual/make.html)
- Various online resources and documentation for implementing data structures and algorithms.