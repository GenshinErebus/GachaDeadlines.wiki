<html><body>
<!--StartFragment--><div class="content-visibility-auto"><h2>Wiki Page: <code>.nojekyll</code> Setup</h2></div><div><div class="message-container code-container w-full min-w-0"><div class="group-hover-opacity-container lumo-code-block"><div class="lumo-code-block-copy-source min-w-0"><div class="lumo-syntax-highlighter" style="background: rgb(40, 44, 52); color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-markdown" style="white-space: pre; background: rgb(40, 44, 52); color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span class="token" style="color: rgb(171, 178, 191);">#</span><span class="token" style="color: rgb(224, 108, 117);"> .nojekyll Configuration Guide</span><span>
</span>
<span>This page explains why </span><span class="token code" style="color: rgb(198, 120, 221);">`.nojekyll`</span><span> is required for the GachaDeadlines event tracker and how to configure it correctly on GitHub Pages.
</span>
<span></span><span class="token" style="color: rgb(171, 178, 191);">##</span><span class="token" style="color: rgb(224, 108, 117);"> 🎯 Overview</span><span>
</span>
<span></span><span class="token" style="font-weight: bold; color: rgb(171, 178, 191);">**</span><span class="token" style="font-weight: bold;">Purpose:</span><span class="token" style="font-weight: bold; color: rgb(171, 178, 191);">**</span><span> Disable Jekyll processing for static assets
</span>
The GachaDeadlines project delivers pre-built HTML/CSS/JavaScript files that must be served exactly as written. GitHub Pages attempts to process all content through Jekyll by default, which would break our build output.

<span></span><span class="token" style="color: rgb(171, 178, 191);">##</span><span class="token" style="color: rgb(224, 108, 117);"> 📋 What Happens Without `.nojekyll`</span><span>
</span>
<span></span><span class="token table table-header-row" style="color: rgb(171, 178, 191);">|</span><span class="token table table-header-row table-header" style="color: rgb(224, 108, 117);"> Issue </span><span class="token table table-header-row" style="color: rgb(171, 178, 191);">|</span><span class="token table table-header-row table-header" style="color: rgb(224, 108, 117);"> Impact </span><span class="token table table-header-row" style="color: rgb(171, 178, 191);">|</span><span class="token table table-header-row table-header" style="color: rgb(224, 108, 117);"> Severity </span><span class="token table table-header-row" style="color: rgb(171, 178, 191);">|</span><span class="token table table-header-row">
</span><span class="token table table-header-row"></span><span class="token table table-line" style="color: rgb(171, 178, 191);">|</span><span class="token table table-line" style="color: rgb(171, 178, 191);">-------</span><span class="token table table-line" style="color: rgb(171, 178, 191);">|</span><span class="token table table-line" style="color: rgb(171, 178, 191);">--------</span><span class="token table table-line" style="color: rgb(171, 178, 191);">|</span><span class="token table table-line" style="color: rgb(171, 178, 191);">----------</span><span class="token table table-line" style="color: rgb(171, 178, 191);">|</span><span class="token table table-line">
</span><span class="token table table-line"></span><span class="token table table-data-rows" style="color: rgb(171, 178, 191);">|</span><span class="token table table-data-rows table-data"> Underscore folders ignored </span><span class="token table table-data-rows" style="color: rgb(171, 178, 191);">|</span><span class="token table table-data-rows table-data"> </span><span class="token table table-data-rows table-data code">`_css`</span><span class="token table table-data-rows table-data">, </span><span class="token table table-data-rows table-data code">`_js`</span><span class="token table table-data-rows table-data">, </span><span class="token table table-data-rows table-data code">`_images`</span><span class="token table table-data-rows table-data"> not served </span><span class="token table table-data-rows" style="color: rgb(171, 178, 191);">|</span><span class="token table table-data-rows table-data"> 🔴 Critical </span><span class="token table table-data-rows" style="color: rgb(171, 178, 191);">|</span><span class="token table table-data-rows">
</span><span class="token table table-data-rows"></span><span class="token table table-data-rows" style="color: rgb(171, 178, 191);">|</span><span class="token table table-data-rows table-data"> Liquid template parsing </span><span class="token table table-data-rows" style="color: rgb(171, 178, 191);">|</span><span class="token table table-data-rows table-data"> HTML tags interpreted as templates </span><span class="token table table-data-rows" style="color: rgb(171, 178, 191);">|</span><span class="token table table-data-rows table-data"> 🔴 Critical </span><span class="token table table-data-rows" style="color: rgb(171, 178, 191);">|</span><span class="token table table-data-rows">
</span><span class="token table table-data-rows"></span><span class="token table table-data-rows" style="color: rgb(171, 178, 191);">|</span><span class="token table table-data-rows table-data"> Build artifacts corrupted </span><span class="token table table-data-rows" style="color: rgb(171, 178, 191);">|</span><span class="token table table-data-rows table-data"> Minified files mangled </span><span class="token table table-data-rows" style="color: rgb(171, 178, 191);">|</span><span class="token table table-data-rows table-data"> 🔴 Critical </span><span class="token table table-data-rows" style="color: rgb(171, 178, 191);">|</span><span class="token table table-data-rows">
</span><span class="token table table-data-rows"></span><span class="token table table-data-rows" style="color: rgb(171, 178, 191);">|</span><span class="token table table-data-rows table-data"> Cache-busting broken </span><span class="token table table-data-rows" style="color: rgb(171, 178, 191);">|</span><span class="token table table-data-rows table-data"> Version strings altered </span><span class="token table table-data-rows" style="color: rgb(171, 178, 191);">|</span><span class="token table table-data-rows table-data"> 🟡 Warning </span><span class="token table table-data-rows" style="color: rgb(171, 178, 191);">|</span><span class="token table table-data-rows">
</span><span class="token table table-data-rows"></span><span>
</span><span></span><span class="token" style="color: rgb(171, 178, 191);">##</span><span class="token" style="color: rgb(224, 108, 117);"> ✅ Configuration Steps</span><span>
</span>
<span></span><span class="token" style="color: rgb(171, 178, 191);">###</span><span class="token" style="color: rgb(224, 108, 117);"> Step 1: Create Empty File</span><span>
</span>
<span>Create a file named exactly </span><span class="token code" style="color: rgb(198, 120, 221);">`.nojekyll`</span><span> (note the leading dot):</span></code></div></div><div class="lumo-code-block-copy lumo-no-copy shadow-lifted group-hover:opacity-100"></div></div></div><p>bash</p>
<h1>Linux/macOS</h1>
<p>touch .nojekyll</p>
<h1>Windows (Command Prompt)</h1>
<p>type nul &gt; .nojekyll</p>
<h1>Git Bash / PowerShell</h1>
<p>New-Item -Path .nojekyll -ItemType File -Force</p>
<code></code></div><div class="content-visibility-auto"><h3>Step 2: Place in Correct Directory</h3>
<p>Location depends on your deployment strategy:</p>
<div class="markdown-table-wrapper">
Deployment Method | Path
-- | --
main branch root | /.nojekyll
gh-pages branch | /.nojekyll
GitHub Actions (docs/ folder) | /docs/.nojekyll
Custom publishing path | {publish_path}/.nojekyll

</div>
<h3>Step 3: Commit and Push</h3></div><div><div class="message-container code-container w-full min-w-0"><div class="group-hover-opacity-container lumo-code-block"><div class="lumo-code-block-copy-source min-w-0"><div class="lumo-syntax-highlighter" style="background: rgb(40, 44, 52); color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-bash" style="white-space: pre; background: rgb(40, 44, 52); color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span class="token" style="color: rgb(97, 175, 239);">git</span><span> </span><span class="token" style="color: rgb(97, 175, 239);">add</span><span> .nojekyll
</span><span></span><span class="token" style="color: rgb(97, 175, 239);">git</span><span> commit -m </span><span class="token" style="color: rgb(152, 195, 121);">"Add .nojekyll to disable Jekyll processing"</span><span>
</span><span></span><span class="token" style="color: rgb(97, 175, 239);">git</span><span> push origin main</span></code></div></div><div class="lumo-code-block-copy lumo-no-copy shadow-lifted group-hover:opacity-100"></div></div></div></div><div class="content-visibility-auto"><h2>🔍 Verification</h2>
<h3>Method 1: Browser Check</h3>
<p>Navigate to <code>https://GenshinErebus.github.io/GachaDeadlines/.nojekyll</code></p>
<p>✅ Expected: <strong>404 Not Found</strong> (file exists but is ignored)<br>
❌ Problem: File downloaded instead of ignored</p>
<h3>Method 2: Developer Tools</h3>
<p>Open Network tab and reload the page:</p></div><div><div class="message-container code-container w-full min-w-0"><div class="group-hover-opacity-container lumo-code-block"><div class="lumo-code-block-copy-source min-w-0"><div class="lumo-syntax-highlighter" style="background: rgb(40, 44, 52); color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-card" style="white-space: pre; background: rgb(40, 44, 52); color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span>Check that underscore folders load:
</span>✓ _css/style.css → 200 OK
✓ _js/script.js → 200 OK
✓ _images/favicon.png → 200 OK</code></div></div><div class="lumo-code-block-copy lumo-no-copy shadow-lifted group-hover:opacity-100"></div></div></div></div><div class="content-visibility-auto"><h3>Method 3: GitHub Pages Settings</h3>
<p>Go to: <strong>Repository → Settings → Pages</strong></p>
<p>Expected display:</p></div><div><div class="message-container code-container w-full min-w-0"><div class="group-hover-opacity-container lumo-code-block"><div class="lumo-code-block-copy-source min-w-0"><div class="lumo-syntax-highlighter" style="background: rgb(40, 44, 52); color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-card" style="white-space: pre; background: rgb(40, 44, 52); color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: &quot;Fira Code&quot;, &quot;Fira Mono&quot;, Menlo, Consolas, &quot;DejaVu Sans Mono&quot;, monospace; direction: ltr; text-align: left; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span>Source: Deploy from a branch
</span>Branch: main / gh-pages
Folder: / (root)
Status: Your site is live at...</code></div></div><div class="lumo-code-block-copy lumo-no-copy shadow-lifted group-hover:opacity-100"></div></div></div></div><div class="content-visibility-auto"><h2>🛠️ Common Issues</h2>
<h3>Issue: Jekyll Still Processing Files</h3>
<p><strong>Symptoms:</strong> HTML files contain Jekyll output (<code>{{ }}</code>, <code>{% %}</code>)</p>
<p><strong>Solution:</strong></p>
<ol>
<li>Confirm <code>.nojekyll</code> exists in correct directory</li>
<li>Wait 2-5 minutes for GitHub Pages rebuild</li>
<li>Hard refresh: <code>Ctrl+F5</code> or <code>Cmd+Shift+R</code></li>
</ol>
<h3>Issue: Folder Not Being Served</h3>
<p><strong>Symptoms:</strong> <code>_assets/</code>, <code>_css/</code>, <code>_js/</code> return 404 errors</p>
<p><strong>Cause:</strong> Jekyll ignores underscore-prefixed directories</p>
<p><strong>Solution:</strong></p>
<ol>
<li>Ensure <code>.nojekyll</code> is present</li>
<li>Rename folders if needed (e.g., <code>_css/</code> → <code>css/</code>)</li>
<li>Clear browser cache</li>
</ol></div><!--EndFragment-->
</body>
</html>