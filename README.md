[index.html](https://github.com/user-attachments/files/28416791/index.html)
# igtkyo<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>IGT-002 — Research Questionnaire</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Sans:wght@300;400;500&family=DM+Mono:wght@300;400&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
html,body{min-height:100%;background:#faf9f7}
#fw{font-family:'DM Sans',sans-serif;background:#faf9f7;padding:0 0 80px}
.shell{max-width:580px;margin:0 auto;padding:0 24px}
.cover{background:#1a1510;padding:48px 40px;position:relative;overflow:hidden}
.cover-grid{position:absolute;inset:0;background-image:repeating-linear-gradient(#ffffff08 0,#ffffff08 1px,transparent 1px,transparent 40px),repeating-linear-gradient(90deg,#ffffff08 0,#ffffff08 1px,transparent 1px,transparent 40px);pointer-events:none}
.cover-stamp{position:absolute;top:24px;right:32px;width:64px;height:64px;border:2px solid #c07850;border-radius:50%;display:flex;align-items:center;justify-content:center;transform:rotate(12deg)}
.cover-stamp-inner{font-family:'DM Mono',monospace;font-size:7px;letter-spacing:1px;color:#c07850;text-align:center;text-transform:uppercase;line-height:1.4}
.cover-eyebrow{font-family:'DM Mono',monospace;font-size:10px;letter-spacing:3px;text-transform:uppercase;color:#7a6a58;margin-bottom:32px}
.cover-title{font-family:'DM Serif Display',serif;font-size:clamp(1.6rem,5vw,2.4rem);color:#faf9f7;line-height:1.2;margin-bottom:6px}
.cover-title em{color:#f0a870;font-style:italic}
.cover-subtitle{font-family:'DM Mono',monospace;font-size:11px;color:#7a6a58;margin-bottom:32px;line-height:1.6}
.cover-meta-row{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:28px}
.cover-meta-item{border-top:0.5px solid #3a3028;padding-top:10px}
.cover-meta-label{font-family:'DM Mono',monospace;font-size:9px;letter-spacing:2px;text-transform:uppercase;color:#5a4a38;margin-bottom:4px}
.cover-meta-val{font-size:13px;color:#c4b8a8;font-weight:500}
.cover-footer{border-top:0.5px solid #3a3028;padding-top:16px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px}
.cover-footer-txt{font-family:'DM Mono',monospace;font-size:9px;color:#5a4a38;letter-spacing:1px;text-transform:uppercase;line-height:1.6}
.begin-btn{padding:10px 24px;background:#c07850;border:none;border-radius:6px;color:#1a1510;font-family:'DM Sans',sans-serif;font-size:13px;font-weight:500;cursor:pointer;transition:all .2s}
.begin-btn:hover{background:#f0a870}
.form-body{padding-top:32px}
.progress-wrap{margin-bottom:28px}
.prog-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px}
.prog-status{font-family:'DM Mono',monospace;font-size:11px;color:#c07850;letter-spacing:1px}
.prog-pct{font-family:'DM Mono',monospace;font-size:11px;color:#7a6a58}
.progress-track{height:2px;background:#e8e4de;border-radius:2px;overflow:hidden}
.progress-fill{height:100%;background:#c07850;border-radius:2px;transition:width .5s ease}
.prog-message{font-family:'DM Mono',monospace;font-size:11px;color:#7a6a58;margin-top:8px;font-style:italic;min-height:16px;transition:opacity .3s}
.qblock{background:#fff;border:0.5px solid #e0ddd8;border-radius:14px;padding:28px;margin-bottom:14px;transition:border-color .3s,opacity .3s}
.qblock.active{border-color:#c07850}
.qblock.locked{opacity:.4;pointer-events:none}
.q-num{font-family:'DM Mono',monospace;font-size:10px;letter-spacing:3px;text-transform:uppercase;color:#c07850;margin-bottom:8px}
.q-text{font-family:'DM Serif Display',serif;font-size:1.1rem;color:#1a1510;line-height:1.5;margin-bottom:6px}
.q-hint{font-family:'DM Mono',monospace;font-size:11px;color:#a89880;margin-bottom:16px;font-style:italic}
.opts{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.opt{padding:11px 14px;border:1.5px solid #e8e4de;border-radius:10px;background:#faf9f7;cursor:pointer;transition:all .2s;display:flex;align-items:center;gap:10px}
.opt:hover{border-color:#c07850;background:#fdf8f4}
.opt.sel{border-color:#c07850;background:#fdf0e8}
.opt-ico{width:26px;height:26px;border-radius:7px;background:#f0ede8;display:flex;align-items:center;justify-content:center;font-size:14px;flex-shrink:0;transition:background .2s}
.opt.sel .opt-ico{background:#f5d8c0}
.opt-lbl{font-size:13px;color:#3a3028;line-height:1.3}
.opt-sub{font-family:'DM Mono',monospace;font-size:10px;color:#a89880;margin-top:1px}
.other-box{margin-top:8px;display:none}
.other-box.show{display:block}
.other-inp{width:100%;padding:10px 14px;border:1.5px solid #e0ddd8;border-radius:8px;background:#faf9f7;font-family:'DM Mono',monospace;font-size:12px;color:#1a1510;outline:none;transition:border-color .2s}
.other-inp:focus{border-color:#c07850}
.other-inp::placeholder{color:#c0b8b0}
.other-confirm{margin-top:8px;padding:8px 16px;border:none;border-radius:7px;background:#1a1510;color:#faf9f7;font-family:'DM Mono',monospace;font-size:11px;cursor:pointer;transition:all .2s;letter-spacing:.5px}
.other-confirm:hover{background:#c07850}
.color-grid{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:10px}
.cswatch{width:38px;height:38px;border-radius:50%;cursor:pointer;border:2.5px solid transparent;transition:all .2s;position:relative}
.cswatch.sel{border-color:#1a1510;transform:scale(1.15)}
.cswatch::after{content:'';position:absolute;inset:-4px;border-radius:50%;border:1.5px solid transparent;transition:border-color .2s}
.cswatch.sel::after{border-color:#c07850}
.section-div{text-align:center;margin:32px 0 24px;position:relative}
.section-div::before{content:'';position:absolute;top:50%;left:0;right:0;height:0.5px;background:#e0ddd8}
.section-div span{position:relative;background:#faf9f7;padding:0 16px;font-family:'DM Mono',monospace;font-size:10px;letter-spacing:2px;text-transform:uppercase;color:#a89880}
.rcard{background:#fff;border:0.5px solid #e0ddd8;border-radius:14px;padding:28px;margin-bottom:14px}
.rlabel{font-family:'DM Mono',monospace;font-size:10px;letter-spacing:2px;text-transform:uppercase;color:#c07850;margin-bottom:8px}
.rq{font-family:'DM Serif Display',serif;font-size:1.05rem;color:#1a1510;margin-bottom:16px}
.tinput{width:100%;padding:11px 14px;border:1.5px solid #e0ddd8;border-radius:8px;background:#faf9f7;font-family:'DM Sans',sans-serif;font-size:14px;color:#1a1510;outline:none;transition:border-color .2s}
.tinput:focus{border-color:#c07850}
.yn-row{display:flex;gap:10px}
.ynb{flex:1;padding:11px;border:1.5px solid #e0ddd8;border-radius:8px;background:#faf9f7;cursor:pointer;font-family:'DM Mono',monospace;font-size:12px;transition:all .2s;color:#3a3028;letter-spacing:.5px}
.ynb:hover{border-color:#c07850}
.ynb.yes.sel{background:#f0faf0;border-color:#4a8a4a;color:#2a5a2a}
.ynb.no.sel{background:#fff0f0;border-color:#c04040;color:#8a2020}
.cal-wrap{margin-top:4px}
.cal-nav{display:flex;align-items:center;justify-content:space-between;margin-bottom:14px}
.cal-nav-btn{width:32px;height:32px;border:1.5px solid #e0ddd8;border-radius:7px;background:#faf9f7;cursor:pointer;font-size:16px;color:#7a6e62;display:flex;align-items:center;justify-content:center;transition:all .2s}
.cal-nav-btn:hover{border-color:#c07850;color:#c07850}
.cal-month-lbl{font-family:'DM Serif Display',serif;font-size:1.05rem;color:#1a1510}
.cal-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:4px}
.cal-day-label{font-family:'DM Mono',monospace;font-size:10px;color:#a89880;text-align:center;padding:4px 0;letter-spacing:.5px}
.cal-day{padding:8px 4px;text-align:center;font-family:'DM Mono',monospace;font-size:12px;color:#3a3028;border-radius:7px;cursor:pointer;transition:all .2s;border:1.5px solid transparent}
.cal-day:hover:not(.past):not(.empty){border-color:#c07850;background:#fdf8f4}
.cal-day.sel{background:#c07850;color:#faf9f7;border-color:#c07850;font-weight:500}
.cal-day.today{border-color:#e0ddd8;color:#c07850}
.cal-day.past{color:#d0cdc8;cursor:default}
.cal-day.empty{cursor:default}
.cal-sel-display{margin-top:12px;font-family:'DM Mono',monospace;font-size:11px;color:#c07850;text-align:center;min-height:16px;font-style:italic}
.submit-btn{width:100%;padding:13px;border:none;border-radius:9px;background:#1a1510;color:#faf9f7;font-family:'DM Mono',monospace;font-size:13px;cursor:pointer;transition:all .2s;margin-top:8px;letter-spacing:1px}
.submit-btn:hover{background:#c07850}
.submit-btn:disabled{background:#d0cdc8;cursor:not-allowed}
.err-msg{font-family:'DM Mono',monospace;font-size:12px;color:#c04040;margin-top:10px;text-align:center;display:none}
.std{background:#1a1510;border-radius:18px;padding:44px 36px;text-align:center}
.std-eye{font-family:'DM Mono',monospace;font-size:9px;letter-spacing:4px;text-transform:uppercase;color:#7a6a58;margin-bottom:16px}
.std-title{font-family:'DM Serif Display',serif;font-size:clamp(1.8rem,5vw,2.8rem);color:#faf9f7;line-height:1.15;margin-bottom:4px}
.std-title em{color:#f0a870;font-style:italic}
.std-name{font-family:'DM Serif Display',serif;font-size:1.5rem;color:#f0a870;font-style:italic;margin:14px 0}
.std-div{width:36px;height:0.5px;background:#3a3028;margin:20px auto}
.std-dr{display:flex;justify-content:center;gap:36px;flex-wrap:wrap;margin-bottom:8px}
.std-dl{font-family:'DM Mono',monospace;font-size:9px;letter-spacing:2px;text-transform:uppercase;color:#5a4a38;margin-bottom:4px}
.std-dv{font-size:13px;color:#d4c8b8;font-weight:500}
.std-prefs{display:flex;flex-wrap:wrap;gap:7px;justify-content:center;margin-top:18px}
.std-pref{background:#2a2018;border-radius:20px;padding:5px 13px;font-family:'DM Mono',monospace;font-size:11px;color:#c4b8a8}
.std-note{font-size:13px;color:#9a8a78;margin-top:22px;line-height:1.8;font-style:italic;font-family:'DM Serif Display',serif}
.std-thanks{margin-top:28px;padding-top:22px;border-top:0.5px solid #3a3028}
.std-thanks-label{font-family:'DM Mono',monospace;font-size:9px;letter-spacing:3px;text-transform:uppercase;color:#5a4a38;margin-bottom:12px}
.std-thanks-msg{font-family:'DM Serif Display',serif;font-size:1.05rem;color:#c4b8a8;line-height:1.7;font-style:italic}
.std-thanks-sig{font-family:'DM Mono',monospace;font-size:11px;color:#5a4a38;margin-top:12px;letter-spacing:.5px}
.no-card{background:#fdf8f4;border:0.5px solid #e0ddd8;border-radius:18px;padding:44px 36px;text-align:center}
.confetti-container{position:fixed;top:0;left:0;width:100%;pointer-events:none;overflow:hidden;height:100vh;z-index:999}
.cf{position:absolute;width:8px;height:8px;border-radius:2px;animation:fall linear forwards}
@keyframes fall{0%{transform:translateY(-20px) rotate(0deg);opacity:1}100%{transform:translateY(100vh) rotate(360deg);opacity:0}}
.hidden{display:none}
.fade-in{animation:fadeUp .5s ease forwards}
@keyframes fadeUp{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}
</style>
</head>
<body>
<div id="fw">
<div class="shell">

<div class="cover" id="cover">
  <div class="cover-grid"></div>
  <div class="cover-stamp"><div class="cover-stamp-inner">IGTKYO<br>OFFICIAL<br>RESEARCH</div></div>
  <p class="cover-eyebrow">Institute for Getting to Know You &mdash; Official Document</p>
  <h1 class="cover-title">Participant<br>Research <em>Questionnaire</em></h1>
  <p class="cover-subtitle">Form IGT-002 &mdash; Qualitative Preference Study<br>Administered by: S. Muntasir &mdash; Principal Investigator<br>Submitted to: A. Masood &mdash; Research Participant</p>
  <div class="cover-meta-row">
    <div class="cover-meta-item"><div class="cover-meta-label">Document ref.</div><div class="cover-meta-val">IGT-2025-002</div></div>
    <div class="cover-meta-item"><div class="cover-meta-label">Classification</div><div class="cover-meta-val">Strictly Confidential</div></div>
    <div class="cover-meta-item"><div class="cover-meta-label">Questions</div><div class="cover-meta-val">9 items</div></div>
    <div class="cover-meta-item"><div class="cover-meta-label">Est. completion</div><div class="cover-meta-val">~4 minutes</div></div>
  </div>
  <div class="cover-footer">
    <div class="cover-footer-txt">By proceeding, participant acknowledges<br>this is completely not suspicious.</div>
    <button class="begin-btn" onclick="beginForm()">begin &rarr;</button>
  </div>
</div>

<div class="form-body hidden" id="form-body">
  <div class="progress-wrap">
    <div class="prog-header">
      <span class="prog-status" id="prog-status">Item 1 of 9</span>
      <span class="prog-pct" id="prog-pct">0%</span>
    </div>
    <div class="progress-track"><div class="progress-fill" id="prog-fill" style="width:0%"></div></div>
    <div class="prog-message" id="prog-msg">Awaiting participant response...</div>
  </div>

  <div id="survey-section">
    <div class="qblock active" id="q1">
      <p class="q-num">Item 01 / 09</p>
      <p class="q-text">If the participant were to select a permanent atmospheric condition, which would be submitted as their preference?</p>
      <p class="q-hint">meteorological data will be noted.</p>
      <div class="opts">
        <div class="opt" data-q="1" data-val="golden hour always" onclick="pick(this)"><div class="opt-ico">🌅</div><div><div class="opt-lbl">Golden hour, always</div><div class="opt-sub">warm, soft, cinematic</div></div></div>
        <div class="opt" data-q="1" data-val="overcast & cosy" onclick="pick(this)"><div class="opt-ico">🌁</div><div><div class="opt-lbl">Overcast & cosy</div><div class="opt-sub">grey skies, blankets</div></div></div>
        <div class="opt" data-q="1" data-val="bright sunny blue" onclick="pick(this)"><div class="opt-ico">☀</div><div><div class="opt-lbl">Bright sunny blue</div><div class="opt-sub">crisp, energetic, clear</div></div></div>
        <div class="opt" data-q="1" data-val="rainy evenings" onclick="pick(this)"><div class="opt-ico">🌧</div><div><div class="opt-lbl">Rainy evenings</div><div class="opt-sub">petrichor, window light</div></div></div>
        <div class="opt" data-q="1" data-val="starry nights" onclick="pick(this)"><div class="opt-ico">✦</div><div><div class="opt-lbl">Starry nights</div><div class="opt-sub">quiet, infinite, still</div></div></div>
        <div class="opt" data-q="1" data-val="other" onclick="pick(this)"><div class="opt-ico">📄</div><div><div class="opt-lbl">Other — specify</div><div class="opt-sub">unlisted condition</div></div></div>
      </div>
      <div class="other-box" id="other1"><input class="other-inp" id="oi1" type="text" placeholder="describe the sky..."><button class="other-confirm" onclick="confirmOther(1)">confirm &rarr;</button></div>
    </div>
    <div class="qblock locked" id="q2">
      <p class="q-num">Item 02 / 09</p>
      <p class="q-text">Preferred escape destination for field research purposes.</p>
      <p class="q-hint">location data assists in study planning.</p>
      <div class="opts">
        <div class="opt" data-q="2" data-val="mountains" onclick="pick(this)"><div class="opt-ico">⛰</div><div><div class="opt-lbl">Mountains</div><div class="opt-sub">crisp air, long views</div></div></div>
        <div class="opt" data-q="2" data-val="beach" onclick="pick(this)"><div class="opt-ico">🌊</div><div><div class="opt-lbl">Beach</div><div class="opt-sub">waves, golden hour</div></div></div>
        <div class="opt" data-q="2" data-val="city streets" onclick="pick(this)"><div class="opt-ico">🏘</div><div><div class="opt-lbl">City streets</div><div class="opt-sub">lights, energy, life</div></div></div>
        <div class="opt" data-q="2" data-val="countryside" onclick="pick(this)"><div class="opt-ico">🌿</div><div><div class="opt-lbl">Countryside</div><div class="opt-sub">quiet, slow, green</div></div></div>
        <div class="opt" data-q="2" data-val="other" onclick="pick(this)"><div class="opt-ico">📄</div><div><div class="opt-lbl">Other — specify</div><div class="opt-sub">unlisted location</div></div></div>
      </div>
      <div class="other-box" id="other2"><input class="other-inp" id="oi2" type="text" placeholder="coordinates, please..."><button class="other-confirm" onclick="confirmOther(2)">confirm &rarr;</button></div>
    </div>
    <div class="qblock locked" id="q3">
      <p class="q-num">Item 03 / 09</p>
      <p class="q-text">Optimal afternoon field activity. Select the scenario most aligned with participant's ideal conditions.</p>
      <div class="opts">
        <div class="opt" data-q="3" data-val="cafe conversations" onclick="pick(this)"><div class="opt-ico">☕</div><div><div class="opt-lbl">Cafe conversations</div><div class="opt-sub">coffee, no agenda</div></div></div>
        <div class="opt" data-q="3" data-val="observing places" onclick="pick(this)"><div class="opt-ico">👀</div><div><div class="opt-lbl">Observing places</div><div class="opt-sub">people, art, the world</div></div></div>
        <div class="opt" data-q="3" data-val="exploring somewhere new" onclick="pick(this)"><div class="opt-ico">📍</div><div><div class="opt-lbl">Exploring new places</div><div class="opt-sub">wander, discover</div></div></div>
        <div class="opt" data-q="3" data-val="street market" onclick="pick(this)"><div class="opt-ico">🏪</div><div><div class="opt-lbl">Busy street market</div><div class="opt-sub">noise, food, chaos</div></div></div>
        <div class="opt" data-q="3" data-val="other" onclick="pick(this)"><div class="opt-ico">📄</div><div><div class="opt-lbl">Other — specify</div><div class="opt-sub">unlisted activity</div></div></div>
      </div>
      <div class="other-box" id="other3"><input class="other-inp" id="oi3" type="text" placeholder="describe the ideal scenario..."><button class="other-confirm" onclick="confirmOther(3)">confirm &rarr;</button></div>
    </div>
    <div class="qblock locked" id="q4">
      <p class="q-num">Item 04 / 09</p>
      <p class="q-text">Dietary preference profile. For logistical planning — strictly.</p>
      <p class="q-hint">the researcher takes food very seriously.</p>
      <div class="opts">
        <div class="opt" data-q="4" data-val="casual dining" onclick="pick(this)"><div class="opt-ico">🍕</div><div><div class="opt-lbl">Casual & relaxed</div><div class="opt-sub">pizza, shared plates</div></div></div>
        <div class="opt" data-q="4" data-val="sit-down dinner" onclick="pick(this)"><div class="opt-ico">🍽</div><div><div class="opt-lbl">Sit-down dinner</div><div class="opt-sub">proper menu, ambiance</div></div></div>
        <div class="opt" data-q="4" data-val="street food" onclick="pick(this)"><div class="opt-ico">🌯</div><div><div class="opt-lbl">Street food & walks</div><div class="opt-sub">eat while exploring</div></div></div>
        <div class="opt" data-q="4" data-val="surprise me" onclick="pick(this)"><div class="opt-ico">🎁</div><div><div class="opt-lbl">Surprise me</div><div class="opt-sub">full trust in the PI</div></div></div>
        <div class="opt" data-q="4" data-val="other" onclick="pick(this)"><div class="opt-ico">📄</div><div><div class="opt-lbl">Other — specify</div><div class="opt-sub">specific requirements</div></div></div>
      </div>
      <div class="other-box" id="other4"><input class="other-inp" id="oi4" type="text" placeholder="dietary notes for the record..."><button class="other-confirm" onclick="confirmOther(4)">confirm &rarr;</button></div>
    </div>
    <div class="qblock locked" id="q5">
      <p class="q-num">Item 05 / 09</p>
      <p class="q-text">Peak productivity window. The Institute requires this data for scheduling field sessions.</p>
      <div class="opts">
        <div class="opt" data-q="5" data-val="morning person" onclick="pick(this)"><div class="opt-ico">🌄</div><div><div class="opt-lbl">Morning</div><div class="opt-sub">early starts, fresh mind</div></div></div>
        <div class="opt" data-q="5" data-val="afternoon person" onclick="pick(this)"><div class="opt-ico">🌤</div><div><div class="opt-lbl">Afternoon</div><div class="opt-sub">that golden window</div></div></div>
        <div class="opt" data-q="5" data-val="evening person" onclick="pick(this)"><div class="opt-ico">🌃</div><div><div class="opt-lbl">Evening</div><div class="opt-sub">lights on, world slows</div></div></div>
        <div class="opt" data-q="5" data-val="night owl" onclick="pick(this)"><div class="opt-ico">🌒</div><div><div class="opt-lbl">Night owl</div><div class="opt-sub">comes alive after 10pm</div></div></div>
      </div>
    </div>
    <div class="qblock locked" id="q6">
      <p class="q-num">Item 06 / 09</p>
      <p class="q-text">Botanical preference. Participant is asked to identify their preferred floral specimen.</p>
      <p class="q-hint">purely taxonomic. no further questions.</p>
      <div class="opts">
        <div class="opt" data-q="6" data-val="roses" onclick="pick(this)"><div class="opt-ico">🌹</div><div><div class="opt-lbl">Roses</div></div></div>
        <div class="opt" data-q="6" data-val="sunflowers" onclick="pick(this)"><div class="opt-ico">🌻</div><div><div class="opt-lbl">Sunflowers</div></div></div>
        <div class="opt" data-q="6" data-val="wildflowers" onclick="pick(this)"><div class="opt-ico">🌸</div><div><div class="opt-lbl">Wildflowers</div></div></div>
        <div class="opt" data-q="6" data-val="lavender" onclick="pick(this)"><div class="opt-ico">💐</div><div><div class="opt-lbl">Lavender</div></div></div>
        <div class="opt" data-q="6" data-val="tulips" onclick="pick(this)"><div class="opt-ico">🌷</div><div><div class="opt-lbl">Tulips</div></div></div>
        <div class="opt" data-q="6" data-val="other" onclick="pick(this)"><div class="opt-ico">📄</div><div><div class="opt-lbl">Other — specify</div><div class="opt-sub">rarer specimen</div></div></div>
      </div>
      <div class="other-box" id="other6"><input class="other-inp" id="oi6" type="text" placeholder="botanical name if known..."><button class="other-confirm" onclick="confirmOther(6)">confirm &rarr;</button></div>
    </div>
    <div class="qblock locked" id="q7">
      <p class="q-num">Item 07 / 09</p>
      <p class="q-text">Chromatic identity mapping. Select the colour ramp most representative of the participant's internal frequency.</p>
      <p class="q-hint">the Institute's colour theory department is very invested in this.</p>
      <div class="color-grid">
        <div class="cswatch" style="background:#c07850" data-val="terracotta" onclick="pickColor(this)" title="Terracotta"></div>
        <div class="cswatch" style="background:#5a8a6a" data-val="sage green" onclick="pickColor(this)" title="Sage green"></div>
        <div class="cswatch" style="background:#8a6aaa" data-val="soft purple" onclick="pickColor(this)" title="Soft purple"></div>
        <div class="cswatch" style="background:#d4a040" data-val="golden amber" onclick="pickColor(this)" title="Golden amber"></div>
        <div class="cswatch" style="background:#d46080" data-val="dusty rose" onclick="pickColor(this)" title="Dusty rose"></div>
        <div class="cswatch" style="background:#4a7aaa" data-val="ocean blue" onclick="pickColor(this)" title="Ocean blue"></div>
        <div class="cswatch" style="background:#c0a882" data-val="warm sand" onclick="pickColor(this)" title="Warm sand"></div>
        <div class="cswatch" style="background:#5a5a5a" data-val="charcoal" onclick="pickColor(this)" title="Charcoal"></div>
        <div class="cswatch" style="background:#a84040" data-val="deep crimson" onclick="pickColor(this)" title="Deep crimson"></div>
        <div class="cswatch" style="background:#6ab8a0" data-val="teal" onclick="pickColor(this)" title="Teal"></div>
      </div>
      <div class="opt" data-q="7" data-val="other" onclick="pick(this)" style="margin-top:4px"><div class="opt-ico">📄</div><div><div class="opt-lbl">Other — specify</div><div class="opt-sub">frequency not listed above</div></div></div>
      <div class="other-box" id="other7"><input class="other-inp" id="oi7" type="text" placeholder="describe the hue..."><button class="other-confirm" onclick="confirmOther(7)">confirm &rarr;</button></div>
    </div>
    <div class="qblock locked" id="q8">
      <p class="q-num">Item 08 / 09</p>
      <p class="q-text">Frozen confection preference. The Institute considers this among its most critical data points.</p>
      <p class="q-hint">answer carefully. the PI is very serious about this one.</p>
      <div class="opts">
        <div class="opt" data-q="8" data-val="chocolate" onclick="pick(this)"><div class="opt-ico">🍫</div><div><div class="opt-lbl">Chocolate</div><div class="opt-sub">statistically reliable</div></div></div>
        <div class="opt" data-q="8" data-val="vanilla" onclick="pick(this)"><div class="opt-ico">🍦</div><div><div class="opt-lbl">Vanilla</div><div class="opt-sub">deceptively complex</div></div></div>
        <div class="opt" data-q="8" data-val="strawberry" onclick="pick(this)"><div class="opt-ico">🍓</div><div><div class="opt-lbl">Strawberry</div><div class="opt-sub">optimistic, fruity</div></div></div>
        <div class="opt" data-q="8" data-val="matcha" onclick="pick(this)"><div class="opt-ico">🍵</div><div><div class="opt-lbl">Matcha</div><div class="opt-sub">a person of culture</div></div></div>
        <div class="opt" data-q="8" data-val="butterscotch" onclick="pick(this)"><div class="opt-ico">🍮</div><div><div class="opt-lbl">Butterscotch</div><div class="opt-sub">warm, nostalgic</div></div></div>
        <div class="opt" data-q="8" data-val="other" onclick="pick(this)"><div class="opt-ico">📄</div><div><div class="opt-lbl">Other — specify</div><div class="opt-sub">strong opinions noted</div></div></div>
      </div>
      <div class="other-box" id="other8"><input class="other-inp" id="oi8" type="text" placeholder="the Institute is listening..."><button class="other-confirm" onclick="confirmOther(8)">confirm &rarr;</button></div>
    </div>
    <div class="qblock locked" id="q9">
      <p class="q-num">Item 09 / 09</p>
      <p class="q-text">Final item. Participant's preferred disclosure model for upcoming research sessions.</p>
      <p class="q-hint">i.e. how much do you want to know in advance.</p>
      <div class="opts">
        <div class="opt" data-q="9" data-val="full surprise" onclick="pick(this)"><div class="opt-ico">🎁</div><div><div class="opt-lbl">Full surprise</div><div class="opt-sub">just when & where</div></div></div>
        <div class="opt" data-q="9" data-val="strategic hints" onclick="pick(this)"><div class="opt-ico">🔍</div><div><div class="opt-lbl">Strategic hints only</div><div class="opt-sub">I enjoy deduction</div></div></div>
        <div class="opt" data-q="9" data-val="rough outline" onclick="pick(this)"><div class="opt-ico">📋</div><div><div class="opt-lbl">Rough outline</div><div class="opt-sub">flexible is fine</div></div></div>
        <div class="opt" data-q="9" data-val="full briefing" onclick="pick(this)"><div class="opt-ico">📅</div><div><div class="opt-lbl">Full briefing please</div><div class="opt-sub">I like to be prepared</div></div></div>
      </div>
    </div>
  </div>

  <div id="rsvp-section" class="hidden fade-in">
    <div class="section-div"><span>— participant confirmation —</span></div>
    <div class="rcard">
      <p class="rlabel">Field 01 &mdash; Participant identification</p>
      <p class="rq">Please state your name for the official record.</p>
      <input class="tinput" type="text" id="rsvp-name" placeholder="full name..." oninput="checkRsvp()">
    </div>
    <div class="rcard">
      <p class="rlabel">Field 02 &mdash; Session attendance</p>
      <p class="rq">Will the participant be available for the proposed field session?</p>
      <div class="yn-row">
        <button type="button" class="ynb yes" id="yn-yes" onclick="pickYN('yes')">Confirmed — I'll attend</button>
        <button type="button" class="ynb no" id="yn-no" onclick="pickYN('no')">Unable to attend</button>
      </div>
    </div>
    <div class="rcard hidden" id="date-card">
      <p class="rlabel">Field 03 &mdash; Preferred session date</p>
      <p class="rq">Please select a date that works for you.</p>
      <div class="cal-wrap">
        <div class="cal-nav">
          <button type="button" class="cal-nav-btn" onclick="changeMonth(-1)">&#8592;</button>
          <span class="cal-month-lbl" id="cal-month-label"></span>
          <button type="button" class="cal-nav-btn" onclick="changeMonth(1)">&#8594;</button>
        </div>
        <div class="cal-grid" id="cal-grid"></div>
        <div class="cal-sel-display" id="cal-sel-display">no date selected yet</div>
      </div>
    </div>
    <button type="button" class="submit-btn" id="submit-btn" onclick="submitRsvp()" disabled>submit confirmation &rarr;</button>
    <p class="err-msg" id="err-msg">Something went wrong. Please try again.</p>
  </div>

  <div id="std-section" class="hidden fade-in"></div>
</div>
</div>
</div>

<script>
const ENDPOINT='https://formspree.io/f/mzdwwopl';
const answers={};
let curQ=1;const totalQ=9;
let ynChoice=null,dateChoice=null;
let calYear,calMonth;
const monthNames=['January','February','March','April','May','June','July','August','September','October','November','December'];
const dayLabels=['Mo','Tu','We','Th','Fr','Sa','Su'];
const dnames=['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];
const progMsgs=['Awaiting participant response...','Initial data point recorded. Interesting.','Response logged. The Institute is intrigued.','Noted. Cross-referencing with prior research...','Halfway there. You\'re doing well, participant.','Data quality: exceptional. Proceeding.','The colour theory department says thank you.','Critical confection data acquired.','Final item. The PI is holding their breath.','All responses recorded. Processing...'];

function initCal(){const t=new Date();calYear=t.getFullYear();calMonth=t.getMonth();renderCal();}
function renderCal(){
  document.getElementById('cal-month-label').textContent=monthNames[calMonth]+' '+calYear;
  const grid=document.getElementById('cal-grid');grid.innerHTML='';
  dayLabels.forEach(d=>{const l=document.createElement('div');l.className='cal-day-label';l.textContent=d;grid.appendChild(l);});
  const today=new Date();today.setHours(0,0,0,0);
  const firstDay=new Date(calYear,calMonth,1);
  let startDow=firstDay.getDay();startDow=startDow===0?6:startDow-1;
  const dim=new Date(calYear,calMonth+1,0).getDate();
  for(let i=0;i<startDow;i++){const e=document.createElement('div');e.className='cal-day empty';grid.appendChild(e);}
  for(let d=1;d<=dim;d++){
    const el=document.createElement('div');el.className='cal-day';el.textContent=d;
    const td=new Date(calYear,calMonth,d);td.setHours(0,0,0,0);
    if(td<today){el.classList.add('past');}
    else{
      if(td.getTime()===today.getTime())el.classList.add('today');
      const val=td.toDateString();
      if(dateChoice===val)el.classList.add('sel');
      el.onclick=()=>selectDay(el,val,d);
    }
    grid.appendChild(el);
  }
}
function selectDay(el,val,d){
  dateChoice=val;renderCal();
  const picked=new Date(val);
  document.getElementById('cal-sel-display').textContent=dnames[picked.getDay()]+', '+d+' '+monthNames[calMonth]+' '+calYear+' — confirmed';
  checkRsvp();
}
function changeMonth(dir){
  calMonth+=dir;
  if(calMonth>11){calMonth=0;calYear++;}
  if(calMonth<0){calMonth=11;calYear--;}
  renderCal();
}
function beginForm(){
  document.getElementById('cover').style.display='none';
  const fb=document.getElementById('form-body');fb.classList.remove('hidden');fb.classList.add('fade-in');
  initCal();
}
function advanceToNext(){
  if(curQ<totalQ){
    setTimeout(()=>{
      document.getElementById('q'+curQ).classList.remove('active');
      document.getElementById('q'+curQ).classList.add('locked');
      curQ++;
      const nq=document.getElementById('q'+curQ);
      nq.classList.remove('locked');nq.classList.add('active');
      nq.scrollIntoView({behavior:'smooth',block:'center'});
      updateProgress();
    },320);
  }else{
    setTimeout(()=>{
      document.getElementById('survey-section').classList.add('hidden');
      const rs=document.getElementById('rsvp-section');rs.classList.remove('hidden');
      rs.scrollIntoView({behavior:'smooth',block:'start'});
    },400);
  }
}
function pick(el){
  const q=parseInt(el.dataset.q);if(q!==curQ)return;
  document.querySelectorAll('[data-q="'+q+'"]').forEach(e=>e.classList.remove('sel'));
  el.classList.add('sel');
  const val=el.dataset.val;
  const rev=document.getElementById('other'+q);
  if(val==='other'){
    if(rev)rev.classList.add('show');
    setTimeout(()=>{const inp=document.getElementById('oi'+q);if(inp)inp.focus();},100);
  }else{
    answers['q'+q]=val;if(rev)rev.classList.remove('show');
    updateProgress();advanceToNext();
  }
}
function pickColor(el){
  if(7!==curQ)return;
  document.querySelectorAll('.cswatch').forEach(e=>e.classList.remove('sel'));
  document.querySelectorAll('[data-q="7"]').forEach(e=>e.classList.remove('sel'));
  el.classList.add('sel');answers['q7']=el.dataset.val;
  const rev=document.getElementById('other7');if(rev)rev.classList.remove('show');
  updateProgress();advanceToNext();
}
function confirmOther(q){
  const inp=document.getElementById('oi'+q);if(!inp||!inp.value.trim())return;
  answers['q'+q]='other: '+inp.value.trim();updateProgress();advanceToNext();
}
function updateProgress(){
  const done=Object.keys(answers).filter(k=>k.startsWith('q')&&answers[k]).length;
  const pct=Math.round((Math.min(done,totalQ)/totalQ)*100);
  document.getElementById('prog-fill').style.width=pct+'%';
  document.getElementById('prog-pct').textContent=pct+'%';
  document.getElementById('prog-status').textContent='Item '+curQ+' of '+totalQ;
  const msgEl=document.getElementById('prog-msg');msgEl.style.opacity='0';
  setTimeout(()=>{msgEl.textContent=progMsgs[Math.min(done,progMsgs.length-1)];msgEl.style.opacity='1';},200);
}
function pickYN(v){
  ynChoice=v;
  document.getElementById('yn-yes').classList.toggle('sel',v==='yes');
  document.getElementById('yn-no').classList.toggle('sel',v==='no');
  const dc=document.getElementById('date-card');
  if(v==='yes')dc.classList.remove('hidden');else{dc.classList.add('hidden');dateChoice=null;}
  checkRsvp();
}
function checkRsvp(){
  const name=document.getElementById('rsvp-name').value.trim();
  document.getElementById('submit-btn').disabled=!(name&&ynChoice&&(ynChoice==='no'||dateChoice));
}
function getLabel(q){const v=answers['q'+q];if(!v)return null;return v.startsWith('other: ')?v.replace('other: ',''):v;}
function generateNote(name){
  const weather=getLabel(1);const flower=getLabel(6);const ice=getLabel(8);const food=getLabel(4);const time=getLabel(5);
  const parts=[];
  if(weather)parts.push('an evening under '+weather);
  if(flower)parts.push(flower+' have been noted for the record');
  if(ice)parts.push(ice+' ice cream is already on the list');
  if(food&&food!=='surprise me')parts.push(food+' is the preferred setting');
  if(time)parts.push('best scheduled during the '+time+' hours');
  if(parts.length===0)return 'Something is being carefully planned for you, '+name+'. The PI has been paying attention.';
  return 'For '+name+' — '+parts.slice(0,3).join(', ')+'. The PI has been taking very thorough notes.';
}
function launchConfetti(){
  const container=document.createElement('div');container.className='confetti-container';document.body.appendChild(container);
  const colors=['#c07850','#f0a870','#fdf0e8','#d4c8b8','#8a6a50'];
  for(let i=0;i<60;i++){
    const el=document.createElement('div');el.className='cf';
    el.style.cssText='left:'+Math.random()*100+'%;background:'+colors[Math.floor(Math.random()*colors.length)]+';animation-duration:'+(1.5+Math.random()*2)+'s;animation-delay:'+Math.random()*1+'s;border-radius:'+(Math.random()>.5?'50%':'2px');
    container.appendChild(el);
  }
  setTimeout(()=>container.remove(),4000);
}
async function submitRsvp(){
  const name=document.getElementById('rsvp-name').value.trim();
  const btn=document.getElementById('submit-btn');
  const errMsg=document.getElementById('err-msg');
  btn.disabled=true;btn.textContent='submitting...';errMsg.style.display='none';
  const d=ynChoice==='yes'&&dateChoice?new Date(dateChoice):null;
  const allAnswers=Array.from({length:9},(_,i)=>'Q'+(i+1)+': '+(getLabel(i+1)||'—')).join('\n');
  const body={
    participant_name:name,
    attendance:ynChoice,
    preferred_date:d?dnames[d.getDay()]+', '+d.getDate()+' '+monthNames[d.getMonth()]+' '+d.getFullYear():'N/A',
    answers:allAnswers,
    personalised_note:generateNote(name)
  };
  try{
    const res=await fetch(ENDPOINT,{
      method:'POST',
      headers:{'Content-Type':'application/json','Accept':'application/json'},
      body:JSON.stringify(body)
    });
    const data=await res.json();
    if(data.ok){
      showResult(name,d);
    }else{
      throw new Error('Formspree error');
    }
  }catch(e){
    btn.disabled=false;btn.textContent='submit confirmation &rarr;';
    errMsg.style.display='block';
  }
}
function showResult(name,d){
  const section=document.getElementById('std-section');
  document.getElementById('rsvp-section').classList.add('hidden');
  section.classList.remove('hidden');
  if(ynChoice==='yes'&&d){
    const prefs=Array.from({length:9},(_,i)=>getLabel(i+1)).filter(Boolean);
    const note=generateNote(name);
    section.innerHTML=`<div class="std fade-in">
      <p class="std-eye">Institute for Getting to Know You &mdash; Official Confirmation &mdash; IGT-2025-002</p>
      <p class="std-title">Save<br><em>the Date</em></p>
      <p class="std-name">${name}</p>
      <div class="std-div"></div>
      <div class="std-dr">
        <div><div class="std-dl">Confirmed date</div><div class="std-dv">${dnames[d.getDay()]}, ${d.getDate()} ${monthNames[d.getMonth()]} ${d.getFullYear()}</div></div>
        <div><div class="std-dl">Location</div><div class="std-dv">TBA &mdash; details to follow</div></div>
      </div>
      <div class="std-prefs">${prefs.map(p=>'<span class="std-pref">'+p+'</span>').join('')}</div>
      <p class="std-note">${note}</p>
      <div class="std-thanks">
        <p class="std-thanks-label">A note from the Principal Investigator</p>
        <p class="std-thanks-msg">"Thank you for your time, your honesty, and your patience with this entirely normal research process. Your responses have been logged, studied, and appreciated more than the Institute's official guidelines allow us to formally express. Something is being planned. Watch this space."</p>
        <p class="std-thanks-sig">&mdash; S. Muntasir, Principal Investigator<br>Institute for Getting to Know You</p>
      </div>
    </div>`;
    launchConfetti();
  }else{
    section.innerHTML=`<div class="no-card fade-in">
      <p style="font-family:'DM Mono',monospace;font-size:10px;letter-spacing:3px;text-transform:uppercase;color:#a89880;margin-bottom:16px">Response recorded &mdash; IGT-2025-002</p>
      <p style="font-family:'DM Serif Display',serif;font-size:1.8rem;color:#1a1510;margin-bottom:12px">Noted. With understanding.</p>
      <p style="font-family:'DM Mono',monospace;font-size:12px;color:#7a6e62;line-height:1.8;margin-bottom:20px">The Institute will keep the file open.<br>The PI will keep the offer open.<br>No further action required at this time.</p>
      <p style="font-family:'DM Serif Display',serif;font-size:13px;color:#a89880;font-style:italic;line-height:1.7">"Thank you for your time regardless. Your participation in this study — however brief — has been noted and genuinely appreciated."<br><span style="font-family:'DM Mono',monospace;font-size:11px;color:#c0b8b0">&mdash; S. Muntasir, Principal Investigator</span></p>
    </div>`;
  }
  section.scrollIntoView({behavior:'smooth',block:'start'});
}
</script>
</body>
</html>
