<html>
<body>
<!--StartFragment--><html><head></head><body><div class="content-visibility-auto" style="background-color: white; color: black;"><h1 style="background-color: white; color: black;">Technical Walkthrough: <code>script.js</code></h1></div><div class="content-visibility-auto" style="background-color: white; color: black;"><p style="background-color: white; color: black;">This page documents the application logic, countdown algorithms, and DOM manipulation line by line for the Matrix-style Gacha Event Tracker.</p></div><div class="content-visibility-auto" style="background-color: white; color: black;"><hr style="background-color: white; color: black;"></div><div class="content-visibility-auto" style="background-color: white; color: black;"><h2 style="background-color: white; color: black;">🔐 Global Configuration &amp; Region Management (Lines 1–27)</h2>
<p style="background-color: white; color: black;">This section establishes the regional settings system that controls timezone offsets across different servers.</p>
<ul style="background-color: white; color: black;">
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Line 2 (<code>let currentRegion = 'eu';</code>):</strong> Sets the default region to Europe; can be <code>'asia'</code>, <code>'eu'</code>, or <code>'na'</code>.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 4–25 (<code>function setRegion(region)</code>):</strong> Updates button glow styles via CSS variables and triggers immediate timer recalculation. Iterates through all region buttons (<code>btn-asia</code>, <code>btn-eu</code>, <code>btn-na</code>) to apply active/inactive styling.</li>
</ul>
<hr style="background-color: white; color: black;">
<h2 style="background-color: white; color: black;">🗄️ Event Database Structure (Lines 29–284)</h2>
<p style="background-color: white; color: black;">Centralized JSON database containing all gacha banner and general event endtimes for 9 supported games.</p>
<div class="markdown-table-wrapper" style="background-color: white; color: black;">
Game Key | Game Title | Events Count
-- | -- | --
genshin | Genshin Impact | 12 (9 general + 3 gacha)
hsr | Honkai Star Rail | 16 (12 general + 4 gacha)
zzz | Zenless Zone Zero | 15 (11 general + 4 gacha)
arknights | Arknights Endfield | 8 (6 general + 2 gacha)
duet | Duet Night Abyss | 12 (9 general + 3 gacha)
nte | Neverness To Everness | 12 (10 general + 2 gacha)
mongil | MONGIL STAR DIVE | 12 (10 general + 2 gacha)
reverse1999 | Reverse: 1999 | 14 (9 general + 5 gacha)
wuwa | Wuthering Waves | 17 (10 general + 7 gacha)

</div>
<ul style="background-color: white; color: black;">
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 30–284:</strong> Each event contains <code>id</code> (unique identifier), <code>name</code> (display name), and <code>endDate</code> (ISO 8601 UTC timestamp).</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Design Pattern:</strong> Hierarchical object structure allows easy lookup via <code>eventDatabase[gameKey].events[]</code>.</li>
</ul>
<hr style="background-color: white; color: black;">
<h2 style="background-color: white; color: black;">🚀 Application Initialization (Lines 286–310)</h2>
<p style="background-color: white; color: black;">Bootstrapping sequence that runs when the DOM is fully loaded.</p>
<ul style="background-color: white; color: black;">
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 286–287 (<code>let countdownInterval = null;</code>):</strong> Global variable to store the setInterval ID for later cleanup.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 290–306 (<code>document.addEventListener('DOMContentLoaded', ...)</code>):</strong> Entry point—calls <code>initUI()</code>, resets dropdown to placeholder, and triggers empty database visual notice.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 299–310 (<code>function initUI()</code>):</strong> Creates <code>.container</code> div if missing and invokes <code>createStatusBar()</code>. Prevents duplicate containers via existence check.</li>
</ul>
<hr style="background-color: white; color: black;">
<h2 style="background-color: white; color: black;">⏰ Status Bar &amp; Server Time Display (Lines 313–348)</h2>
<p style="background-color: white; color: black;">Fixed footer element showing live server time and connection status.</p>
<ul style="background-color: white; color: black;">
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 313–334 (<code>function createStatusBar()</code>):</strong> Appends fixed <code>.status-bar</code> with three sections: online indicator, timestamp, encrypted connection badge. Calls <code>setInterval(updateServerTime, 1000)</code> for real-time updates.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 337–347 (<code>function updateServerTime()</code>):</strong> Fetches current date, formats as ISO string, replaces <code>T</code> with space, truncates to 19 characters + " UTC" suffix.</li>
</ul>
<hr style="background-color: white; color: black;">
<h2 style="background-color: white; color: black;">📋 Game Event Loader &amp; Stats Overview (Lines 351–389)</h2>
<p style="background-color: white; color: black;">Main function triggered by dropdown change or region switch. Clears existing content and rebuilds event cards.</p>
<ul style="background-color: white; color: black;">
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 353–359:</strong> Extracts selected game key, clears any running interval, empties container HTML. Returns early if no game selected.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 364–368:</strong> Creates game header with <code>data-text</code> attribute for CSS styling effects.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 371–380:</strong> Builds stats overview showing total event count and urgent events counter (initially 0).</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 383–387:</strong> Loops through all events calling <code>createEventCard(event)</code> for each, appends to grid container.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Line 388:</strong> Activates the countdown system after rendering all cards.</li>
</ul>
<hr style="background-color: white; color: black;">
<h2 style="background-color: white; color: black;">🎴 Event Card HTML Generation (Lines 392–431)</h2>
<p style="background-color: white; color: black;">Constructs individual event display cards with countdown timers.</p>
<ul style="background-color: white; color: black;">
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 392–400:</strong> Creates card container, assigns <code>dataset.eventId</code>, determines urgency class based on <code>getEventStatus()</code>.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 405–410:</strong> Formats end date via <code>formatDate()</code>, displays only end date (start date removed per German comment).</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 414–428:</strong> Countdown component with four dynamic spans (<code>_days</code>, <code>_hours</code>, <code>_minutes</code>, <code>_seconds</code>) targeted by ID for real-time updates.</li>
</ul>
<hr style="background-color: white; color: black;">
<h2 style="background-color: white; color: black;">🌍 Timezone Offset Calculator (Lines 434–455)</h2>
<p style="background-color: white; color: black;">Critical helper that applies game-specific regional time adjustments before comparing dates.</p>
<ul style="background-color: white; color: black;">
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Group 1 (Lines 440–443):</strong> Standard staggered servers (Genshin, HSR, ZZZ, NTE, WuWa): Asia gets -7 hours, NA gets +6 hours.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Group 2 (Lines 446–449):</strong> Reverse 1999 uses different offsets: Asia -6, NA +7.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Group 3 (Lines 452–454):</strong> Arknights Endfield &amp; Duet Night Abyss: Only Asia needs -7 shift.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Group 4 (Lines 458–460):</strong> MONGIL STAR DIVE: Global simultaneous reset (offset = 0 everywhere).</li>
</ul>
<blockquote style="background-color: white; color: black;">
<p style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Note:</strong> This offset is applied via <code>setHours()</code> in multiple functions to convert UTC timestamps to local viewer times.</p>
</blockquote>
<hr style="background-color: white; color: black;">
<h2 style="background-color: white; color: black;">🔍 Event Status Classification (Lines 458–492)</h2>
<p style="background-color: white; color: black;">Determines urgency level based on days remaining until expiration.</p>
<ul style="background-color: white; color: black;">
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 458–478 (<code>function getEventStatus(endDateString)</code>):</strong> Calculates diff in hours/days, returns one of: <code>'expired'</code>, <code>'urgent'</code> (≤2 days), <code>'warning'</code> (≤7 days), <code>'active'</code> (&gt;7 days).</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 481–492 (<code>function translateStatus(status)</code>):</strong> Maps status codes to user-friendly labels: ACTIVE, WARNING, URGENT, EXPIRED.</li>
</ul>
<hr style="background-color: white; color: black;">
<h2 style="background-color: white; color: black;">📅 Date Formatting Utilities (Lines 495–513)</h2>
<p style="background-color: white; color: black;">Renders ISO timestamps into human-readable format with timezone info.</p>
<ul style="background-color: white; color: black;">
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 498–513 (<code>function formatDate(dateString)</code>):</strong> Applies timezone offset, uses <code>toLocaleDateString()</code> with options for DD/MM/YYYY HH:MM TZ format. Falls back to <code>'N/A'</code> if no date provided.</li>
</ul>
<hr style="background-color: white; color: black;">
<h2 style="background-color: white; color: black;">⏱️ Countdown Timer Engine (Lines 516–601)</h2>
<p style="background-color: white; color: black;">Core math logic for calculating remaining time and updating DOM elements.</p>
<ul style="background-color: white; color: black;">
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 516–540 (<code>function getTimeRemaining(endtime)</code>):</strong> Computes absolute millisecond delta, converts to days/hours/minutes/seconds breakdown. Returns object with <code>total</code> property for zero-check logic.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 543–548 (<code>function startCountdownTimers()</code>):</strong> Runs initial update, then sets 1-second interval calling both <code>updateAllCountdowns()</code> and <code>updateUrgentCounts()</code>.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 551–599 (<code>function updateAllCountdowns()</code>):</strong> Iterates all <code>.event-card</code> elements, finds matching event object, updates 4 numeric spans with zero-padded values, toggles CSS classes (<code>urgent</code>, <code>warning</code>, <code>expired</code>) based on status.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 601–602:</strong> Handles expired state by displaying <code>00</code> across all time units.</li>
</ul>
<hr style="background-color: white; color: black;">
<h2 style="background-color: white; color: black;">🚨 Urgency Monitoring System (Lines 604–628)</h2>
<p style="background-color: white; color: black;">Updates statistics panel and changes connection status color based on warning count.</p>
<ul style="background-color: white; color: black;">
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 608–618:</strong> Counts cards with <code>.urgent</code> class, updates <code>#urgentCount</code> span.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 621–627:</strong> Changes status bar text from <code>"ENCRYPTED"</code> (green) to <code>"&lt;count&gt; WARNINGS"</code> (red) when urgent events exist.</li>
</ul>
<hr style="background-color: white; color: black;">
<h2 style="background-color: white; color: black;">🔧 Utility Functions &amp; Export Features (Lines 631–687)</h2>
<p style="background-color: white; color: black;">Helper tools and debugging capabilities.</p>
<ul style="background-color: white; color: black;">
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 631–638 (<code>function findEventById(eventId)</code>):</strong> Searches all game databases via nested loops to locate event object by unique ID.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 641–646 (<code>function log(message)</code>):</strong> Adds <code>[MATRIX]</code> prefix with ISO timestamp for console debugging.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 649–652:</strong> Fallback alert for browsers without Custom Elements support (legacy detection).</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 655–666:</strong> Keyboard shortcuts: <code>Ctrl+R</code> reloads page, <code>Ctrl+S</code> triggers data export.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Lines 669–685 (<code>function exportEventData()</code>):</strong> Serializes entire event database to JSON blob, creates download link with filename <code>gacha_events_YYYY-MM-DD.json</code>, revokes URL after click.</li>
<li style="background-color: white; color: black;"><strong style="background-color: white; color: black;">Line 687:</strong> Final initialization log confirming script readiness.</li>
</ul>
<hr style="background-color: white; color: black;">
<h2 style="background-color: white; color: black;">📊 Execution Flow Summary</h2></div><div style="background-color: white; color: black;"><div class="message-container code-container w-full min-w-0" style="background-color: white; color: black;"><div class="group-hover-opacity-container lumo-code-block" style="background-color: white; color: black;"><div class="lumo-code-block-copy-source min-w-0" style="background-color: white; color: black;"><div class="lumo-syntax-highlighter" style="background: white; color: black; text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-card" style="white-space: pre; background: rgb(40, 44, 52); color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span>DOMContentLoaded → initUI() → createStatusBar() → loadGameEvents()
</span>                                                          ↓
                                                createEventCard() × n
                                                          ↓
                                                startCountdownTimers()
                                                          ↓
                                    setInterval → updateAllCountdowns() every 1000ms</code></div></div></div></div></div><div class="content-visibility-auto" style="background-color: white; color: black;"><hr style="background-color: white; color: black;">

### ⚠️ Important Implementation Notes

| Item | Description |
|------|-------------|
| Timestamp Format | UTC (Z suffix) in database |
| Timezone Logic | Client-side via `setHours(getGameOffset())` |
| Persistence | None (manual database updates required) |
| External Calls | CORS-free (no API calls) |
| Deployment | Single-file (CSS in separate stylesheet) |
</html>