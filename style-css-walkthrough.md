# GachaDeadlines Style Guide - Complete CSS Documentation

## 🎨 Overview

This stylesheet defines the visual identity of the **GachaDeadlines Tracker** website. The design follows a **Matrix-inspired terminal aesthetic** with green-on-black color scheme, CRT scanline effects, and retro-futuristic styling for tracking gacha game event deadlines, banners, and maintenance windows.

**Games Supported:** Genshin Impact, Honkai Star Rail, Zenless Zone Zero, Arknights Endfield, Duet Night Abyss, Neverness To Everness, Reverse 1999, Wuthering Waves

---

## 🌈 1. Color Variables & Design System

CSS custom properties define the entire color palette. All colors are referenced through these variables for consistent theming and easy updates.

### Dark Mode Palette (Default)

| Variable | Hex Code | Usage | Visual |
|----------|----------|-------|--------|
| `--matrix-black` | `#000000` | Primary page background | 🔲 Black |
| `--matrix-dark-green` | `#0a0a0a` | Navigation bar background | 🌑 Dark Green |
| `--matrix-green` | `#00ff00` | Main text color | 💚 Terminal Green |
| `--matrix-light-green` | `#00ff33` | Headings, accent elements | ✨ Bright Accent |
| `--matrix-dim-green` | `#008f11` | Borders, muted labels | 🔇 Dimmed Green |
| `--matrix-terminal-bg` | `#0d0d0d` | Event card backgrounds | 🖥️ Card BG |
| `--crt-scanline` | `rgba(18, 16, 16, 0.5)` | Screen overlay effect | 📺 CRT Effect |

### Light Mode Palette (Activated via `.light-mode` class)

| Variable | Hex Code | Usage |
|----------|----------|-------|
| `--matrix-black` | `#f0f2f0` | Page background (off-white) |
| `--matrix-dark-green` | `#e2e8e2` | Navbar background |
| `--matrix-green` | `#0a5c0a` | Main text (dark green) |
| `--matrix-light-green` | `#008a1f` | Headings/accent |
| `--matrix-dim-green` | `#4a7d4a` | Borders/labels |
| `--matrix-terminal-bg` | `#ffffff` | Card backgrounds (white) |

---

## 🔄 2. Global Reset & Base Styles

### Reset Rules

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

* Removes default browser margins/padding on all elements
* box-sizing: border-box ensures padding/border included in element dimensions

Body Styling

body {
    font-family: 'Courier New', 'Consolas', 'monospace';
    background-color: var(--matrix-black);
    color: var(--matrix-green);
    min-height: 100vh;
    overflow-x: hidden;
    position: relative;
}
<html><body>
<!--StartFragment-->
Property | Purpose
-- | --
font-family | Monospace fonts for terminal aesthetic
background-color | Uses --matrix-black variable
color | Uses --matrix-green variable
min-height: 100vh | Full viewport height minimum
overflow-x: hidden | Prevents horizontal scroll
position: relative | Establishes positioning context for pseudo-elements

<!--EndFragment-->
</body>
</html>

CRT Scanline Effects

Two pseudo-elements create vintage monitor effects:
body::before {
    content: '';
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background:
        linear-gradient(180deg,
            transparent 95%,
            rgba(0, 255, 0, 0.1) 100%),
        repeating-linear-gradient(0deg,
            transparent 0px,
            transparent 2px,
            rgba(0, 255, 0, 0.03) 3px);
    pointer-events: none;
    z-index: -1;
}

Effect: Creates subtle horizontal scanlines reminiscent of old CRT monitors. The linear-gradient creates vertical banding, while repeating-linear-gradient creates fine horizontal lines.

body::after {
    content: '';
    position: fixed;
    top: 0;
    left: 0;
    width: 100vw;
    height: 100vh;
    background: linear-gradient(rgba(18, 16, 16, 0) 50%,
            rgba(0, 0, 0, 0.25) 50%);
    background-size: 100% 4px;
    pointer-events: none;
    z-index: 1000;
    opacity: 0.3;
}

Effect: Second overlay adds darker horizontal bars (4px tall) with reduced opacity for depth.

🧭 3. Navigation Bar
Container Styling

.game-selector {
    position: sticky;
    top: 0;
    background: var(--matrix-dark-green);
    border-bottom: 2px solid var(--matrix-dim-green);
    padding: 1rem 2rem;
    box-shadow: 0 4px 20px rgba(0, 255, 0, 0.2);
    z-index: 100;
    backdrop-filter: blur(5px);
}

<html><body>
<!--StartFragment-->
Property | Purpose
-- | --
position: sticky | Sticks to top on scroll
top: 0 | Aligns to viewport top
border-bottom | 2px dim green line
box-shadow | Glowing green shadow effect
z-index: 100 | Ensures nav stays above content
backdrop-filter | Blurs content behind navbar

<!--EndFragment-->
</body>
</html>

Game Dropdown

#gameSelect {
    appearance: none;
    background: var(--matrix-black);
    color: var(--matrix-green);
    border: 1px solid var(--matrix-dim-green);
    padding: 0.75rem 2rem 0.75rem 1rem;
    font-family: 'Courier New', 'Consolas', 'monospace';
    font-size: 1rem;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.3s ease;
    box-shadow: inset 0 0 10px rgba(0, 255, 0, 0.1);
    letter-spacing: 1px;
}

* appearance: none removes browser-default dropdown styling
* Padding creates more space on right side for arrow indicator
* letter-spacing: 1px adds breathing room between characters
* box-shadow: inset creates inner glow effect

Hover State

#gameSelect:hover {
    border-color: var(--matrix-light-green);
    box-shadow:
        inset 0 0 15px rgba(0, 255, 0, 0.2),
        0 0 15px rgba(0, 255, 0, 0.3);
}

Effect: Border brightens and both inner/outer glows intensify on hover.

Focus State

#gameSelect:focus {
    outline: none;
    border-color: var(--matrix-light-green);
    box-shadow:
        inset 0 0 3px rgba(0, 143, 17, 0.03),
        0 0 10px rgba(0, 255, 0, 0.5);
}

Removes default focus ring, replaces with custom green glow.

🎯 4. Main Content Container

.container {
    max-width: 100%;
    margin: 0 auto;
    padding: 0.5rem 2rem 2rem;
}

* max-width: 100% allows full-width content
* margin: 0 auto centers horizontally
* Padding provides breathing room around content

Heading Styles

h1, h2, h3 {
    color: var(--matrix-light-green);
    text-transform: uppercase;
    letter-spacing: 0.125rem;
    margin-bottom: 1rem;
    position: relative;
    text-shadow:
        0 0 10px rgba(0, 255, 0, 0.5),
        0 0 20px rgba(0, 255, 0, 0.3);
}

<html><body>
<!--StartFragment-->
Property | Purpose
-- | --
text-transform: uppercase | Forces all caps for terminal feel
letter-spacing | Adds character spacing (0.125rem = 2px)
text-shadow | Creates neon glow effect (2 layers)

<!--EndFragment-->
</body>
</html>

🃏 5. Event Cards
Grid Layout

.events-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(21.875rem, 1fr));
    gap: 1rem;
    margin-top: 1rem;
}

* grid-template-columns: repeat(auto-fill, minmax(21.875rem, 1fr)) creates responsive columns that automatically fill available width
* 21.875rem = 350px minimum card width
* gap: 1rem sets 16px space between cards

Individual Card

.event-card {
    background: var(--matrix-terminal-bg);
    border: 1px solid var(--matrix-dim-green);
    padding: 1.5rem;
    position: relative;
    transition: all 0.3s ease;
    box-shadow:
        0 0 10px rgba(0, 255, 0, 0.1),
        inset 0 0 20px rgba(0, 255, 0, 0.05);
    overflow: hidden;
}

<html><body>
<!--StartFragment-->
Property | Purpose
-- | --
background | Uses terminal bg color variable
border | 1px dim green border
position: relative | Needed for absolute pseudo-element
transition | Smooth animations on hover/state change
box-shadow | Outer + inner glow layers
overflow: hidden | Clips decorative elements

<!--EndFragment-->
</body>
</html>

Animated Border Top

.event-card::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 2px;
    background: linear-gradient(90deg,
            transparent,
            var(--matrix-light-green),
            transparent);
    animation: pulse-border 3s infinite;
}

Effect: 2px bright green line across top edge pulses via animation.

@keyframes pulse-border {
    0%, 100% { opacity: 0.5; }
    50% { opacity: 1; }
}

Pulses from 50% to 100% opacity every 3 seconds.

Decorative Corner Element

.event-card::after {
    content: '■ ■ ■ ■';
    position: absolute;
    bottom: 5px;
    right: 10px;
    font-size: 0.5rem;
    color: var(--matrix-dim-green);
    letter-spacing: 2px;
}

Small decorative squares in bottom-right corner for terminal window aesthetic.

Hover Effect

.event-card:hover {
    border-color: var(--matrix-light-green);
    box-shadow:
        0 0 20px rgba(0, 255, 0, 0.3),
        inset 0 0 30px rgba(0, 255, 0, 0.1);
    transform: translateY(-5px);
}

Effects on hover:

1.     Border brightens
2.     Shadows intensify (both outer and inner)
3.     Card lifts upward 5px

⏱️ 6. Countdown Timers
Base Timer Container

.countdown {
    display: flex;
    justify-content: space-around;
    margin-top: 1rem;
    padding: 0.75rem;
    background: rgba(0, 255, 0, 0.05);
    border: 1px dashed var(--matrix-dim-green);
}


* Flexbox distributes timer segments evenly
* Dashed border for technical/engineering feel
* Subtle green tint background

Timer Segments

.countdown-item {
    text-align: center;
}

.countdown-value {
    font-size: 1.5rem;
    font-weight: bold;
    color: var(--matrix-light-green);
    text-shadow: 0 0 10px rgba(0, 255, 51, 0.8);
    display: block;
}

.countdown-label {
    font-size: 0.7rem;
    color: var(--matrix-dim-green);
    text-transform: uppercase;
    letter-spacing: 0.0625rem;
}

<html><body>
<!--StartFragment-->
Element | Size | Color | Purpose
-- | -- | -- | --
countdown-value | 1.5rem | Light Green | Days/Hrs/Mins/Secs digits
countdown-label | 0.7rem | Dim Green | DAYS, HRS, MIN, SEC labels

<!--EndFragment-->
</body>
</html>

🔴 Urgency States
Urgent Timer (< 7 days remaining)

.countdown.urgent {
    border-color: #ff0000;
    box-shadow: 0 0 10px rgba(255, 0, 0, 0.3);
}

.countdown.urgent .countdown-value {
    color: #ff3333;
    text-shadow: 0 0 10px rgba(255, 0, 0, 0.8);
    animation: blink 1s infinite;
}

@keyframes blink {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.5; }
}

Visual: Red border, red text, blinking animation (1s cycle)
Warning Timer (7-14 days remaining)

.countdown.warning {
    border-color: #ffe600;
    box-shadow: 0 0 10px rgba(255, 230, 0, 0.3);
}

.countdown.warning .countdown-value,
.countdown.warning .countdown-label {
    color: #ffe600;
    text-shadow: 0 0 10px rgba(255, 230, 0, 0.8);
}

Visual: Yellow border and text with glow effect

Expired Timer

.countdown.expired {
    border-color: #5a1a1a;
    background: rgba(90, 26, 26, 0.2);
    box-shadow: 0 0 15px rgba(90, 26, 26, 0.4);
}

.countdown.expired .countdown-value {
    color: #5a1a1a;
    font-size: 1.2rem;
}

Visual: Dark red/maroon color scheme, smaller digits, subdued appearance

📊 7. Stats Overview

.stats-overview {
    display: flex;
    margin-bottom: 0.5rem;
    gap: 0.5rem;
    flex-wrap: wrap;
}

.stat-box {
    background: var(--matrix-terminal-bg);
    border: 1px solid var(--matrix-dim-green);
    padding: 1rem 1.5rem;
    display: flex;
    flex-direction: column;
    min-width: 5rem;
}

Shows active event count and urgent event warnings in compact boxes at top of game view.

🔄 8. Server Reset Card

Special card showing daily server reset countdown per region (ASIA/EUROPE/AMERICA).

.container .event-card.server-reset-card {
    background-color: #050a0a;
    border: 2px solid #00ffff;
    box-shadow: none;
    outline: none;
}

Theming: Cyan/turquoise instead of green to distinguish from regular events

.container .event-card.server-reset-card .reset-time {
    color: #000000;
    font-weight: bold;
    background-color: #00ffff;
    padding: 0.125rem 0.375rem;
    display: inline-block;
}

Reset time displayed as black text on cyan background pill.

🔧 9. Maintenance Card

Shows upcoming or active server maintenance windows.
Active Maintenance State

.container .event-card.maintenance-card .countdown.maintenance-active {
    border-color: #00cccc;
    background-color: #0a1a1a;
}

.container .event-card.maintenance-card .countdown.maintenance-active .countdown-value {
    color: #00cccc;
    text-shadow: 0 0 15px rgba(0, 204, 204, 1);
    animation: blink 0.5s infinite;
}

Visual: Faster blink (0.5s) for active maintenance alert state

Maintenance Title Animation

.container .event-card.maintenance-card.maintenance-active .event-name {
    color: #00cccc;
    text-shadow: 0 0 15px rgba(0, 204, 204, 1);
    animation: pulse-cyan 2s infinite;
}

Pulsing effect draws attention to active maintenance status.

📟 10. Status Bar

Fixed footer bar showing system status, timestamp, and connection info.

.status-bar {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    background: var(--matrix-black);
    border-top: 1px solid var(--matrix-dim-green);
    padding: 0.5rem 1rem;
    font-size: 0.75rem;
    color: var(--matrix-dim-green);
    display: flex;
    justify-content: space-between;
    z-index: 1000;
}

<html><body>
<!--StartFragment-->
Section | Content
-- | --
Left | System online indicator with pulsing dot
Center | Live UTC timestamp
Right | Connection status and easter egg links

<!--EndFragment-->
</body>
</html>

📝 11. Form Elements & Modal
Report Button

.report-btn {
    position: fixed;
    top: 35px;
    right: 40px;
    z-index: 9999;
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.5rem 1rem;
    background: rgba(0, 255, 0, 0.05);
    border: 1px solid var(--matrix-dim-green);
    color: var(--matrix-green);
    cursor: pointer;
    transition: all 0.3s ease;
}

Fixed floating button in top-right area for user feedback/reporting.

Modal Overlay

.modal-overlay {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.92);
    z-index: 10001;
    justify-content: center;
    align-items: center;
    backdrop-filter: blur(4px);
    padding: 1rem;
}

* display: none hidden by default, .active class shows it
* Full-screen dark overlay with blur effect
* Highest z-index (10001) ensures it's always on top

Modal Content

.modal-content {
    background: var(--matrix-terminal-bg);
    border: 1px solid var(--matrix-dim-green);
    border-top: 2px solid var(--matrix-light-green);
    padding: 2rem;
    max-width: 480px;
    width: 100%;
    max-height: 90vh;
    overflow-y: auto;
    animation: modal-in 0.25s ease-out;
}

Centered dialog with thicker top border accent, scrollable if form is long.

@keyframes modal-in {
    from {
        opacity: 0;
        transform: translateY(-20px) scale(0.98);
    }
    to {
        opacity: 1;
        transform: translateY(0) scale(1);
    }
}

Slide-down fade-in entrance animation (0.25s)

Form Inputs

.form-group input,
.form-group select,
.form-group textarea {
    width: 100%;
    background: var(--matrix-black);
    border: 1px solid var(--matrix-dim-green);
    color: var(--matrix-green);
    padding: 0.65rem 0.75rem;
    font-family: 'Courier New', 'Consolas', 'monospace';
    font-size: 1rem;
    transition: border-color 0.3s ease, box-shadow 0.3s ease;
}

Terminal-styled form fields matching overall aesthetic.

☀️ 12. Light Mode Theme

Activated by adding .light-mode class to <body>.
Variable Swaps

body.light-mode {
    --matrix-black: #f0f2f0;
    --matrix-dark-green: #e2e8e2;
    --matrix-green: #0a5c0a;
    --matrix-light-green: #008a1f;
    --matrix-dim-green: #4a7d4a;
    --matrix-terminal-bg: #ffffff;
    color: var(--matrix-green);
}

Colors inverted for light background with dark green text.

Reduced Effects

body.light-mode::before,
body.light-mode::after {
    opacity: 0.05;
}

body.light-mode h1,
body.light-mode h2,
body.light-mode h3,
body.light-mode .event-name {
    text-shadow: none;
}

Scanlines nearly invisible, text shadows removed for readability on white background.

Light Mode Urgency Colors

body.light-mode .countdown.urgent {
    border-color: #cc0000;
    box-shadow: 0 0 10px rgba(204, 0, 0, 0.3);
}

body.light-mode .countdown.warning {
    border-color: #b38f00;
    box-shadow: 0 0 10px rgba(179, 143, 0, 0.3);
    background: #fdf6e3;
}

Urgent/warning colors adjusted for contrast on light backgrounds (darker shades without glow).

📱 13. Responsive Breakpoints
Desktop (> 768px / 48.0625rem)

@media (min-width: 48.0625rem) {
    a.youtube-avatar {
        position: absolute;
        top: 0.3125rem;
        right: 18.75rem;
        z-index: 9999;
        width: 3.9375rem;
        height: 3.9375rem;
    }
}

Full-size avatar positioned near update status.
Mobile (≤ 768px / 48rem)

@media (max-width: 48rem) {
    .stats-overview {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 0.5rem;
    }
    
    .events-grid {
        grid-template-columns: 1fr 1fr;
        gap: 0.75rem;
    }
}

* Stats boxes become 2-column grid
* Event cards become 2-column grid
* Avatar moves closer to right edge
* Font sizes reduced for smaller screens

Ultra-Mobile (< 350px / 21.8125rem)

@media (max-width: 21.8125rem) {
    a.youtube-avatar {
        width: 2.625rem;
        height: 2.625rem;
    }
    
    #gameSelect {
        min-width: 12.5rem;
        font-size: 0.6rem;
    }
}

Avatar shrinks further, game selector text becomes smaller to fit narrow screens.

⭐ 14. Special Components
Golden Banners (Gacha Pulls)

.event-card.golden-banner {
    border: 1px solid var(--banner-border);
    box-shadow: var(--banner-shadow);
    background: var(--banner-bg);
}

White/light gold accents for limited character/weapon banners (high rarity events).

:root {
    --banner-border: #ffffff;
    --banner-shadow: 0 0 8px #ffffff, 0 0 20px rgba(255, 255, 255, 0.6);
    --banner-bg: rgba(255, 255, 255, 0.05);
}

Light mode adjusts banner colors to gold tones instead of white.

Zoom Controls

.zoom-controls {
    position: absolute;
    top: 70px;
    left: 370px;
    display: inline-flex;
    align-items: center;
    gap: 4px;
    z-index: 9999;
}

Allows users to increase/decrease event card tile size. Applies zoom: var(--tile-zoom, 1) CSS variable to .events-grid only, leaving navbar/modal unaffected.

Loading Animation

.loading {
    display: inline-block;
    color: var(--matrix-light-green);
    font-size: 3.0rem;
    animation: loading-pulse 1.5s infinite;
}

@keyframes loading-pulse {
    0%, 100% { opacity: 0.3; }
    50% { opacity: 1; }
}

Pulsing text shown while game data loads.

Scrollbar Styling

::-webkit-scrollbar {
    width: 8px;
}

::-webkit-scrollbar-track {
    background: var(--matrix-black);
}

::-webkit-scrollbar-thumb {
    background: var(--matrix-dim-green);
    border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
    background: var(--matrix-light-green);
}

Custom WebKit scrollbar matching Matrix theme (works in Chrome, Edge, Safari).

📐 Accessibility Features
Visually Hidden Helper Class

.visually-hidden {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    border: 0;
}

Hides elements visually but keeps them available to screen readers (used for H1 heading).
Focus Rings on Interactive Elements

Multiple :focus selectors ensure keyboard navigation has visible indicators:

#gameSelect:focus { outline: none; /* replaced with custom glow */ }
.encrypted-link:focus { outline: 2px solid var(--matrix-dim-green); }
.system-online-link:focus { outline: 2px solid var(--matrix-dim-green); }

🧩 Component Relationship Diagram

┌─────────────────────────────────────────────────────────┐
│                    HTML STRUCTURE                        │
├─────────────────────────────────────────────────────────┤
│  <nav class="game-selector">                            │
│    ├─ #gameSelect ────► [Dropdown styles]              │
│    ├─ .region-selector ─► [Button styles]              │
│    ├─ .zoom-controls ───► [Zoom +/- buttons]           │
│    └─ #update-status ───► [Update timestamp]           │
├─────────────────────────────────────────────────────────┤
│  <div class="container">                                │
│    ├─ <h1> ────────────► [Heading styles]              │
│    ├─ .stats-overview ──► [Stats boxes]                │
│    └─ .events-grid ─────► [Event cards grid]           │
│         └─ .event-card ──► [Card styles]               │
│              ├─ .server-reset-card ─► [Cyan theme]     │
│              ├─ .maintenance-card ──► [Cyan theme]     │
│              └─ .golden-banner ─────► [Gold accent]    │
├─────────────────────────────────────────────────────────┤
│  .status-bar (fixed footer) ──► [System info bar]      │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                   STATE CLASSES                         │
├─────────────────────────────────────────────────────────┤
│  body.light-mode ─────► [Light theme overrides]        │
│  .countdown.urgent ───► [Red + blinking]               │
│  .countdown.warning ──► [Yellow glow]                  │
│  .countdown.expired ──► [Dark red]                     │
│  .modal-overlay.active ─► [Visible modal]              │
│  .region-button.active ─► [Selected region highlight]  │
└─────────────────────────────────────────────────────────┘

🔧 Quick Reference

<html><body>
<!--StartFragment-->
Category | Key Selectors | Main Purpose
-- | -- | --
Global | :root, body, * | Base colors, resets, effects
Nav | .game-selector, #gameSelect | Header bar styling
Cards | .event-card, .events-grid | Event display containers
Timers | .countdown, .urgent, .warning | Deadline displays with urgency states
Special | .server-reset-card, .maintenance-card | System info cards (cyan)
Forms | .modal-overlay, .form-group | Feedback modal and inputs
Responsive | @media (max-width: 768px) | Mobile adaptations
Theme | body.light-mode | Light mode overrides

<!--EndFragment-->
</body>
</html>

💡 Tips for Modifying
1. Change overall color scheme: Edit :root variables at top of file
2. Adjust card sizing: Modify events-grid minmax value or gap
3. Modify urgency thresholds: These are in JavaScript (script.js), not CSS
4. Add new effects: Use CSS custom properties for consistency
5. Mobile tweaks: Adjust breakpoint values in media queries
6. Light mode issues: Ensure all new rules have .light-mode override versions