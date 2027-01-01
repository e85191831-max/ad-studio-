<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ad Studio — TikTok Shop Creative Workspace</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0b0b0f; --surface:#141419; --surface-2:#1b1b22; --surface-3:#23232c;
    --border:#2a2a34; --border-soft:#20202a;
    --ink:#f2f2f5; --muted:#9a9aa8; --faint:#7c7c8a;
    --accent:#fe2c55; --accent-soft:rgba(254,44,85,.14); --cyan:#25f4ee;
    --ok:#3ddc84; --warn:#f5b83d; --bad:#ff5c5c;
    --r:10px; --r-sm:7px;
    --font-ui:"Space Grotesk",ui-sans-serif,sans-serif;
    --font-mono:"IBM Plex Mono",ui-monospace,monospace;
    --r-lg:16px;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html,body{height:100%}
  body{
    background:var(--bg); color:var(--ink); font-family:var(--font-ui);
    font-size:14px; line-height:1.5; overflow:hidden;
  }
  button{font-family:inherit;cursor:pointer}
  input,select,textarea{font-family:inherit;color:var(--ink);background:var(--surface-2);
    border:1px solid var(--border);border-radius:var(--r-sm);padding:9px 12px;font-size:14px;width:100%}
  input:focus,select:focus,textarea:focus{outline:2px solid var(--accent);outline-offset:-1px;border-color:transparent}
  textarea{resize:vertical;min-height:60px}
  label{display:block;font-size:12px;color:var(--muted);margin-bottom:6px;letter-spacing:.02em}

  /* ---------- shell ---------- */
  .shell{display:grid;grid-template-columns:210px 1fr;height:100vh}
  .side{background:var(--surface);border-right:1px solid var(--border-soft);
    display:flex;flex-direction:column;padding:18px 12px;gap:2px}
  .brand{padding:4px 10px 18px;font-weight:700;font-size:17px;letter-spacing:-.01em}
  .brand .dot{color:var(--accent)}
  .brand small{display:block;font-weight:400;font-size:11px;color:var(--faint);letter-spacing:.06em;text-transform:uppercase;margin-top:2px}
  .nav-btn{display:flex;align-items:center;gap:10px;width:100%;text-align:left;background:none;border:none;
    color:var(--muted);padding:10px 10px;border-radius:var(--r-sm);font-size:14px;font-weight:500}
  .nav-btn:hover{background:var(--surface-2);color:var(--ink)}
  .nav-btn.active{background:var(--accent-soft);color:var(--ink)}
  .nav-btn .num{font-family:var(--font-mono);font-size:11px;color:var(--faint);margin-left:auto}
  .nav-btn.active .num{color:var(--accent)}
  .side-foot{margin-top:auto;padding:10px;font-size:11px;color:var(--faint);border-top:1px solid var(--border-soft)}

  .main{overflow-y:auto;padding:28px 34px 60px}
  .pane{display:none;max-width:960px}
  .pane.active{display:block}
  h1{font-size:22px;font-weight:700;letter-spacing:-.01em;margin-bottom:4px}
  .sub{color:var(--muted);font-size:13px;margin-bottom:24px}
  .card{background:var(--surface);border:1px solid var(--border-soft);border-radius:var(--r);padding:20px;margin-bottom:16px}
  .card h2{font-size:13px;text-transform:uppercase;letter-spacing:.08em;color:var(--muted);
    margin-bottom:16px;font-weight:600}
  .grid-2{display:grid;grid-template-columns:1fr 1fr;gap:14px}
  .grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
  @media (max-width:860px){.grid-2,.grid-3{grid-template-columns:1fr}}

  .btn{background:var(--accent);color:#fff;border:none;border-radius:var(--r-sm);
    padding:10px 18px;font-size:14px;font-weight:600}
  .btn:hover{filter:brightness(1.12)}
  .btn.ghost{background:var(--surface-3);color:var(--ink);border:1px solid var(--border)}
  .btn.ghost:hover{border-color:var(--faint)}
  .btn.sm{padding:6px 12px;font-size:12.5px}
  .btn.danger{background:var(--surface-3);color:var(--bad);border:1px solid var(--border)}

  /* ---------- hooks ---------- */
  .tag-row{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:18px}
  .tag{background:var(--surface-2);border:1px solid var(--border);color:var(--muted);
    border-radius:999px;padding:6px 14px;font-size:12.5px;font-weight:500}
  .tag:hover{color:var(--ink)}
  .tag.active{background:var(--accent-soft);border-color:var(--accent);color:var(--ink)}
  .hook-card{background:var(--surface-2);border:1px solid var(--border-soft);border-radius:var(--r);
    padding:16px 18px;margin-bottom:12px;display:flex;gap:14px;align-items:flex-start}
  .hook-card .meta{flex:1;min-width:0}
  .hook-type{font-family:var(--font-mono);font-size:11px;color:var(--cyan);letter-spacing:.04em;text-transform:uppercase}
  .hook-text{font-size:16px;font-weight:600;margin:4px 0 6px;line-height:1.35}
  .hook-note{font-size:12px;color:var(--muted)}
  .icon-btn{background:none;border:1px solid var(--border);color:var(--muted);border-radius:var(--r-sm);
    padding:6px 12px;font-size:12px;white-space:nowrap}
  .icon-btn:hover{color:var(--ink);border-color:var(--faint)}
  .toast{position:fixed;bottom:24px;left:50%;transform:translateX(-50%) translateY(80px);
    background:var(--surface-3);border:1px solid var(--border);color:var(--ink);
    padding:10px 20px;border-radius:999px;font-size:13px;transition:transform .25s;z-index:99}
  .toast.show{transform:translateX(-50%) translateY(0)}

  /* ---------- script ---------- */
  .script-block{border-left:2px solid var(--accent);padding:12px 16px;margin-bottom:10px;background:var(--surface-2);border-radius:0 var(--r-sm) var(--r-sm) 0}
  .script-block .beat{font-family:var(--font-mono);font-size:11px;color:var(--cyan);text-transform:uppercase;letter-spacing:.05em}
  .script-block .time{font-family:var(--font-mono);font-size:11px;color:var(--faint)}
  .script-block p{margin-top:4px}

  /* ---------- storyboard ---------- */
  .shots{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:14px}
  .shot{position:relative}
  .frame{aspect-ratio:9/16;background:var(--surface-3);border:1px solid var(--border);border-radius:var(--r-sm);
    padding:12px;display:flex;flex-direction:column;gap:8px;overflow:auto}
  .frame .f-num{font-family:var(--font-mono);font-size:11px;color:var(--accent)}
  .frame .f-visual{font-size:11px;color:var(--cyan);font-family:var(--font-mono)}
  .frame textarea{flex:1;font-size:12px;min-height:60px;background:transparent;border:none;padding:0}
  .frame textarea:focus{outline:none}
  .shot .del{position:absolute;top:-8px;right:-8px;background:var(--surface-3);border:1px solid var(--border);
    color:var(--faint);width:22px;height:22px;border-radius:50%;font-size:12px;line-height:1;display:none}
  .shot:hover .del{display:block}
  .shot .del:hover{color:var(--bad)}
  .timeline{height:4px;margin-top:8px;background:var(--surface-3);border-radius:2px;overflow:hidden}
  .timeline span{display:block;height:100%;background:var(--accent);border-radius:2px}

  /* ---------- tracker ---------- */
  table{width:100%;min-width:660px;border-collapse:collapse;font-size:13.5px}
  #trackTable input:not([data-k="spend"]):not([data-k="roas"]){min-width:120px}
  th{text-align:left;font-size:11px;text-transform:uppercase;letter-spacing:.07em;color:var(--faint);
    padding:10px 12px;border-bottom:1px solid var(--border);font-weight:600}
  td{padding:12px;border-bottom:1px solid var(--border-soft);vertical-align:middle}
  tr:hover td{background:var(--surface-2)}
  .status{border:none;border-radius:999px;padding:4px 12px;font-size:12px;font-weight:600;
    background:var(--surface-3);color:var(--muted)}
  .status option{color:var(--ink);background:var(--surface-3)}
  .status.s-draft{color:var(--muted)}
  .status.s-testing{color:var(--warn);background:rgba(245,184,61,.12)}
  .status.s-winner{color:var(--ok);background:rgba(61,220,132,.12)}
  .status.s-loser{color:var(--bad);background:rgba(255,92,92,.12)}
  .metric{font-family:var(--font-mono);font-size:13px}
  .metric input{width:70px;font-family:var(--font-mono);font-size:13px;padding:5px 8px;text-align:right}
  .thumb{width:34px;height:34px;border-radius:var(--r-sm);display:flex;align-items:center;justify-content:center;
    font-weight:700;font-size:14px;background:var(--surface-3);border:1px solid var(--border)}
  .empty{padding:40px 20px;text-align:center;color:var(--faint);font-size:13.5px}
  .modal-backdrop{position:fixed;inset:0;background:rgba(0,0,0,.6);display:flex;align-items:center;justify-content:center;z-index:50;padding:20px}
  .modal{background:var(--surface);border:1px solid var(--border);border-radius:var(--r-lg);padding:24px;width:min(430px,100%);max-height:90vh;overflow:auto}
  .modal h2{font-size:15px;font-weight:700;margin-bottom:8px}
  .modal .hint{font-size:12px;color:var(--muted);line-height:1.6}
  .modal label{margin-top:14px}
  .modal .row{display:flex;gap:8px;margin-top:18px;flex-wrap:wrap}
  .ai-status{margin-top:12px;font-size:12.5px;min-height:18px}
  .ai-status.ok{color:var(--ok)} .ai-status.err{color:var(--bad)}
  .ai-badge{display:inline-block;font-family:var(--font-mono);font-size:10px;color:var(--cyan);
    border:1px solid var(--border);border-radius:4px;padding:1px 6px;vertical-align:middle}
  kbd{font-family:var(--font-mono);font-size:11px;background:var(--surface-3);border:1px solid var(--border);
    border-radius:4px;padding:1px 6px;color:var(--muted)}
  @media (max-width:760px){
    .shell{grid-template-columns:1fr;grid-template-rows:auto 1fr;height:100vh}
    .side{flex-direction:row;align-items:center;gap:2px;overflow-x:auto;position:relative;
      border-right:none;border-bottom:1px solid var(--border-soft);padding:10px 14px}
    .side::after{content:"";position:absolute;right:0;top:0;bottom:0;width:22px;
      background:linear-gradient(to right,transparent,var(--surface));pointer-events:none}
    .brand{padding:0 12px 0 0;font-size:15px;white-space:nowrap}
    .brand small{display:none}
    .nav-btn{white-space:nowrap;padding:10px 12px;font-size:13px}
    .nav-btn .num{display:none}
    .side-foot{display:none}
    .main{padding:18px 16px 60px}
  }
  @media (prefers-reduced-motion: reduce){*{transition:none!important;animation:none!important}}
</style>
</head>
<body>
<div class="shell">
  <aside class="side">
    <div class="brand">Ad Studio<span class="dot">.</span><small>TikTok Shop Creatives</small></div>
    <button class="nav-btn active" data-pane="brief">Campaign Brief <span class="num">01</span></button>
    <button class="nav-btn" data-pane="hooks">Hook Generator <span class="num">02</span></button>
    <button class="nav-btn" data-pane="script">Script Builder <span class="num">03</span></button>
    <button class="nav-btn" data-pane="story">Storyboard <span class="num">04</span></button>
    <button class="nav-btn" data-pane="tracker">Creative Tracker <span class="num">05</span></button>
    <button class="nav-btn" id="aiSettingsBtn">⚙ AI Settings <span class="num">AI</span></button>
    <div class="side-foot" id="briefStatus">No brief yet</div>
  </aside>

  <main class="main">

    <!-- 01 BRIEF -->
    <section class="pane active" id="pane-brief">
      <h1>Campaign Brief</h1>
      <p class="sub">Fill the brief once — hooks, scripts and storyboards pull from it. Everything saves in your browser.</p>
      <div class="card">
        <h2>Product</h2>
        <div class="grid-2">
          <div><label>Product name</label><input id="b-name" placeholder="e.g. Glow Drops Serum"></div>
          <div><label>Category</label>
            <select id="b-cat">
              <option value="">Pick a category…</option>
              <option>Beauty / skincare</option><option>Fashion / accessories</option>
              <option>Home / gadgets</option><option>Fitness</option><option>Food / snacks</option>
              <option>Pet</option><option>Kids / baby</option><option>Tech</option><option>Other</option>
            </select>
          </div>
          <div><label>Main pain point it solves</label><input id="b-pain" placeholder="e.g. dry skin that ruins makeup by noon"></div>
          <div><label>Price</label><input id="b-price" placeholder="$24.99"></div>
        </div>
      </div>
      <div class="card">
        <h2>Audience</h2>
        <div class="grid-2">
          <div><label>Who is this for</label><input id="b-audience" placeholder="e.g. girls 18–26 who do their own makeup"></div>
          <div><label>Key benefit (one sentence)</label><input id="b-benefit" placeholder="e.g. glass skin in 20 seconds, no 10-step routine"></div>
        </div>
        <div style="margin-top:14px"><label>Anything that makes it sell (social proof, ingredients, guarantee…)</label>
          <textarea id="b-proof" placeholder="e.g. 12,000 sold last month, vegan, 60-day money back"></textarea></div>
      </div>
      <button class="btn" id="saveBrief">Save brief &amp; generate hooks →</button>
    </section>

    <!-- 02 HOOKS -->
    <section class="pane" id="pane-hooks">
      <h1>Hook Generator</h1>
      <p class="sub">First 3 seconds decide everything. Filter by style, click a hook to build a script on it.</p>
      <div class="tag-row" id="hookFilters"></div>
      <div style="margin-bottom:16px;display:flex;gap:10px;align-items:center;flex-wrap:wrap">
        <button class="btn sm" id="aiHooksBtn">✨ Generate 10 AI hooks</button>
        <span class="hint" id="aiHooksStatus" style="color:var(--faint);font-size:12px"></span>
      </div>
      <div id="aiHookList"></div>
      <div id="hookList"></div>
    </section>

    <!-- 03 SCRIPT -->
    <section class="pane" id="pane-script">
      <h1>Script Builder</h1>
      <p class="sub">A 20–30s TikTok Shop ad structure: hook → problem → product → proof → CTA.</p>
      <div id="scriptArea"></div>
      <div style="display:flex;gap:10px;margin-top:6px;flex-wrap:wrap">
        <button class="btn ghost sm" id="regenScript">↻ Regenerate variations</button>
        <button class="btn ghost sm" id="aiScriptBtn">✨ AI variation</button>
        <button class="btn sm" id="sendBoard">Send to Storyboard →</button>
        <button class="btn ghost sm" id="sendTracker">Save to Tracker →</button>
      </div>
    </section>

    <!-- 04 STORYBOARD -->
    <section class="pane" id="pane-story">
      <h1>Storyboard</h1>
      <p class="sub">9:16 frames, one beat per shot. Edit text in-frame; export copies the full board.</p>
      <div style="display:flex;gap:10px;margin-bottom:18px;flex-wrap:wrap">
        <button class="btn sm" id="addShot">+ Add shot</button>
        <button class="btn ghost sm" id="copyBoard">Copy storyboard</button>
        <button class="btn danger sm" id="clearBoard">Clear</button>
      </div>
      <div class="shots" id="shotGrid"></div>
    </section>

    <!-- 05 TRACKER -->
    <section class="pane" id="pane-tracker">
      <h1>Creative Tracker</h1>
      <p class="sub">Every variant you're testing, with status and spend/ROAS. Saved locally.</p>
      <div style="margin-bottom:16px;display:flex;gap:10px;flex-wrap:wrap"><button class="btn sm" id="addCreative">+ Add creative</button><button class="btn ghost sm" id="batchBtn">⚡ 5 test variants</button><button class="btn ghost sm" id="exportCsv">Export CSV</button></div>
      <div class="card" style="padding:0;overflow-x:auto">
        <table id="trackTable">
          <thead><tr><th style="width:40px"></th><th>Creative</th><th>Hook style</th><th>Status</th>
            <th>Spend</th><th>ROAS</th><th style="width:90px"></th></tr></thead>
          <tbody id="trackBody"></tbody>
        </table>
        <div class="empty" id="trackEmpty">No creatives yet — save a script from the Script Builder, or add one manually.</div>
      </div>
      <div id="trackSummary" style="margin-top:14px;color:var(--muted);font-size:13px"></div>
    </section>

  </main>
</div>
<div class="toast" id="toast"></div>
<div class="modal-backdrop" id="aiModal" style="display:none">
  <div class="modal">
    <h2>AI settings · OpenRouter</h2>
    <p class="hint">Your key is stored only in <b>this browser's</b> local storage and sent only to the provider you set below. It is never part of the app file — the file stays safe to share or deploy. Get a key at <b>openrouter.ai/keys</b>, and never paste a key into a chat with anyone (including me).</p>
    <label>Model</label>
    <input id="ai-model" list="ai-models" placeholder="openai/gpt-4o-mini">
    <datalist id="ai-models">
      <option value="openai/gpt-4o-mini"></option>
      <option value="openai/gpt-4o"></option>
      <option value="anthropic/claude-3.5-sonnet"></option>
      <option value="google/gemini-flash-1.5"></option>
      <option value="meta-llama/llama-3.3-70b-instruct:free"></option>
      <option value="deepseek/deepseek-chat"></option>
    </datalist>
    <p class="hint" style="margin-top:6px">Full list at openrouter.ai/models — anything ending <b>:free</b> costs nothing.</p>
    <label>API key</label>
    <input id="ai-key" type="password" placeholder="sk-or-…">
    <label>Base URL (advanced — testing only)</label>
    <input id="ai-base" placeholder="https://openrouter.ai/api/v1">
    <div class="row">
      <button class="btn sm" id="ai-save">Save</button>
      <button class="btn ghost sm" id="ai-test">Test connection</button>
      <button class="btn ghost sm" id="ai-close">Close</button>
    </div>
    <div class="ai-status hint" id="ai-status"></div>
  </div>
</div>

<script>
/* ================= data ================= */
const HOOKS = [
 {t:"Negative hook", note:"Stop the scroll by calling out the mistake", hooks:[
  "Stop buying {cat} products until you watch this.",
  "You're using {product} wrong — and it's costing you.",
  "If you still {pain}, this is why.",
  "Nobody tells {audience} this about {benefit_lc}."]},
 {t:"Curiosity gap", note:"Open a loop the brain has to close", hooks:[
  "I found the {cat} thing TikTok is obsessed with — here's the truth.",
  "The $ vs {price} debate ends here.",
  "There's a reason 12,000 people bought {product} last month.",
  "I wasn't going to share this {cat} secret, but…"]},
 {t:"POV / relatable", note:"First-person mirror of the buyer", hooks:[
  "POV: you're {audience_lc} and you finally solved {pain}.",
  "POV: it's 7am and your {benefit_lc} routine is 20 seconds long.",
  "Me watching everyone overpay for {cat} when this exists."]},
 {t:"Before / after", note:"Transformation story — needs a results-vary disclaimer, not a side-by-side comparison", hooks:[
  "Two weeks with {product}: my honest results. Results vary — here's mine.",
  "I tested {product} for 14 days so you don't have to.",
  "From {pain} to {benefit_lc} — my experience, and results vary."]},
 {t:"Social proof", note:"Borrow trust from the crowd", hooks:[
  "12,000 sold last month. Here's why {audience_lc} keep reordering {product}.",
  "The {cat} product with 4.9 stars that my whole FYP uses.",
  "My DMs after I recommended {product}:"]},
 {t:"Urgency / offer", note:"Good for live + flash sale pushes", hooks:[
  "{price} today, and I don't know for how long.",
  "If this is on your FYP, it's a sign — {product} is back in stock.",
  "Add to cart before {cat} girlies find this again."]},
 {t:"Listicle", note:"Fast value, easy to watch", hooks:[
  "3 reasons {audience} are obsessed with {product}.",
  "3 things I'd never do again after trying {product}.",
  "Top 3 mistakes {audience} make with {cat}."]},
 {t:"Unboxing", note:"Tactile ASMR open + immediate payoff", hooks:[
  "TikTok made me buy it — {product} unboxing.",
  "It arrived. Let's see if the hype is real.",
  "Wait till you feel this packaging."]},
 {t:"Pattern interrupt", note:"Weird or blunt, resets attention", hooks:[
  "I have 20 seconds to change your {cat} routine.",
  "Delete your {cat} routine. Keep one thing. This.",
  "You didn't find this {cat} page. It found you."]},
 {t:"Direct value", note:"Straight teaching, strongest for demos", hooks:[
 "How to {benefit_lc} without {pain}.",
 "The {cat} step everyone skips that changes everything.",
 "Here's how to get {benefit_lc} for {price}."# ad-studio-