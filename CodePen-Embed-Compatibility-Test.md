This page tests CodePen embedding in a saved GitHub Wiki page. The embed attempts below are raw markup, not fenced code blocks.

Source Pen: [PsWasmDemo by Shaw](https://codepen.io/editor/shshaw/pen/01a06d41-1b6a-77ea-a50a-4146d4fdc8f1).

HTML, WordPress shortcode, and iframe snippets were copied from that Pen's Embed dialog. Prefill uses a minimal HTML/CSS/JavaScript probe: a working embed must display **CodePen prefill JavaScript ran.** inside an interactive CodePen frame. This separates embed support from PSWasm runtime loading.

## 1. HTML recommended

<p class="codepen" data-height="300" data-pen-title="PsWasmDemo" data-version="2" data-default-tab="html,result" data-slug-hash="ByWjrGj" data-user="shshaw" style="height: 300px; box-sizing: border-box; display: flex; align-items: center; justify-content: center; border: 2px solid; margin: 1em 0; padding: 1em;">
  <span>See the Pen <a href="https://codepen.io/editor/shshaw/pen/01a06d41-1b6a-77ea-a50a-4146d4fdc8f1">
  PsWasmDemo</a> by Shaw (<a href="https://codepen.io/shshaw">@shshaw</a>)
  on <a href="https://codepen.io">CodePen</a>.</span>
</p>
<script async src="https://public.codepenassets.com/embed/index.js"></script>

## 2. WordPress shortcode

[codepen_embed height="300" pen_title="PsWasmDemo" version="2" default_tab="html,result" slug_hash="ByWjrGj" user="shshaw"]See the Pen <a href="https://codepen.io/editor/shshaw/pen/01a06d41-1b6a-77ea-a50a-4146d4fdc8f1">
  PsWasmDemo</a> by Shaw (<a href="https://codepen.io/shshaw">@shshaw</a>)
  on <a href="https://codepen.io">CodePen</a>.[/codepen_embed]

## 3. Iframe

<iframe height="300" style="width: 100%;" scrolling="no" title="PsWasmDemo" src="https://codepen.io/editor/shshaw/embed/01a06d41-1b6a-77ea-a50a-4146d4fdc8f1?default-tab=html%2Cresult" frameborder="no" loading="lazy" allowtransparency="true">
  See the Pen <a href="https://codepen.io/editor/shshaw/pen/01a06d41-1b6a-77ea-a50a-4146d4fdc8f1">
  PsWasmDemo</a> by Shaw (<a href="https://codepen.io/shshaw">@shshaw</a>)
  on <a href="https://codepen.io">CodePen</a>.
</iframe>

## 4. Prefill Embed

<div class="codepen" data-height="300" data-pen-title="CodePen Wiki Prefill Probe" data-version="2" data-default-tab="html,result" data-prefill='{"title":"CodePen Wiki Prefill Probe"}'>
<pre data-lang="html">&lt;p id="prefill-result"&gt;Waiting for the embedded JavaScript.&lt;/p&gt;</pre>
<pre data-lang="css">#prefill-result { color: green; font: 18px sans-serif; }</pre>
<pre data-lang="js">document.getElementById("prefill-result").textContent = "CodePen prefill JavaScript ran.";</pre>
</div>
<script async src="https://public.codepenassets.com/embed/index.js"></script>

## 5. Markdown link control

[Run and edit PsWasmDemo on CodePen](https://codepen.io/editor/shshaw/pen/01a06d41-1b6a-77ea-a50a-4146d4fdc8f1)

## Verification criteria

A working embed must create a CodePen iframe and display its interactive result. Fallback links, printed shortcode, or static source text are not interactive embeds. The saved page's rendered content will be checked for CodePen iframe and script elements.
