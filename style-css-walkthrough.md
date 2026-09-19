<h1 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.5rem; font-weight: 700; line-height: 1.3; margin-block: 0px 0.75rem; margin-inline: 0px;">Technical Walkthrough:<span> </span><code style="box-sizing: inherit; font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">style.css</code></h1>

<p>This page documents the Matrix-inspired terminal aesthetic, component styling hierarchy, color variable system, responsive breakpoint strategy, and theme override mechanism line by line for the Gacha Event Tracker.</p>

<hr style="background-color: rgb(52, 49, 64); border-width: medium; border-style: none; block-size: 1px; margin-inline: auto; margin-block: 1rem; padding: 0px; inline-size: 200px; max-inline-size: 200px; opacity: 0.6;">

<h2 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.25rem; font-weight: 600; line-height: 1.3; margin-block: 1.25rem 0.625rem; margin-inline: 0px;">🏗️ Document Structure &amp; Color Variables (Lines 1–35)</h2>

<p>Establishes CSS custom properties defining the complete visual identity.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Lines 1–2</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">:root {
</code></pre>

<p>Root scope container declaring all CSS variables accessible throughout document.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Lines 3–10 (Color Variables)</h3>

<div class="markdown-table-wrapper" style="inline-size: 743.996px; overflow-x: auto; margin-block: 1.5rem; margin-inline: 0px; border-radius: 0.5rem; border-color: rgb(52, 49, 64); border-style: solid; border-width: 0.606061px;">
<table>
<thead>
<tr>
<th>Variable</th>
<th>Hex Code</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>--matrix-black</code></td>
<td><code>#000000</code></td>
<td>Primary page background color</td>
</tr>
<tr>
<td><code>--matrix-dark-green</code></td>
<td><code>#0a0a0a</code></td>
<td>Navigation bar background</td>
</tr>
<tr>
<td><code>--matrix-green</code></td>
<td><code>#00ff00</code></td>
<td>Main text color</td>
</tr>
<tr>
<td><code>--matrix-light-green</code></td>
<td><code>#00ff33</code></td>
<td>Headings, accent elements, buttons</td>
</tr>
<tr>
<td><code>--matrix-dim-green</code></td>
<td><code>#008f11</code></td>
<td>Borders, muted labels</td>
</tr>
<tr>
<td><code>--matrix-terminal-bg</code></td>
<td><code>#0d0d0d</code></td>
<td>Event card backgrounds</td>
</tr>
<tr>
<td><code>--crt-scanline</code></td>
<td><code>rgba(18,16,16,0.5)</code></td>
<td>CRT screen overlay effect</td>
</tr>
</tbody>
</table>
</div>

<hr style="background-color: rgb(52, 49, 64); border-width: medium; border-style: none; block-size: 1px; margin-inline: auto; margin-block: 1rem; padding: 0px; inline-size: 200px; max-inline-size: 200px; opacity: 0.6;">

<h2 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.25rem; font-weight: 600; line-height: 1.3; margin-block: 1.25rem 0.625rem; margin-inline: 0px;">🔄 Global Reset &amp; Base Styles (Lines 36–65)</h2>

<p>Resets browser defaults and establishes base typography.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Reset Rules</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
</code></pre>

<p><strong>Purpose:</strong> Removes default browser margins/padding on all elements. <code>box-sizing: border-box</code> ensures padding/border included in element dimensions.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Body Styling</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">body {
    font-family: 'Courier New', 'Consolas', 'monospace';
    background-color: var(--matrix-black);
    color: var(--matrix-green);
    min-height: 100vh;
    overflow-x: hidden;
    position: relative;
}
</code></pre>

<div class="markdown-table-wrapper" style="inline-size: 743.996px; overflow-x: auto; margin-block: 1.5rem; margin-inline: 0px; border-radius: 0.5rem; border-color: rgb(52, 49, 64); border-style: solid; border-width: 0.606061px;">
<table>
<thead>
<tr>
<th>Property</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>font-family</code></td>
<td>Monospace fonts for terminal aesthetic</td>
</tr>
<tr>
<td><code>background-color</code></td>
<td>Uses <code>--matrix-black</code> variable</td>
</tr>
<tr>
<td><code>color</code></td>
<td>Uses <code>--matrix-green</code> variable</td>
</tr>
<tr>
<td><code>min-height: 100vh</code></td>
<td>Full viewport height minimum</td>
</tr>
<tr>
<td><code>overflow-x: hidden</code></td>
<td>Prevents horizontal scroll</td>
</tr>
<tr>
<td><code>position: relative</code></td>
<td>Establishes positioning context for pseudo-elements</td>
</tr>
</tbody>
</table>
</div>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">CRT Scanline Effects</h3>

<p>Two pseudo-elements create vintage monitor effects:</p>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">body::before {
    content: '';
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: linear-gradient(180deg, transparent 95%, rgba(0, 255, 0, 0.1) 100%), repeating-linear-gradient(0deg, transparent 0px, transparent 2px, rgba(0, 255, 0, 0.03) 3px);
    pointer-events: none;
    z-index: -1;
}
</code></pre>

<p><strong>Effect:</strong> Creates subtle horizontal scanlines reminiscent of old CRT monitors. The <code>linear-gradient</code> creates vertical banding, while <code>repeating-linear-gradient</code> creates fine horizontal lines.</p>

<hr style="background-color: rgb(52, 49, 64); border-width: medium; border-style: none; block-size: 1px; margin-inline: auto; margin-block: 1rem; padding: 0px; inline-size: 200px; max-inline-size: 200px; opacity: 0.6;">

<h2 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.25rem; font-weight: 600; line-height: 1.3; margin-block: 1.25rem 0.625rem; margin-inline: 0px;">🧭 Navigation Bar (Lines 66–100)</h2>

<p>Sticky header containing game selector dropdown, region controls, update timestamp, and external links.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Container Styling</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">.game-selector {
    position: sticky;
    top: 0;
    background: var(--matrix-dark-green);
    border-bottom: 2px solid var(--matrix-dim-green);
    padding: 1rem 2rem;
    box-shadow: 0 4px 20px rgba(0, 255, 0, 0.2);
    z-index: 100;
    backdrop-filter: blur(5px);
}
</code></pre>

<div class="markdown-table-wrapper" style="inline-size: 743.996px; overflow-x: auto; margin-block: 1.5rem; margin-inline: 0px; border-radius: 0.5rem; border-color: rgb(52, 49, 64); border-style: solid; border-width: 0.606061px;">
<table>
<thead>
<tr>
<th>Property</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>position: sticky</code></td>
<td>Sticks navbar to viewport top when scrolling</td>
</tr>
<tr>
<td><code>top: 0</code></td>
<td>Aligns to viewport top</td>
</tr>
<tr>
<td><code>background</code></td>
<td>Uses <code>--matrix-dark-green</code> variable</td>
</tr>
<tr>
<td><code>border-bottom</code></td>
<td>2px dim green line separating nav from content</td>
</tr>
<tr>
<td><code>box-shadow</code></td>
<td>Glowing green shadow effect</td>
</tr>
<tr>
<td><code>z-index: 100</code></td>
<td>Ensures nav stays above content during scroll</td>
</tr>
<tr>
<td><code>backdrop-filter</code></td>
<td>Blurs content behind navbar for depth</td>
</tr>
</tbody>
</table>
</div>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Game Dropdown (#gameSelect)</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">#gameSelect {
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
</code></pre>

<p><strong>Hover/Focus States:</strong> Border brightens to light green color. Both inner and outer glows intensify for visual feedback. Outline removed and replaced with custom green glow effect for accessibility.</p>

<hr style="background-color: rgb(52, 49, 64); border-width: medium; border-style: none; block-size: 1px; margin-inline: auto; margin-block: 1rem; padding: 0px; inline-size: 200px; max-inline-size: 200px; opacity: 0.6;">

<h2 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.25rem; font-weight: 600; line-height: 1.3; margin-block: 1.25rem 0.625rem; margin-inline: 0px;">📦 Main Content Container (Lines 101–120)</h2>

<p>Dynamic DOM injection target for event cards and statistics.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Container</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">.container {
    max-width: 100%;
    margin: 0 auto;
    padding: 0.5rem 2rem 2rem;
}
</code></pre>

<ul>
<li><code>max-width: 100%</code> – Allows full-width content</li>
<li><code>margin: 0 auto</code> – Centers content horizontally</li>
<li><code>padding: 0.5rem 2rem 2rem</code> – Breathing room around content</li>
</ul>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Heading Styles (h1, h2, h3)</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">h1, h2, h3 {
    color: var(--matrix-light-green);
    text-transform: uppercase;
    letter-spacing: 0.125rem;
    margin-bottom: 1rem;
    position: relative;
    text-shadow: 0 0 10px rgba(0, 255, 0, 0.5), 0 0 20px rgba(0, 255, 0, 0.3);
}
</code></pre>

<p><strong>Purpose:</strong> Forces all caps for terminal feel. Character spacing for readability. Neon glow effect with two layers for depth.</p>

<hr style="background-color: rgb(52, 49, 64); border-width: medium; border-style: none; block-size: 1px; margin-inline: auto; margin-block: 1rem; padding: 0px; inline-size: 200px; max-inline-size: 200px; opacity: 0.6;">

<h2 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.25rem; font-weight: 600; line-height: 1.3; margin-block: 1.25rem 0.625rem; margin-inline: 0px;">🃏 Event Cards Grid (Lines 121–175)</h2>

<p>Grid layout displaying individual event countdown cards with hover animations and urgency states.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Grid Layout</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">.events-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(21.875rem, 1fr));
    gap: 1rem;
    margin-top: 1rem;
}
</code></pre>

<p><strong>Purpose:</strong> Responsive columns that auto-fill available width. Minimum card width is 350px (21.875rem). Gap sets 16px space between cards.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Individual Card</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">.event-card {
    background: var(--matrix-terminal-bg);
    border: 1px solid var(--matrix-dim-green);
    padding: 1.5rem;
    position: relative;
    transition: all 0.3s ease;
    box-shadow: 0 0 10px rgba(0, 255, 0, 0.1), inset 0 0 20px rgba(0, 255, 0, 0.05);
    overflow: hidden;
}
</code></pre>

<div class="markdown-table-wrapper" style="inline-size: 743.996px; overflow-x: auto; margin-block: 1.5rem; margin-inline: 0px; border-radius: 0.5rem; border-color: rgb(52, 49, 64); border-style: solid; border-width: 0.606061px;">
<table>
<thead>
<tr>
<th>Property</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>background</code></td>
<td>Dark card background using terminal bg variable</td>
</tr>
<tr>
<td><code>border</code></td>
<td>1px dim green border</td>
</tr>
<tr>
<td><code>transition</code></td>
<td>Smooth animations on hover/state change</td>
</tr>
<tr>
<td><code>box-shadow</code></td>
<td>Outer + inner glow layers</td>
</tr>
<tr>
<td><code>overflow: hidden</code></td>
<td>Clips decorative pseudo-elements</td>
</tr>
<tr>
<td><code>position: relative</code></td>
<td>Needed for absolute positioned pseudo-elements</td>
</tr>
</tbody>
</table>
</div>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Animated Border Top (::before)</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">.event-card::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 2px;
    background: linear-gradient(90deg, transparent, var(--matrix-light-green), transparent);
    animation: pulse-border 3s infinite;
}
</code></pre>

<p><strong>Effect:</strong> 2px bright green line across top edge pulses via <code>pulse-border</code> keyframe animation every 3 seconds.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Decorative Corner (::after)</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">.event-card::after {
    content: '■ ■ ■ ■';
    position: absolute;
    bottom: 5px;
    right: 10px;
    font-size: 0.5rem;
    color: var(--matrix-dim-green);
    letter-spacing: 2px;
}
</code></pre>

<p><strong>Purpose:</strong> Small decorative squares in bottom-right corner for terminal window aesthetic.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Hover Effect</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">.event-card:hover {
    border-color: var(--matrix-light-green);
    box-shadow: 0 0 20px rgba(0, 255, 0, 0.3), inset 0 0 30px rgba(0, 255, 0, 0.1);
    transform: translateY(-5px);
}
</code></pre>

<p><strong>Effects on hover:</strong> Border brightens, shadows intensify (both outer and inner), card lifts upward 5 pixels.</p>

<hr style="background-color: rgb(52, 49, 64); border-width: medium; border-style: none; block-size: 1px; margin-inline: auto; margin-block: 1rem; padding: 0px; inline-size: 200px; max-inline-size: 200px; opacity: 0.6;">

<h2 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.25rem; font-weight: 600; line-height: 1.3; margin-block: 1.25rem 0.625rem; margin-inline: 0px;">⏱️ Countdown Timers (Lines 176–220)</h2>

<p>Timer displays with urgency states (urgent/warning/expired) and glowing animations.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Base Timer Container</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">.countdown {
    display: flex;
    justify-content: space-around;
    margin-top: 1rem;
    padding: 0.75rem;
    background: rgba(0, 255, 0, 0.05);
    border: 1px dashed var(--matrix-dim-green);
}
</code></pre>

<p><strong>Purpose:</strong> Flexbox distributes timer segments evenly. Dashed border for technical/engineering feel. Subtle green tint background.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Timer Segments</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">.countdown-value {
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
</code></pre>

<div class="markdown-table-wrapper" style="inline-size: 743.996px; overflow-x: auto; margin-block: 1.5rem; margin-inline: 0px; border-radius: 0.5rem; border-color: rgb(52, 49, 64); border-style: solid; border-width: 0.606061px;">
<table>
<thead>
<tr>
<th>Element</th>
<th>Size</th>
<th>Color</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>.countdown-value</code></td>
<td>1.5rem</td>
<td>Light Green</td>
<td>Days/Hours/Minutes/Seconds digits</td>
</tr>
<tr>
<td><code>.countdown-label</code></td>
<td>0.7rem</td>
<td>Dim Green</td>
<td>DAYS, HRS, MIN, SEC labels</td>
</tr>
</tbody>
</table>
</div>

<hr style="background-color: rgb(52, 49, 64); border-width: medium; border-style: none; block-size: 1px; margin-inline: auto; margin-block: 1rem; padding: 0px; inline-size: 200px; max-inline-size: 200px; opacity: 0.6;">

<h2 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.25rem; font-weight: 600; line-height: 1.3; margin-block: 1.25rem 0.625rem; margin-inline: 0px;">🔴 Urgency States (Lines 221–280)</h2>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Urgent (&lt; 7 Days Remaining)</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">.countdown.urgent {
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
</code></pre>

<p><strong>Visual:</strong> Red border and text with blinking animation (1 second cycle) to draw immediate attention.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Warning (7–14 Days Remaining)</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">.countdown.warning {
    border-color: #ffe600;
    box-shadow: 0 0 10px rgba(255, 230, 0, 0.3);
}

.countdown.warning .countdown-value,
.countdown.warning .countdown-label {
    color: #ffe600;
    text-shadow: 0 0 10px rgba(255, 230, 0, 0.8);
}
</code></pre>

<p><strong>Visual:</strong> Yellow/amber color with glow effect for moderate urgency without blinking.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Expired (Past Deadline)</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">.countdown.expired {
    border-color: #5a1a1a;
    background: rgba(90, 26, 26, 0.2);
    box-shadow: 0 0 15px rgba(90, 26, 26, 0.4);
}

.countdown.expired .countdown-value {
    color: #5a1a1a;
    font-size: 1.2rem;
}
</code></pre>

<p><strong>Visual:</strong> Dark red/maroon subdued appearance with smaller digits for inactive events.</p>

<hr style="background-color: rgb(52, 49, 64); border-width: medium; border-style: none; block-size: 1px; margin-inline: auto; margin-block: 1rem; padding: 0px; inline-size: 200px; max-inline-size: 200px; opacity: 0.6;">

<h2 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.25rem; font-weight: 600; line-height: 1.3; margin-block: 1.25rem 0.625rem; margin-inline: 0px;">⚙️ Special Cards (Lines 281–350)</h2>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Server Reset Card</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">.server-reset-card {
    background-color: #050a0a;
    border: 2px solid #00ffff;
    box-shadow: none;
    outline: none;
}
</code></pre>

<p><strong>Purpose:</strong> Distinguished from regular events with cyan/turquoise theme instead of green. Reset time displayed as black text on cyan background pill.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Maintenance Card</h3>

<pre><code style="font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, &quot;Liberation Mono&quot;, &quot;Courier New&quot;, monospace; font-size: 1em; white-space: pre-wrap; line-height: 1;">.maintenance-active {
    border-color: #00cccc;
    background-color: #0a1a1a;
}

.maintenance-active .countdown-value {
    color: #00cccc;
    text-shadow: 0 0 15px rgba(0, 204, 204, 1);
    animation: blink 0.5s infinite;
}
</code></pre>

<p><strong>Visual:</strong> Faster blink (0.5s instead of 1s) indicates servers currently offline. Stronger cyan glow effect.</p>

<hr style="background-color: rgb(52, 49, 64); border-width: medium; border-style: none; block-size: 1px; margin-inline: auto; margin-block: 1rem; padding: 0px; inline-size: 200px; max-inline-size: 200px; opacity: 0.6;">

<h2 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.25rem; font-weight: 600; line-height: 1.3; margin-block: 1.25rem 0.625rem; margin-inline: 0px;">🌈 Light Mode Theme (Lines 351–400)</h2>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Activation</h3>

<p>Add <code>.light-mode</code> class to <code>&lt;body&gt;</code> element to activate light theme with inverted colors.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Variable Swaps</h3>

<div class="markdown-table-wrapper" style="inline-size: 743.996px; overflow-x: auto; margin-block: 1.5rem; margin-inline: 0px; border-radius: 0.5rem; border-color: rgb(52, 49, 64); border-style: solid; border-width: 0.606061px;">
<table>
<thead>
<tr>
<th>Variable</th>
<th>Original</th>
<th>Light Mode</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>--matrix-black</code></td>
<td><code>#000000</code></td>
<td><code>#f0f2f0</code> (off-white)</td>
</tr>
<tr>
<td><code>--matrix-green</code></td>
<td><code>#00ff00</code></td>
<td><code>#0a5c0a</code> (dark green text)</td>
</tr>
<tr>
<td><code>--matrix-terminal-bg</code></td>
<td><code>#0d0d0d</code></td>
<td><code>#ffffff</code> (white cards)</td>
</tr>
</tbody>
</table>
</div>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Reduced Effects</h3>

<p>Scanlines nearly invisible (<code>opacity: 0.05</code>), text shadows removed for readability on white background.</p>

<hr style="background-color: rgb(52, 49, 64); border-width: medium; border-style: none; block-size: 1px; margin-inline: auto; margin-block: 1rem; padding: 0px; inline-size: 200px; max-inline-size: 200px; opacity: 0.6;">

<h2 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.25rem; font-weight: 600; line-height: 1.3; margin-block: 1.25rem 0.625rem; margin-inline: 0px;">📱 Responsive Breakpoints (Lines 401–500)</h2>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Desktop (&gt; 768px)</h3>

<p>Full-size YouTube avatar near update status. Single-column event cards. Zoom controls at <code>left: 370px</code>.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Mobile (≤ 768px)</h3>

<p>Stats boxes become 2-column grid. Event cards become 2-column grid. Avatar moved closer to right edge. Font sizes reduced for smaller screens.</p>

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">Ultra-Mobile (&lt; 350px)</h3>

<p>Avatar shrinks to 42px. Game selector font-size reduced to 0.6rem. Report button hides text (icon only).</p>

<hr style="background-color: rgb(52, 49, 64); border-width: medium; border-style: none; block-size: 1px; margin-inline: auto; margin-block: 1rem; padding: 0px; inline-size: 200px; max-inline-size: 200px; opacity: 0.6;">

<h2 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.25rem; font-weight: 600; line-height: 1.3; margin-block: 1.25rem 0.625rem; margin-inline: 0px;">📊 CSS Architecture Summary</h2>

<div class="markdown-table-wrapper" style="inline-size: 743.996px; overflow-x: auto; margin-block: 1.5rem; margin-inline: 0px; border-radius: 0.5rem; border-color: rgb(52, 49, 64); border-style: solid; border-width: 0.606061px;">
<table>
<thead>
<tr>
<th>Section</th>
<th>Purpose</th>
<th>Key Techniques</th>
</tr>
</thead>
<tbody>
<tr>
<td>:root Variables</td>
<td>Color palette definition</td>
<td>CSS custom properties</td>
</tr>
<tr>
<td>Base Styles</td>
<td>Reset + typography</td>
<td>Pseudo-elements for CRT effects</td>
</tr>
<tr>
<td>Navigation</td>
<td>Header bar styling</td>
<td>Sticky positioning, backdrop filter</td>
</tr>
<tr>
<td>Event Cards</td>
<td>Grid + card components</td>
<td>CSS Grid, hover transitions, pseudo-elements</td>
</tr>
<tr>
<td>Urgency States</td>
<td>Timer color coding</td>
<td>Class modifiers, keyframe animations</td>
</tr>
<tr>
<td>Light Mode</td>
<td>Theme override</td>
<td>Class-based variable swaps</td>
</tr>
<tr>
<td>Responsive</td>
<td>Mobile adaptation</td>
<td>Media queries, flexible grids</td>
</tr>
</tbody>
</table>
</div>

<blockquote style="margin: 0px; padding: 0px; margin-block: 1.5rem; margin-inline: 0px; padding-block: 1rem; padding-inline: 1.5rem; border-inline-start: 3.63636px solid rgb(138, 110, 255); background-color: rgb(41, 39, 51); font-style: italic;">

<h3 style="box-sizing: inherit; display: block; margin: 0px; font-size: 1.125rem; font-weight: 600; line-height: 1.4; margin-block: 1rem 0.5rem; margin-inline: 0px;">⚠️ Technical Implementation Notes</h3>

<ul>
<li>All CSS variables use <code>var()</code> syntax for centralized theming</li>
<li>CRT scanline effects use fixed position pseudo-elements with <code>pointer-events: none</code></li>
<li>Event card animations use <code>transition</code> for smooth hover effects</li>
<li>Urgency states rely on JavaScript adding/removing classes (<code>urgent</code>, <code>warning</code>, <code>expired</code>)</li>
<li>Light mode uses class-based variable overrides at root level</li>
<li>Responsive breakpoints use <code>@media</code> queries at 768px and 350px thresholds</li>
</ul>
</blockquote>