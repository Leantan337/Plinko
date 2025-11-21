# Design Document: Next.js Plinko Game

## Overview

This design document outlines the architecture and implementation approach for converting the standalone HTML Plinko game into a Next.js application. The application will use React components, modern state management with hooks, and maintain the existing game physics and visual design while providing a scalable, maintainable codebase.

## Architecture

### Technology Stack

- **Framework**: Next.js 14+ (App Router)
- **Language**: TypeScript for type safety
- **Styling**: CSS Modules for component-scoped styles
- **State Management**: React hooks (useState, useEffect, useRef)
- **Canvas Rendering**: HTML5 Canvas API with useRef for canvas access

### Project Structure

```
app/
├── page.tsx                    # Main game page
├── layout.tsx                  # Root layout
├── globals.css                 # Global styles
components/
├── Sidebar.tsx                 # Navigation sidebar
├── GameHeader.tsx              # Game title and back button
├── StatsBar.tsx                # Balance, profit, games played
├── ControlPanel.tsx            # Bet controls, risk, rows
├── GameBoard.tsx               # Canvas and multipliers
└── MultiplierDisplay.tsx       # Multiplier boxes
lib/
├── gameLogic.ts                # Ball physics and game state
├── multiplierConfigs.ts        # Multiplier data structures
└── types.ts                    # TypeScript interfaces
public/
└── (static assets if needed)
```

## Components and Interfaces

### 1. Main Page Component (`app/page.tsx`)

**Purpose**: Orchestrates the entire game, manages global state, and coordinates child components

**State Management**:
```typescript
interface GameState {
  balance: number;
  betAmount: number;
  totalProfit: number;
  gamesPlayed: number;
  isDropping: boolean;
  currentRows: number;
  currentRisk: 'low' | 'medium' | 'high';
}
```

**Key Functions**:
- `handleBetChange(amount: number)`: Updates bet amount
- `handleRiskChange(risk: string)`: Updates risk level and multipliers
- `handleRowsChange(rows: number)`: Updates row count and redraws board
- `handleDropBall()`: Initiates ball drop animation
- `handleGameComplete(multiplierIndex: number)`: Processes game results

### 2. Sidebar Component

**Props**:
```typescript
interface SidebarProps {
  // No props needed - static navigation
}
```

**Responsibilities**:
- Render navigation menu items
- Highlight active "Games" item
- Display logo

### 3. GameHeader Component

**Props**:
```typescript
interface GameHeaderProps {
  onBackClick?: () => void;
}
```

**Responsibilities**:
- Display game title with icon
- Render back button
- Handle navigation

### 4. StatsBar Component

**Props**:
```typescript
interface StatsBarProps {
  balance: number;
  totalProfit: number;
  gamesPlayed: number;
}
```

**Responsibilities**:
- Display formatted balance ($X.XX)
- Display total profit (positive/negative)
- Display games played count
- Apply color coding (green for profit, red for loss)

### 5. ControlPanel Component

**Props**:
```typescript
interface ControlPanelProps {
  betAmount: number;
  currentRisk: 'low' | 'medium' | 'high';
  currentRows: number;
  balance: number;
  isDropping: boolean;
  onBetChange: (amount: number) => void;
  onRiskChange: (risk: string) => void;
  onRowsChange: (rows: number) => void;
  onDropBall: () => void;
}
```

**Responsibilities**:
- Render bet amount display and preset buttons
- Render risk level dropdown
- Render rows dropdown
- Render and manage Bet button state
- Disable controls during ball drop
- Validate sufficient balance

### 6. GameBoard Component

**Props**:
```typescript
interface GameBoardProps {
  currentRows: number;
  currentRisk: 'low' | 'medium' | 'high';
  isDropping: boolean;
  onGameComplete: (multiplierIndex: number) => void;
  triggerDrop: boolean;
}
```

**Responsibilities**:
- Manage canvas reference with useRef
- Draw peg pyramid based on row count
- Animate ball physics
- Detect ball landing position
- Trigger game completion callback

**Canvas Rendering**:
- Canvas dimensions: 600x650 pixels
- Peg radius: 4px
- Ball radius: 8px
- Peg color: #8b92b0 with glow effect
- Ball color: #00ff88 with glow effect

### 7. MultiplierDisplay Component

**Props**:
```typescript
interface MultiplierDisplayProps {
  multipliers: number[];
  highlightedIndex: number | null;
}
```

**Responsibilities**:
- Render multiplier boxes in a row
- Apply color coding based on multiplier value
- Highlight winning multiplier with scale and glow animation
- Remove highlight after 1 second

## Data Models

### Multiplier Configuration

```typescript
type RiskLevel = 'low' | 'medium' | 'high';
type RowCount = 8 | 10 | 12 | 14 | 16;

interface MultiplierConfig {
  [key in RiskLevel]: {
    [key in RowCount]: number[];
  };
}
```

The multiplier configurations will be stored in `lib/multiplierConfigs.ts` as a constant object matching the existing data structure from the HTML version.

### Ball Physics Model

```typescript
interface Ball {
  x: number;
  y: number;
  vx: number;  // velocity x
  vy: number;  // velocity y
  gravity: number;
  bounce: number;
  friction: number;
}

interface BallPhysics {
  update(ball: Ball, pegs: Peg[]): boolean;  // returns true if finished
  checkPegCollision(ball: Ball, peg: Peg): void;
  checkWallCollision(ball: Ball, canvasWidth: number): void;
  getMultiplierIndex(ball: Ball, multiplierCount: number, canvasWidth: number): number;
}
```

### Peg Layout Model

```typescript
interface Peg {
  x: number;
  y: number;
  radius: number;
}

interface PegLayout {
  calculatePegs(rows: number, canvasWidth: number, canvasHeight: number): Peg[];
}
```

## Game Logic Flow

### Ball Drop Sequence

```mermaid
sequenceDiagram
    participant User
    participant ControlPanel
    participant MainPage
    participant GameBoard
    participant Physics

    User->>ControlPanel: Click Bet button
    ControlPanel->>MainPage: onDropBall()
    MainPage->>MainPage: Deduct bet from balance
    MainPage->>MainPage: Set isDropping = true
    MainPage->>GameBoard: triggerDrop = true
    GameBoard->>Physics: Create new Ball
    loop Animation Frame
        GameBoard->>Physics: update(ball, pegs)
        Physics-->>GameBoard: finished = false
        GameBoard->>GameBoard: Draw pegs and ball
    end
    Physics-->>GameBoard: finished = true
    GameBoard->>Physics: getMultiplierIndex()
    Physics-->>GameBoard: multiplierIndex
    GameBoard->>MainPage: onGameComplete(multiplierIndex)
    MainPage->>MainPage: Calculate winnings
    MainPage->>MainPage: Update balance, profit, games
    MainPage->>MainPage: Set isDropping = false
```

### State Update Flow

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Dropping: User clicks Bet
    Dropping --> Animating: Ball created
    Animating --> Animating: Update physics
    Animating --> Landed: Ball reaches bottom
    Landed --> CalculatingWin: Get multiplier index
    CalculatingWin --> UpdatingStats: Apply multiplier
    UpdatingStats --> Idle: Update complete
```

## Physics Implementation

### Gravity and Velocity

- Gravity constant: 0.4 units/frame
- Bounce coefficient: 0.75 (energy loss on collision)
- Friction coefficient: 0.98 (horizontal velocity decay)
- Random horizontal impulse on peg collision: ±1.5 units

### Collision Detection

**Peg Collision**:
1. Calculate distance between ball center and peg center
2. If distance < (ballRadius + pegRadius), collision detected
3. Calculate collision angle using atan2
4. Reposition ball outside peg collision zone
5. Reflect velocity vector with bounce coefficient
6. Add random horizontal impulse

**Wall Collision**:
1. If ball.x < ballRadius, set x = ballRadius and reverse vx
2. If ball.x > canvasWidth - ballRadius, set x = canvasWidth - ballRadius and reverse vx

### Landing Detection

Ball is considered landed when `ball.y > canvasHeight - 80`

### Multiplier Slot Calculation

```typescript
const slotWidth = canvasWidth / multiplierCount;
const index = Math.floor(ball.x / slotWidth);
const clampedIndex = Math.max(0, Math.min(multiplierCount - 1, index));
```

## Styling Approach

### CSS Modules

Each component will have an associated CSS module file:
- `Sidebar.module.css`
- `GameHeader.module.css`
- `StatsBar.module.css`
- `ControlPanel.module.css`
- `GameBoard.module.css`
- `MultiplierDisplay.module.css`

### Global Styles

`app/globals.css` will contain:
- CSS reset
- Body background and font
- Color variables
- Common utility classes

### Color Palette

```css
--bg-primary: #0a0e27;
--bg-secondary: #0d1128;
--bg-tertiary: #1a1f3a;
--text-primary: #ffffff;
--text-secondary: #8b92b0;
--text-muted: #5a5f7a;
--accent-green: #00ff88;
--accent-purple: #a855f7;
--accent-pink: #ec4899;
--border-color: #1a1f3a;
```

### Responsive Design

- Desktop (>1200px): Full sidebar + game layout
- Tablet/Mobile (<1200px): Hide sidebar, stack controls above game board
- Canvas scales proportionally on smaller screens

## Error Handling

### Insufficient Balance

- Disable Bet button when `balance < betAmount`
- Display visual indicator (grayed out button)
- No error message needed (implicit from disabled state)

### Canvas Rendering Errors

- Wrap canvas operations in try-catch
- Log errors to console
- Display fallback message: "Unable to load game board"

### Invalid Configuration

- Validate row count is one of: 8, 10, 12, 14, 16
- Validate risk level is one of: 'low', 'medium', 'high'
- Default to 12 rows and 'medium' risk if invalid

## Testing Strategy

### Unit Tests

1. **Multiplier Configuration Tests**
   - Verify all risk levels have all row counts
   - Verify multiplier arrays have correct lengths
   - Verify multiplier values are positive numbers

2. **Physics Logic Tests**
   - Test gravity application
   - Test bounce coefficient
   - Test friction application
   - Test collision detection algorithm
   - Test multiplier index calculation

3. **Component Prop Tests**
   - Test ControlPanel button states
   - Test StatsBar number formatting
   - Test MultiplierDisplay color coding

### Integration Tests

1. **Game Flow Tests**
   - Test complete game cycle from bet to payout
   - Test balance updates correctly
   - Test statistics increment
   - Test button disable/enable cycle

2. **Configuration Change Tests**
   - Test risk level change updates multipliers
   - Test row count change redraws board
   - Test bet amount change updates display

### Manual Testing Checklist

- [ ] Ball drops and bounces realistically
- [ ] Ball lands in correct multiplier slot
- [ ] Multiplier highlights on landing
- [ ] Balance updates correctly
- [ ] Cannot bet with insufficient balance
- [ ] Cannot drop multiple balls simultaneously
- [ ] Risk level changes affect multipliers
- [ ] Row count changes affect peg layout
- [ ] Responsive design works on mobile
- [ ] All navigation items render correctly

## Performance Considerations

### Canvas Optimization

- Use `requestAnimationFrame` for smooth 60fps animation
- Clear only necessary canvas regions if performance issues arise
- Limit peg glow effects if rendering is slow

### State Updates

- Batch state updates where possible
- Use functional setState for dependent updates
- Memoize expensive calculations with useMemo

### Component Re-renders

- Use React.memo for pure components (Sidebar, GameHeader)
- Avoid passing new object/function references on each render
- Use useCallback for event handlers passed to children

## Future Enhancements

While not part of the current requirements, the architecture supports:

- Auto-play mode with configurable number of drops
- Sound effects for ball bounces and wins
- Animation trails for ball path
- Betting history log
- Provably fair verification
- Multiplayer leaderboards
- Customizable themes
- Mobile app wrapper (React Native)

## Migration Notes

### From HTML to Next.js

1. Extract inline styles to CSS modules
2. Convert global variables to React state
3. Replace `<script>` logic with React hooks
4. Convert canvas drawing to useEffect hooks
5. Split monolithic HTML into component hierarchy
6. Add TypeScript types for type safety
7. Implement proper event handling with React patterns
