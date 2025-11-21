# Implementation Plan: Next.js Plinko Game

- [x] 1. Initialize Next.js project and configure TypeScript


  - Create new Next.js 14+ project with App Router
  - Configure TypeScript with strict mode
  - Set up project folder structure (app/, components/, lib/)
  - Install necessary dependencies
  - _Requirements: 1.1, 1.2_

- [x] 2. Create type definitions and data structures


  - Define TypeScript interfaces in lib/types.ts for GameState, Ball, Peg, component props
  - Create multiplierConfigs.ts with all risk level and row count configurations
  - Export type definitions for use across components
  - _Requirements: 1.2, 4.4, 5.4, 10.5_

- [x] 3. Implement global styles and CSS variables


  - Create globals.css with color palette, reset styles, and body styling
  - Define CSS custom properties for colors (--bg-primary, --accent-green, etc.)
  - Set up responsive breakpoints
  - _Requirements: 1.3_

- [x] 4. Build Sidebar component


  - Create Sidebar.tsx with navigation menu structure
  - Create Sidebar.module.css with styling matching original design
  - Implement logo display with emoji icon
  - Highlight "Games" as active navigation item
  - _Requirements: 1.1, 1.3, 10.1_

- [x] 5. Build GameHeader component


  - Create GameHeader.tsx with back button and game title
  - Create GameHeader.module.css for header styling
  - Implement game icon with gradient background
  - Add props interface for optional back button handler
  - _Requirements: 1.1, 1.3, 10.1_

- [x] 6. Build StatsBar component


  - Create StatsBar.tsx to display balance, total profit, and games played
  - Create StatsBar.module.css with stat item styling
  - Format currency values to 2 decimal places
  - Apply color coding (green for positive profit, red for negative)
  - Accept balance, totalProfit, and gamesPlayed as props
  - _Requirements: 7.1, 7.2, 7.3, 10.3_

- [x] 7. Build ControlPanel component


  - Create ControlPanel.tsx with all game controls
  - Create ControlPanel.module.css for panel and control styling
  - Implement bet amount display with preset buttons ($10, $50, $100)
  - Implement risk level dropdown (Low, Medium, High)
  - Implement rows dropdown (8, 10, 12, 14, 16)
  - Implement Bet button with disabled state logic
  - Handle all control change events via props callbacks
  - Disable Bet button when isDropping is true or balance < betAmount
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 4.1, 4.2, 5.1, 9.1, 9.2, 9.4, 10.2_

- [x] 8. Build MultiplierDisplay component


  - Create MultiplierDisplay.tsx to render multiplier boxes
  - Create MultiplierDisplay.module.css with box styling and animations
  - Apply color coding: low (blue-purple gradient), medium (purple), high (pink-red)
  - Implement highlight animation with scale and glow effects
  - Accept multipliers array and highlightedIndex as props
  - Auto-remove highlight after 1 second using useEffect
  - _Requirements: 8.1, 8.2, 8.3, 8.4, 10.1_

- [x] 9. Implement ball physics logic


  - Create gameLogic.ts with Ball class and physics functions
  - Implement gravity application (0.4 units/frame)
  - Implement bounce coefficient (0.75) and friction (0.98)
  - Implement peg collision detection using distance formula
  - Add random horizontal impulse (±1.5) on peg collisions
  - Implement wall collision detection and bounce
  - Implement landing detection (y > canvasHeight - 80)
  - Create getMultiplierIndex function to calculate landing slot
  - _Requirements: 6.2, 6.3, 6.4, 6.5, 6.7_

- [x] 10. Implement peg layout calculation

  - Add calculatePegLayout function to gameLogic.ts
  - Calculate peg positions based on row count and canvas dimensions
  - Create staggered pyramid pattern (alternating row offsets)
  - Return array of Peg objects with x, y, radius properties
  - Ensure even spacing across canvas width and height
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5_

- [x] 11. Build GameBoard component with canvas rendering


  - Create GameBoard.tsx with canvas element and useRef hook
  - Create GameBoard.module.css for board container styling
  - Initialize canvas context in useEffect
  - Implement drawPegs function to render all pegs with glow effect
  - Implement drawBall function to render ball with glow effect
  - Set canvas dimensions to 600x650 pixels
  - _Requirements: 2.1, 2.2, 6.6, 10.1_

- [x] 12. Implement ball drop animation in GameBoard

  - Create ball drop trigger mechanism using triggerDrop prop
  - Initialize Ball instance at top center with slight random offset
  - Implement animation loop using requestAnimationFrame
  - Call physics update function each frame
  - Redraw pegs and ball each frame
  - Detect when ball finishes (reaches bottom)
  - Calculate multiplier index and call onGameComplete callback
  - _Requirements: 6.1, 6.7, 9.3_

- [x] 13. Integrate GameBoard with MultiplierDisplay

  - Pass current multipliers to MultiplierDisplay component
  - Update highlightedIndex state when ball lands
  - Render MultiplierDisplay below canvas in GameBoard
  - Ensure multiplier highlight triggers on game completion
  - _Requirements: 8.1, 8.4_

- [x] 14. Build main page with game state management


  - Create app/page.tsx as main game orchestrator
  - Initialize GameState with useState (balance: 1000, betAmount: 10, etc.)
  - Implement handleBetChange to update bet amount
  - Implement handleRiskChange to update risk and multipliers
  - Implement handleRowsChange to update row count
  - Implement handleDropBall to deduct bet and trigger drop
  - Implement handleGameComplete to calculate winnings and update stats
  - Manage isDropping flag to prevent concurrent drops
  - _Requirements: 3.2, 4.2, 5.2, 7.4, 7.5, 9.1, 9.2, 9.3, 10.5_

- [x] 15. Assemble all components in main page layout

  - Import and render Sidebar component
  - Import and render GameHeader component
  - Import and render StatsBar with current stats
  - Import and render ControlPanel with all props and callbacks
  - Import and render GameBoard with game state and callbacks
  - Apply container layout styling (flex with sidebar)
  - Ensure proper prop passing and event flow
  - _Requirements: 1.1, 10.1, 10.2, 10.3, 10.4_

- [x] 16. Implement responsive design

  - Add media query in globals.css for screens < 1200px
  - Hide sidebar on mobile/tablet devices
  - Stack ControlPanel above GameBoard on smaller screens
  - Adjust canvas size proportionally if needed
  - Test layout on various screen sizes
  - _Requirements: 1.5_

- [x] 17. Add balance validation and button state management

  - Check balance >= betAmount before enabling Bet button
  - Update button disabled state in ControlPanel
  - Apply visual styling for disabled button state
  - Prevent bet amount selection that exceeds balance
  - _Requirements: 3.5, 9.1, 9.4, 9.5_

- [x] 18. Implement configuration change handlers

  - Ensure risk level change updates multipliers immediately
  - Ensure row count change redraws peg pyramid
  - Clear canvas and redraw when configuration changes
  - Prevent configuration changes during ball drop
  - _Requirements: 4.2, 4.3, 4.5, 5.2, 5.3, 5.4_

- [x] 19. Add game completion flow

  - Calculate winnings: betAmount * multiplier
  - Add winnings to balance
  - Update totalProfit: += (winnings - betAmount)
  - Increment gamesPlayed counter
  - Reset isDropping flag
  - Trigger multiplier highlight
  - _Requirements: 7.4, 7.5, 8.1, 8.4, 8.5_

- [x] 20. Polish animations and visual effects

  - Ensure smooth 60fps animation using requestAnimationFrame
  - Add glow effects to pegs (shadowBlur, shadowColor)
  - Add glow effects to ball (shadowBlur, shadowColor)
  - Implement multiplier highlight scale and glow animation
  - Add hover effects to buttons and controls
  - _Requirements: 1.3, 2.2, 6.6, 8.3, 8.4_

- [x] 21. Add error handling and edge cases


  - Wrap canvas operations in try-catch blocks
  - Handle canvas context initialization failure
  - Validate row count and risk level inputs
  - Default to 12 rows and medium risk if invalid
  - Log errors to console for debugging
  - _Requirements: 1.1_

- [x] 22. Optimize performance


  - Use React.memo for Sidebar and GameHeader components
  - Use useCallback for event handler functions
  - Use useMemo for expensive calculations (peg layout)
  - Ensure minimal re-renders during animation
  - Profile component render performance
  - _Requirements: 1.4, 10.5_

- [x] 23. Test game flow end-to-end


  - Verify complete game cycle from bet to payout works correctly
  - Test balance updates accurately after wins and losses
  - Test statistics increment properly
  - Test button disable/enable cycle during drops
  - Test multiple consecutive games
  - _Requirements: 1.1, 7.4, 7.5, 9.1, 9.2, 9.3_

- [x] 24. Test configuration changes


  - Verify risk level changes update multipliers correctly
  - Verify row count changes redraw peg pyramid correctly
  - Verify bet amount changes update display
  - Test all dropdown options
  - Test preset bet buttons
  - _Requirements: 3.2, 3.3, 4.2, 4.3, 5.2, 5.3_
