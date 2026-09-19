# GachaDeadlines Style Guide - Complete CSS Documentation

================================================================================
1. COLOR VARIABLES & DESIGN SYSTEM
================================================================================

Dark Mode Palette (Default)

--matrix-black         #000000  Primary page background
--matrix-dark-green    #0a0a0a  Navigation bar background  
--matrix-green         #00ff00  Main text color
--matrix-light-green   #00ff33  Headings, accent elements
--matrix-dim-green     #008f11  Borders, muted labels
--matrix-terminal-bg   #0d0d0d  Event card backgrounds
--crt-scanline         rgba(18,16,16,0.5)  Screen overlay effect

Light Mode Palette (activated via .light-mode class)

--matrix-black         #f0f2f0  Page background (off-white)
--matrix-dark-green    #e2e8e2  Navbar background
--matrix-green         #0a5c0a  Main text (dark green)
--matrix-light-green   #008a1f  Headings/accent
--matrix-dim-green     #4a7d4a  Borders/labels
--matrix-terminal-bg   #ffffff  Card backgrounds (white)

================================================================================
2. GLOBAL RESET & BASE STYLES
================================================================================

Reset Rules
-----------
* { margin: 0; padding: 0; box-sizing: border-box; }

Body Styling
------------
font-family: 'Courier New', 'Consolas', 'monospace'
Purpose: Monospace fonts for terminal aesthetic

background-color: var(--matrix-black)
Purpose: Uses --matrix-black variable

color: var(--matrix-green)
Purpose: Uses --matrix-green variable

min-height: 100vh
Purpose: Full viewport height minimum

overflow-x: hidden
Purpose: Prevents horizontal scroll

position: relative
Purpose: Establishes positioning context for pseudo-elements

CRT Scanline Effects
--------------------
body::before creates vertical/horizontal scanlines via gradient overlays
body::after adds darker horizontal bars with reduced opacity

================================================================================
3. NAVIGATION BAR
================================================================================

.game-selector
--------------
position: sticky; top: 0
Purpose: Sticks navbar to viewport top when scrolling

background: var(--matrix-dark-green)
Purpose: Dark green navbar background

border-bottom: 2px solid var(--matrix-dim-green)
Purpose: 2px dim green line separating nav from content

box-shadow: 0 4px 20px rgba(0,255,0,0.2)
Purpose: Glowing green shadow effect

z-index: 100
Purpose: Ensures nav stays above content during scroll

backdrop-filter: blur(5px)
Purpose: Blurs content behind navbar for depth

#gameSelect (Game Dropdown)
---------------------------
appearance: none
Purpose: Removes browser-default dropdown styling

padding: 0.75rem 2rem 0.75rem 1rem
Purpose: More space on right for arrow indicator

letter-spacing: 1px
Purpose: Adds breathing room between characters

box-shadow: inset 0 0 10px rgba(0,255,0,0.1)
Purpose: Inner glow effect for terminal feel

================================================================================
4. MAIN CONTENT CONTAINER
================================================================================

.container
----------
max-width: 100%
Purpose: Allows full-width content

margin: 0 auto
Purpose: Centers horizontally

padding: 0.5rem 2rem 2rem
Purpose: Breathing room around content

h1, h2, h3
----------
text-transform: uppercase
Purpose: Forces all caps for terminal feel

letter-spacing: 0.125rem (2px)
Purpose: Character spacing for readability

text-shadow: 0 0 10px rgba(0,255,0,0.5), 0 0 20px rgba(0,255,0,0.3)
Purpose: Neon glow effect (2 layers for depth)

================================================================================
5. EVENT CARDS
================================================================================

.events-grid
------------
display: grid
grid-template-columns: repeat(auto-fill, minmax(21.875rem, 1fr))
gap: 1rem

Purpose: Responsive columns auto-filling available width
Minimum card width: 350px (21.875rem)

.event-card
-----------
background: var(--matrix-terminal-bg)
Purpose: Dark card background

border: 1px solid var(--matrix-dim-green)
Purpose: 1px dim green border

transition: all 0.3s ease
Purpose: Smooth animations on hover/state change

box-shadow: 0 0 10px rgba(0,255,0,0.1), inset 0 0 20px rgba(0,255,0,0.05)
Purpose: Outer + inner glow layers

event-card::before
------------------
Creates 2px bright green line across top edge
animation: pulse-border 3s infinite
Purpose: Pulsing animated border for activity indication

event-card::after
-----------------
content: '■ ■ ■ ■'
Position: bottom-right corner
Purpose: Decorative terminal window aesthetic

================================================================================
6. COUNTDOWN TIMERS
================================================================================

.countdown (Base Timer Container)
---------------------------------
display: flex; justify-content: space-around
Purpose: Distributes timer segments evenly

border: 1px dashed var(--matrix-dim-green)
Purpose: Dashed border for technical/engineering feel

background: rgba(0,255,0,0.05)
Purpose: Subtle green tint background

.countdown-value
----------------
font-size: 1.5rem
Purpose: Large digit display for days/hours/minutes/seconds

color: var(--matrix-light-green)
Purpose: Bright accent for readability

text-shadow: 0 0 10px rgba(0,255,51,0.8)
Purpose: Glowing effect

.countdown-label
----------------
font-size: 0.7rem
Purpose: Small labels (DAYS, HRS, MIN, SEC)

color: var(--matrix-dim-green)
Purpose: Muted for hierarchy

text-transform: uppercase
Purpose: Consistent terminal aesthetic

================================================================================
7. URGENCY STATES
================================================================================

URGENT (< 7 days remaining)
---------------------------
.countdown.urgent
  border-color: #ff0000 (red)
  color: #ff3333
  animation: blink 1s infinite
Purpose: Red color + blinking to draw immediate attention

WARNING (7-14 days remaining)
-----------------------------
.countdown.warning
  border-color: #ffe600 (yellow)
  color: #ffe600
  text-shadow glow
Purpose: Yellow color for moderate urgency

EXPIRED (past deadline)
-----------------------
.countdown.expired
  border-color: #5a1a1a (dark red/maroon)
  background: rgba(90,26,26,0.2)
  font-size: 1.2rem (smaller)
Purpose: Subdued dark appearance for inactive events

================================================================================
8. SERVER RESET CARD
================================================================================

.server-reset-card
------------------
background-color: #050a0a
border: 2px solid #00ffff (cyan/turquoise)
color: #00ffff throughout

Purpose: Distinguished from regular events with cyan theme
reset-time pill: black text on cyan background

================================================================================
9. MAINTENANCE CARD
================================================================================

.maintenance-card
-----------------
Same cyan theme as server-reset-card

.maintenance-active state
  animation: blink 0.5s infinite (faster than urgent)
  text-shadow: 0 0 15px rgba(0,204,204,1)
Purpose: Rapid blinking indicates servers currently offline

================================================================================
10. STATUS BAR
================================================================================

.status-bar
-----------
position: fixed; bottom: 0; left: 0
Purpose: Fixed footer spanning full viewport width

background: var(--matrix-black)
Purpose: Same dark as page background

border-top: 1px solid var(--matrix-dim-green)
Purpose: Separates from content

font-size: 0.75rem
Purpose: Compact status information

Sections:
- Left: System online indicator + pulsing dot
- Center: Live UTC timestamp
- Right: Connection status + easter egg links

================================================================================
11. FORM ELEMENTS & MODAL
================================================================================

.report-btn (Floating Button)
-----------------------------
position: fixed; top: 35px; right: 40px
z-index: 9999
Purpose: Always visible feedback button in top-right

.modal-overlay
--------------
display: none (shows when .active class added)
position: fixed; inset: 0
background: rgba(0,0,0,0.92)
z-index: 10001
backdrop-filter: blur(4px)

Purpose: Full-screen dark overlay with blur, highest z-index ensures always on top

.modal-content
--------------
max-width: 480px
width: 100%
max-height: 90vh
overflow-y: auto
animation: modal-in 0.25s ease-out

Purpose: Centered scrollable dialog with slide-down fade-in entrance

.form-group inputs
------------------
background: var(--matrix-black)
border: 1px solid var(--matrix-dim-green)
color: var(--matrix-green)
font-family: 'Courier New', 'Consolas', 'monospace'

Purpose: Terminal-styled form fields matching overall aesthetic

================================================================================
12. LIGHT MODE THEME
================================================================================

Activation: Add .light-mode class to <body>

Variable Swaps:
--matrix-black         #f0f2f0 (off-white)
--matrix-green         #0a5c0a (dark green text)
--matrix-terminal-bg   #ffffff (white cards)

Effects Reduced:
body::before / ::after opacity: 0.05 (nearly invisible scanlines)
text-shadow: none (removed for readability on white)

Urgency Colors Adjusted:
.urgent: darker red (#cc0000) without glow
.warning: darker yellow (#b38f00) with subtle amber background

================================================================================
13. RESPONSIVE BREAKPOINTS
================================================================================

Desktop (> 768px / 48.0625rem)
------------------------------
- Full-size YouTube avatar near update status
- Zoom controls positioned at left: 370px
- Single-column event cards

Mobile (<= 768px / 48rem)
-------------------------
.stats-overview: becomes 2-column grid
.events-grid: becomes 2-column grid  
YouTube avatar: moves closer to right edge
Font sizes reduced for smaller screens
Zoom controls move to left: 15px

Ultra-Mobile (< 350px / 21.8125rem)
-----------------------------------
YouTube avatar shrinks to 42px
#gameSelect font-size: 0.6rem
Loading text: 2.3rem
Report button: compact padding

================================================================================
14. SPECIAL COMPONENTS
================================================================================

Golden Banners (.golden-banner)
-------------------------------
border: 1px solid #ffffff
box-shadow: 0 0 8px #ffffff, 0 0 20px rgba(255,255,255,0.6)
background: rgba(255,255,255,0.05)

Purpose: White/gold accents for limited character/weapon banners (high rarity)

Zoom Controls
-------------
position: absolute; top: 70px; left: 370px
Controls apply: zoom: var(--tile-zoom, 1) to .events-grid only

Purpose: Users can resize event tile size; navbar/modal unaffected

Scrollbar Styling
-----------------
::-webkit-scrollbar
  width: 8px
  track: var(--matrix-black)
  thumb: var(--matrix-dim-green)
  thumb:hover: var(--matrix-light-green)

Purpose: Custom WebKit scrollbar matching Matrix theme (Chrome/Safari/Edge)

Loading Animation
-----------------
.loading: 3.0rem font-size, color: var(--matrix-light-green)
animation: loading-pulse 1.5s infinite (opacity 0.3 to 1)

Purpose: Pulsing text shown while game data loads

================================================================================
ACCESSIBILITY FEATURES
================================================================================

.visually-hidden
----------------
position: absolute; width: 1px; height: 1px
clip: rect(0,0,0,0); overflow: hidden
Purpose: Hides element visually but keeps it available to screen readers

Focus Rings
-----------
#gameSelect:focus, .encrypted-link:focus, .system-online-link:focus
outline: 2px solid var(--matrix-dim-green) or custom glow

Purpose: Keyboard navigation has visible indicators

================================================================================
COMPONENT RELATIONSHIP DIAGRAM
================================================================================

HTML STRUCTURE:

[NAVBAR]
  |-- #gameSelect (dropdown)
  |-- .region-selector (ASIA/EU/NA buttons)
  |-- .zoom-controls (+/- buttons)
  |-- #update-status (GitHub link)
  |-- .youtube-avatar (channel link)
  |-- .terminal-clock-btn (daily check-in)

[MAIN CONTENT]
  |-- <h1> (game name header)
  |-- .stats-overview (event counts)
  |-- .events-grid
        |-- .server-reset-card (daily reset timer)
        |-- .maintenance-card (server maintenance)
        |-- .event-card (individual events)
              |-- .countdown (timer with urgency state)
              |-- .golden-banner (high rarity highlight)

[FOOTER]
  |-- .status-bar (system online + timestamp)

[OVERLAY]
  |-- .modal-overlay (feedback form)

STATE CLASSES:

  body.light-mode ---------> light theme overrides
  .countdown.urgent -------> red + blinking (< 7 days)
  .countdown.warning ------> yellow glow (7-14 days)
  .countdown.expired ------> dark red (past deadline)
  .modal-overlay.active ---> visible modal
  .region-button.active ----> selected region

================================================================================
QUICK REFERENCE GUIDE
================================================================================

Category          Key Selectors                 Main Purpose
------------------------------------------------------------------------
Global            :root, body, *               Base colors, resets, effects
Navigation        .game-selector, #gameSelect  Header bar styling
Cards             .event-card, .events-grid    Event display containers
Timers            .countdown, .urgent, .warning Deadline displays
Special Cards     .server-reset-card, .maintenance-card System info (cyan)
Forms             .modal-overlay, .form-group  Feedback modal and inputs
Responsive        @media queries               Mobile adaptations
Theme             body.light-mode              Light mode overrides

================================================================================
MODIFICATION TIPS
================================================================================

1. Change overall color scheme: Edit :root variables at top of file
2. Adjust card sizing: Modify events-grid minmax value or gap
3. Urgency thresholds: Located in JavaScript (script.js), NOT CSS
4. Add new effects: Use CSS custom properties for consistency
5. Mobile tweaks: Adjust breakpoint values in media queries
6. Light mode issues: Ensure new rules have .light-mode override versions

================================================================================
END OF DOCUMENTATION
================================================================================