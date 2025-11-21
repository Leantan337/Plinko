# Requirements Document

## Introduction

This document outlines the requirements for converting the existing standalone HTML Plinko game into a modern Next.js application. The Plinko game is a casino-style game where players drop a ball down a pyramid of pegs (dots), with the ball bouncing unpredictably until it lands in a slot with a specific multiplier. The Next.js version will maintain all existing functionality while providing a modern, component-based architecture suitable for future enhancements.

## Glossary

- **Plinko Game**: A game where a ball drops through a pyramid of pegs and lands in slots with different multipliers
- **Next.js Application**: The web application built using the Next.js React framework
- **Game Board**: The canvas area displaying the pyramid of pegs and animated ball
- **Control Panel**: The UI section containing bet amount, risk level, and rows configuration
- **Peg**: A circular obstacle (dot) that the ball bounces off during descent
- **Ball**: The animated game object that drops through the pegs
- **Multiplier**: The payout factor applied to the bet amount based on which slot the ball lands in
- **Risk Level**: A configuration option (Low/Medium/High) that determines multiplier distributions
- **Rows**: The number of horizontal peg rows in the pyramid (8, 10, 12, 14, or 16)

## Requirements

### Requirement 1

**User Story:** As a player, I want to access a Next.js-based Plinko game, so that I can enjoy a modern, fast-loading gaming experience

#### Acceptance Criteria

1. THE Next.js Application SHALL render a fully functional Plinko game interface
2. THE Next.js Application SHALL use React components for all UI elements
3. THE Next.js Application SHALL maintain the visual design from the standalone HTML version
4. THE Next.js Application SHALL load within 3 seconds on standard broadband connections
5. THE Next.js Application SHALL be accessible via standard web browsers (Chrome, Firefox, Safari, Edge)

### Requirement 2

**User Story:** As a player, I want to see a pyramid of dots (pegs) on the game board, so that I can visualize the ball's path

#### Acceptance Criteria

1. THE Game Board SHALL display pegs arranged in a pyramid pattern
2. THE Game Board SHALL render pegs as circular dots with a radius of 4 pixels
3. WHEN the number of rows is changed, THE Game Board SHALL recalculate and redraw the peg pyramid
4. THE Game Board SHALL space pegs evenly based on canvas dimensions and row count
5. THE Game Board SHALL alternate peg positions between rows to create a staggered pyramid effect

### Requirement 3

**User Story:** As a player, I want to configure my bet amount, so that I can control my risk level

#### Acceptance Criteria

1. THE Control Panel SHALL display the current bet amount
2. THE Control Panel SHALL provide preset bet buttons for $10, $50, and $100
3. WHEN a bet button is clicked, THE Control Panel SHALL update the displayed bet amount
4. THE Control Panel SHALL highlight the currently selected bet amount
5. THE Next.js Application SHALL prevent betting when the balance is insufficient

### Requirement 4

**User Story:** As a player, I want to select the risk level, so that I can choose my preferred multiplier distribution

#### Acceptance Criteria

1. THE Control Panel SHALL provide a dropdown with Low, Medium, and High risk options
2. WHEN the risk level is changed, THE Next.js Application SHALL update the multiplier values
3. THE Next.js Application SHALL display updated multipliers below the game board
4. THE Next.js Application SHALL use predefined multiplier configurations for each risk level
5. THE Game Board SHALL redraw when risk level changes

### Requirement 5

**User Story:** As a player, I want to select the number of rows, so that I can adjust game complexity

#### Acceptance Criteria

1. THE Control Panel SHALL provide a dropdown with row options: 8, 10, 12, 14, and 16
2. WHEN the row count is changed, THE Game Board SHALL redraw the peg pyramid
3. WHEN the row count is changed, THE Next.js Application SHALL update multipliers accordingly
4. THE Game Board SHALL adjust peg spacing based on the selected row count
5. THE Next.js Application SHALL default to 12 rows on initial load

### Requirement 6

**User Story:** As a player, I want to drop a ball and watch it bounce through the pegs, so that I can experience the game mechanics

#### Acceptance Criteria

1. WHEN the Bet button is clicked, THE Next.js Application SHALL spawn a ball at the top center
2. THE Ball SHALL apply gravity physics at 0.4 units per frame
3. WHEN the Ball collides with a peg, THE Ball SHALL bounce with a 0.75 bounce coefficient
4. THE Ball SHALL apply friction at 0.98 per frame to horizontal velocity
5. THE Ball SHALL add random horizontal velocity on peg collisions for unpredictability
6. THE Ball SHALL be rendered as a glowing green circle with 8-pixel radius
7. WHEN the Ball reaches the bottom, THE Next.js Application SHALL calculate the landing slot

### Requirement 7

**User Story:** As a player, I want to see my balance and game statistics, so that I can track my performance

#### Acceptance Criteria

1. THE Next.js Application SHALL display the current balance
2. THE Next.js Application SHALL display total profit/loss
3. THE Next.js Application SHALL display the number of games played
4. WHEN a game completes, THE Next.js Application SHALL update the balance based on the multiplier
5. WHEN a game completes, THE Next.js Application SHALL update total profit and games played count

### Requirement 8

**User Story:** As a player, I want to see multipliers highlighted when the ball lands, so that I can understand my payout

#### Acceptance Criteria

1. THE Next.js Application SHALL display multiplier boxes below the game board
2. WHEN the Ball lands in a slot, THE Next.js Application SHALL highlight the corresponding multiplier
3. THE Next.js Application SHALL apply color coding: low (blue-purple), medium (purple), high (pink-red)
4. THE Next.js Application SHALL scale and glow the highlighted multiplier for 1 second
5. THE Next.js Application SHALL calculate winnings by multiplying bet amount by the landed multiplier

### Requirement 9

**User Story:** As a player, I want the game to prevent multiple simultaneous drops, so that the game state remains consistent

#### Acceptance Criteria

1. WHEN a ball is currently dropping, THE Next.js Application SHALL disable the Bet button
2. WHEN a ball is currently dropping, THE Next.js Application SHALL ignore additional bet button clicks
3. WHEN a ball completes its drop, THE Next.js Application SHALL re-enable the Bet button
4. THE Next.js Application SHALL maintain an isDropping state flag
5. THE Next.js Application SHALL update the button visual state to indicate disabled status

### Requirement 10

**User Story:** As a developer, I want the game organized into reusable React components, so that the codebase is maintainable

#### Acceptance Criteria

1. THE Next.js Application SHALL implement a GameBoard component for canvas rendering
2. THE Next.js Application SHALL implement a ControlPanel component for game settings
3. THE Next.js Application SHALL implement a StatsBar component for displaying statistics
4. THE Next.js Application SHALL implement a Sidebar component for navigation
5. THE Next.js Application SHALL use React hooks for state management
6. THE Next.js Application SHALL separate game logic from rendering logic where possible
