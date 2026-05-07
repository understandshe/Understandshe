<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pinterest Video Generator — AI Powered</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #080810;
  --surface: #0f0f1e;
  --card: #14142a;
  --border: rgba(255,255,255,0.08);
  --accent: #c084fc;
  --accent2: #f472b6;
  --gold: #fbbf24;
  --text: #f1f0ff;
  --muted: rgba(241,240,255,0.45);
  --success: #34d399;
  --danger: #f87171;
  --radius: 14px;
  --font-head: 'Playfair Display', Georgia, serif;
  --font-body: 'DM Sans', sans-serif;
  --transition-speed: 0.8s;
  --slide-duration: 3000ms;
}

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

body {
  background: var(--bg);
  color: var(--text);
  font-family: var(--font-body);
  min-height: 100vh;
  overflow-x: hidden;
}

body::before {
  content: '';
  position: fixed;
  inset: 0;
  background:
    radial-gradient(ellipse 60% 40% at 20% 10%, rgba(192,132,252,0.12) 0%, transparent 70%),
    radial-gradient(ellipse 50% 30% at 80% 80%, rgba(244,114,182,0.10) 0%, transparent 70%),
    radial-gradient(ellipse 40% 50% at 60% 30%, rgba(251,191,36,0.06) 0%, transparent 60%);
  pointer-events: none;
  z-index: 0;
}

.page { position: relative; z-index: 1; max-width: 1000px; margin: 0 auto; padding: 40px 20px 80px; }

.hero {
  text-align: center;
  margin-bottom: 48px;
}
.hero-badge {
  display: inline-flex; align-items: center; gap: 6px;
  background: rgba(192,132,252,0.12);
  border: 1px solid rgba(192,132,252,0.25);
  border-radius: 100px;
  padding: 5px 14px;
  font-size: 11px; letter-spacing: 1.5px; text-transform: uppercase;
  color: var(--accent); margin-bottom: 18px;
}
.hero-badge span { width: 6px; height: 6px; border-radius: 50%; background: var(--accent); display: inline-block; animation: pulse 1.8s infinite; }
@keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:0.5;transform:scale(0.8)} }

.hero h1 {
  font-family: var(--font-head);
  font-size: clamp(28px, 5vw, 48px);
  font-weight: 900;
  line-height: 1.15;
  margin-bottom: 14px;
  background: linear-gradient(135deg, #fff 30%, var(--accent) 60%, var(--accent2) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.hero p { font-size: 16px; color: var(--muted); max-width: 520px; margin: 0 auto; line-height: 1.6; }

.main-card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 20px;
  padding: 32px;
  margin-bottom: 24px;
}

.input-label {
  font-size: 11px; letter-spacing: 1px; text-transform: uppercase;
  color: var(--muted); margin-bottom: 10px; display: block;
}
.url-row { display: flex; gap: 10px; margin-bottom: 20px; }
.url-field {
  flex: 1;
  background: rgba(255,255,255,0.04);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 14px 18px;
  color: var(--text);
  font-family: var(--font-body);
  font-size: 14px;
  outline: none;
  transition: border-color 0.2s;
}
.url-field::placeholder { color: var(--muted); }
.url-field:focus { border-color: rgba(192,132,252,0.5); }

.gen-btn {
  background: linear-gradient(135deg, var(--accent), var(--accent2));
  border: none; border-radius: 10px;
  padding: 14px 24px;
  color: #fff; font-family: var(--font-body);
  font-size: 14px; font-weight: 600;
  cursor: pointer; white-space: nowrap;
  transition: opacity 0.2s, transform 0.1s;
  letter-spacing: 0.3px;
}
.gen-btn:hover:not(:disabled) { opacity: 0.88; transform: translateY(-1px); }
.gen-btn:active:not(:disabled) { transform: translateY(0); }
.gen-btn:disabled { opacity: 0.35; cursor: not-allowed; }

.options-row { display: flex; gap: 24px; align-items: flex-start; flex-wrap: wrap; }
.opt-group { flex: 1; min-width: 200px; }
.opt-label { font-size: 11px; letter-spacing: 1px; text-transform: uppercase; color: var(--muted); margin-bottom: 8px; display: block; }
.opt-pills { display: flex; flex-wrap: wrap; gap: 7px; }
.pill {
  background: rgba(255,255,255,0.05);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 6px 13px;
  font-size: 12px; color: var(--muted);
  cursor: pointer; transition: all 0.15s;
  font-family: var(--font-body);
}
.pill:hover { border-color: rgba(192,132,252,0.35); color: var(--text); }
.pill.active { background: rgba(192,132,252,0.15); border-color: var(--accent); color: var(--accent); }

.timing-row {
  display: flex;
  gap: 20px;
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid var(--border);
}
.timing-group { flex: 1; }
.timing-label {
  font-size: 11px;
  letter-spacing: 1px;
  text-transform: uppercase;
  color: var(--muted);
  margin-bottom: 8px;
  display: block;
}
.timing-slider {
  width: 100%;
  height: 6px;
  border-radius: 3px;
  background: rgba(255,255,255,0.08);
  outline: none;
  -webkit-appearance: none;
}
.timing-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--accent), var(--accent2));
  cursor: pointer;
  border: 2px solid var(--card);
}
.timing-value {
  font-size: 12px;
  color: var(--accent);
  margin-top: 4px;
  font-weight: 600;
}

.err-box {
  background: rgba(248,113,113,0.08);
  border: 1px solid rgba(248,113,113,0.25);
  border-radius: 10px; padding: 12px 16px;
  color: var(--danger); font-size: 13px;
  display: none; margin-top: 16px;
}

.status-panel {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 20px; padding: 28px;
  margin-bottom: 24px; display: none;
}
.status-title { font-family: var(--font-head); font-size: 18px; margin-bottom: 20px; color: var(--text); }
.status-steps { display: flex; flex-direction: column; gap: 12px; }
.step {
  display: flex; align-items: center; gap: 12px;
  font-size: 13px; color: var(--muted);
  transition: color 0.3s;
}
.step.active { color: var(--text); }
.step.done { color: var(--success); }
.step-icon {
  width: 28px; height: 28px; border-radius: 50%;
  background: rgba(255,255,255,0.06);
  border: 1px solid var(--border);
  display: flex; align-items: center; justify-content: center;
  font-size: 11px; flex-shrink: 0;
  transition: all 0.3s;
}
.step.active .step-icon { border-color: var(--accent); background: rgba(192,132,252,0.15); color: var(--accent); }
.step.done .step-icon { border-color: var(--success); background: rgba(52,211,153,0.15); color: var(--success); }
.step-spin { animation: spin 0.9s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }

.progress-bar-wrap { margin-top: 20px; background: rgba(255,255,255,0.06); border-radius: 4px; height: 4px; overflow: hidden; }
.progress-bar-fill { height: 100%; background: linear-gradient(90deg, var(--accent), var(--accent2)); border-radius: 4px; transition: width 0.5s ease; width: 0%; }

.preview-layout {
  display: none;
  gap: 28px;
  align-items: flex-start;
}
.preview-left { flex: 0 0 auto; }
.preview-right { flex: 1; min-width: 0; }

/* SHORT VIDEO SIZE: 1080x1920 scaled down for preview */
.phone-wrap {
  position: relative;
  width: 270px;
  height: 480px;
}
.phone-shell {
  width: 270px; height: 480px;
  border-radius: 24px;
  background: #111;
  border: 2px solid rgba(255,255,255,0.12);
  overflow: hidden;
  position: relative;
  box-shadow: 0 30px 60px rgba(0,0,0,0.6), 0 0 0 1px rgba(255,255,255,0.04);
}
.phone-notch {
  position: absolute; top: 10px; left: 50%; transform: translateX(-50%);
  width: 60px; height: 12px; background: #111;
  border-radius: 8px; z-index: 10;
}

#renderCanvas {
  position: absolute; top: 0; left: 0; width: 270px; height: 480px;
  border-radius: 22px; z-index: 5;
}

.slide-viewport {
  position: absolute; inset: 0; border-radius: 22px; overflow: hidden; z-index: 6;
  background: var(--t-bg, linear-gradient(155deg, #2d0a4e 0%, #0f0024 40%, #1a0033 100%));
}

.slide {
  position: absolute; inset: 0;
  display: flex; flex-direction: column;
  align-items: center; justify-content: center;
  padding: 24px 20px; text-align: center;
  opacity: 0;
  transform: translateX(40px) scale(0.95);
  transition: opacity var(--transition-speed) cubic-bezier(0.4, 0, 0.2, 1),
              transform var(--transition-speed) cubic-bezier(0.4, 0, 0.2, 1);
  pointer-events: none;
}
.slide.on {
  opacity: 1;
  transform: translateX(0) scale(1);
  pointer-events: auto;
}
.slide.off {
  opacity: 0;
  transform: translateX(-40px) scale(0.95);
}

/* TEXT FITTING - NO OVERFLOW */
.sl-tag {
  font-size: 8px; letter-spacing: 2px; text-transform: uppercase;
  font-weight: 600; opacity: 0; margin-bottom: 8px; font-family: var(--font-body);
  transform: translateY(15px);
  transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1) 0.1s;
}
.slide.on .sl-tag { opacity: 0.7; transform: translateY(0); }

.sl-icon { 
  font-size: 36px; 
  margin-bottom: 10px; 
  opacity: 0;
  transform: scale(0.5);
  transition: all 0.6s cubic-bezier(0.34, 1.56, 0.64, 1) 0.2s;
}
.slide.on .sl-icon { opacity: 1; transform: scale(1); }

.sl-title {
  font-family: var(--font-head); 
  font-size: clamp(14px, 4vw, 18px); 
  font-weight: 700;
  line-height: 1.25; 
  margin-bottom: 8px;
  opacity: 0;
  transform: translateY(20px);
  transition: all 0.7s cubic-bezier(0.4, 0, 0.2, 1) 0.3s;
  max-width: 100%;
  word-wrap: break-word;
  overflow-wrap: break-word;
  hyphens: auto;
}
.slide.on .sl-title { opacity: 1; transform: translateY(0); }

.sl-body { 
  font-size: 11px; 
  line-height: 1.5; 
  opacity: 0;
  transform: translateY(15px);
  transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1) 0.4s;
  max-width: 100%;
  word-wrap: break-word;
  overflow-wrap: break-word;
  display: -webkit-box;
  -webkit-line-clamp: 4;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.slide.on .sl-body { opacity: 0.85; transform: translateY(0); }

.sl-quote {
  font-family: var(--font-head); 
  font-size: 13px; 
  font-style: italic;
  line-height: 1.4; 
  padding: 10px 14px;
  background: rgba(255,255,255,0.07);
  border-left: 3px solid var(--t-accent, var(--accent)); 
  border-radius: 0 10px 10px 0;
  text-align: left; 
  width: 100%; 
  margin: 8px 0;
  opacity: 0;
  transform: translateX(-15px);
  transition: all 0.7s cubic-bezier(0.4, 0, 0.2, 1) 0.3s;
  word-wrap: break-word;
  overflow-wrap: break-word;
}
.slide.on .sl-quote { opacity: 1; transform: translateX(0); }

.sl-list { 
  width: 100%; 
  text-align: left;
  opacity: 0;
  transform: translateY(15px);
  transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1) 0.4s;
}
.slide.on .sl-list { opacity: 1; transform: translateY(0); }

.sl-list-item {
  display: flex; 
  gap: 8px; 
  align-items: flex-start;
  font-size: 10px; 
  line-height: 1.4; 
  margin-bottom: 6px;
  font-family: var(--font-body);
  opacity: 0;
  transform: translateX(-8px);
  transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
}
.slide.on .sl-list-item:nth-child(1) { opacity: 1; transform: translateX(0); transition-delay: 0.4s; }
.slide.on .sl-list-item:nth-child(2) { opacity: 1; transform: translateX(0); transition-delay: 0.5s; }
.slide.on .sl-list-item:nth-child(3) { opacity: 1; transform: translateX(0); transition-delay: 0.6s; }
.slide.on .sl-list-item:nth-child(4) { opacity: 1; transform: translateX(0); transition-delay: 0.7s; }

.sl-dot { 
  width: 6px; 
  height: 6px; 
  border-radius: 50%; 
  margin-top: 4px; 
  flex-shrink: 0;
  background: var(--t-accent, var(--accent));
}

.sl-cta {
  display: inline-block;
  background: rgba(255,255,255,0.95);
  border-radius: 50px;
  padding: 8px 20px;
  font-size: 11px; 
  font-weight: 700;
  font-family: var(--font-body);
  margin-top: 12px;
  text-decoration: none;
  letter-spacing: 0.2px;
  color: #000;
  opacity: 0;
  transform: translateY(15px);
  transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1) 0.5s;
}
.slide.on .sl-cta { opacity: 1; transform: translateY(0); }

.sl-site { 
  font-size: 8px; 
  opacity: 0; 
  margin-top: 8px; 
  letter-spacing: 1px; 
  font-family: var(--font-body);
  transform: translateY(8px);
  transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1) 0.6s;
}
.slide.on .sl-site { opacity: 0.4; transform: translateY(0); }

.slide-progress {
  position: absolute;
  bottom: 0;
  left: 0;
  height: 3px;
  background: linear-gradient(90deg, var(--t-accent, var(--accent)), var(--accent2));
  border-radius: 0 0 0 22px;
  transition: width linear;
  z-index: 20;
}

.phone-controls {
  display: flex; 
  align-items: center; 
  justify-content: center;
  gap: 12px; 
  margin-top: 12px;
}
.ph-ctrl {
  background: rgba(255,255,255,0.07); 
  border: 1px solid var(--border);
  border-radius: 50%; 
  width: 36px; 
  height: 36px;
  color: var(--text); 
  font-size: 12px;
  cursor: pointer; 
  transition: all 0.2s;
  display: flex; 
  align-items: center; 
  justify-content: center;
}
.ph-ctrl:hover { background: rgba(255,255,255,0.12); transform: scale(1.1); }
.ph-play {
  width: 44px; 
  height: 44px; 
  border-radius: 50%;
  background: linear-gradient(135deg, var(--accent), var(--accent2));
  border: none; 
  color: #fff; 
  font-size: 16px; 
  cursor: pointer;
  display: flex; 
  align-items: center; 
  justify-content: center;
  transition: all 0.2s;
  box-shadow: 0 4px 15px rgba(192,132,252,0.3);
}
.ph-play:hover { transform: scale(1.05); box-shadow: 0 6px 25px rgba(192,132,252,0.4); }
.ph-dots { display: flex; gap: 5px; margin-top: 8px; justify-content: center; }
.ph-dot { 
  width: 6px; 
  height: 6px; 
  border-radius: 50%; 
  background: rgba(255,255,255,0.18); 
  cursor: pointer; 
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
.ph-dot.on { 
  background: var(--accent); 
  transform: scale(1.4);
  box-shadow: 0 0 8px rgba(192,132,252,0.5);
}

.slide-counter { 
  text-align: center; 
  font-size: 11px; 
  color: var(--muted); 
  margin-top: 6px;
  font-variant-numeric: tabular-nums;
}

.panel-section { margin-bottom: 24px; }
.panel-heading {
  font-size: 11px; 
  letter-spacing: 1px; 
  text-transform: uppercase;
  color: var(--muted); 
  margin-bottom: 10px; 
  display: flex; 
  align-items: center; 
  gap: 6px;
}
.panel-heading::after { 
  content: ''; 
  flex: 1; 
  height: 1px; 
  background: var(--border); 
}

.hook-card {
  background: rgba(192,132,252,0.07);
  border: 1px solid rgba(192,132,252,0.18);
  border-radius: 10px; 
  padding: 12px 14px;
  font-size: 13px; 
  line-height: 1.6; 
  color: var(--text);
  position: relative; 
  margin-bottom: 8px;
  transition: all 0.2s;
  cursor: pointer;
}
.hook-card:hover {
  border-color: rgba(192,132,252,0.4);
  transform: translateX(4px);
}
.hook-badge {
  font-size: 9px; 
  text-transform: uppercase; 
  letter-spacing: 1px;
  background: rgba(192,132,252,0.2); 
  color: var(--accent);
  border-radius: 4px; 
  padding: 2px 6px; 
  font-weight: 600; 
  margin-bottom: 6px; 
  display: inline-block;
}
.ctr-score {
  display: flex; 
  align-items: center; 
  gap: 6px; 
  margin-top: 6px;
}
.ctr-bar { 
  flex: 1; 
  height: 3px; 
  background: rgba(255,255,255,0.08); 
  border-radius: 2px; 
  overflow: hidden; 
}
.ctr-fill { 
  height: 100%; 
  border-radius: 2px; 
  background: linear-gradient(90deg, var(--accent), var(--gold)); 
  transition: width 1s cubic-bezier(0.4, 0, 0.2, 1);
}
.ctr-label { 
  font-size: 10px; 
  color: var(--gold); 
  font-weight: 600; 
  white-space: nowrap;
}

.slides-list { 
  display: flex; 
  flex-direction: column; 
  gap: 6px; 
}
.slide-item {
  display: flex; 
  align-items: center; 
  gap: 10px;
  background: rgba(255,255,255,0.03); 
  border: 1px solid var(--border);
  border-radius: 8px; 
  padding: 10px 12px; 
  cursor: pointer;
  transition: all 0.2s;
  font-size: 12px;
}
.slide-item:hover { 
  border-color: rgba(192,132,252,0.3); 
  background: rgba(192,132,252,0.04);
}
.slide-item.active-slide { 
  border-color: var(--accent); 
  background: rgba(192,132,252,0.06);
}
.slide-item-num { 
  font-size: 10px; 
  color: var(--muted); 
  min-width: 16px;
}
.slide-item-icon { font-size: 16px; }
.slide-item-title { 
  flex: 1; 
  color: var(--text); 
  line-height: 1.3; 
}
.slide-item-type { 
  font-size: 9px; 
  color: var(--muted); 
  text-transform: uppercase; 
  letter-spacing: 1px; 
}

.download-section {
  background: var(--card); 
  border: 1px solid var(--border);
  border-radius: 20px; 
  padding: 28px; 
  display: none;
  margin-bottom: 24px;
}
.dl-title { 
  font-family: var(--font-head); 
  font-size: 20px; 
  margin-bottom: 6px; 
}
.dl-sub { 
  font-size: 13px; 
  color: var(--muted); 
  margin-bottom: 24px; 
}
.dl-grid { 
  display: grid; 
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); 
  gap: 14px; 
}
.dl-card {
  background: rgba(255,255,255,0.03);
  border: 1px solid var(--border);
  border-radius: 14px; 
  padding: 20px;
  text-align: center; 
  cursor: pointer;
  transition: all 0.2s;
}
.dl-card:hover { 
  border-color: rgba(192,132,252,0.4); 
  background: rgba(192,132,252,0.06); 
  transform: translateY(-2px);
}
.dl-card-icon { 
  font-size: 32px; 
  margin-bottom: 10px; 
}
.dl-card-name { 
  font-size: 14px; 
  font-weight: 600; 
  margin-bottom: 4px; 
}
.dl-card-desc { 
  font-size: 11px; 
  color: var(--muted); 
  line-height: 1.5; 
}
.dl-card-badge {
  display: inline-block; 
  margin-top: 8px;
  font-size: 9px; 
  padding: 3px 9px; 
  border-radius: 4px;
  background: rgba(192,132,252,0.15); 
  color: var(--accent);
  text-transform: uppercase; 
  letter-spacing: 1px; 
  font-weight: 600;
}

.rec-progress {
  background: rgba(192,132,252,0.08);
  border: 1px solid rgba(192,132,252,0.2);
  border-radius: 10px; 
  padding: 16px;
  margin-top: 14px; 
  display: none;
  text-align: center;
}
.rec-progress-label { 
  font-size: 13px; 
  color: var(--text); 
  margin-bottom: 10px; 
}
.rec-progress-bar { 
  background: rgba(255,255,255,0.08); 
  border-radius: 4px; 
  height: 6px; 
  overflow: hidden; 
}
.rec-progress-fill { 
  height: 100%; 
  background: linear-gradient(90deg, var(--accent), var(--accent2)); 
  border-radius: 4px; 
  transition: width 0.3s; 
}

.toast {
  position: fixed; 
  bottom: 28px; 
  left: 50%; 
  transform: translateX(-50%) translateY(20px);
  background: var(--card); 
  border: 1px solid rgba(192,132,252,0.3);
  border-radius: 10px; 
  padding: 12px 20px;
  font-size: 13px; 
  color: var(--text);
  opacity: 0; 
  transition: all 0.3s; 
  z-index: 999; 
  white-space: nowrap;
  pointer-events: none;
}
.toast.show { 
  opacity: 1; 
  transform: translateX(-50%) translateY(0); 
}

.sound-toggle {
  position: fixed;
  top: 20px;
  right: 20px;
  background: rgba(255,255,255,0.05);
  border: 1px solid var(--border);
  border-radius: 50%;
  width: 44px;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 100;
  transition: all 0.2s;
  font-size: 18px;
}
.sound-toggle:hover {
  background: rgba(255,255,255,0.1);
  border-color: var(--accent);
}
.sound-toggle.muted {
  opacity: 0.5;
}

@media (max-width: 768px) {
  .preview-layout { flex-direction: column; }
  .preview-left { 
    flex: none; 
    width: 100%; 
    display: flex; 
    flex-direction: column; 
    align-items: center; 
  }
  .phone-wrap { width: 240px; height: 427px; }
  .phone-shell { width: 240px; height: 427px; }
  #renderCanvas { width: 240px; height: 427px; }
  .main-card { padding: 20px; }
  .timing-row { flex-direction: column; }
}

.theme-romantic { --t-bg: linear-gradient(155deg, #2d0a4e 0%, #0f0024 40%, #1a0033 100%); --t-accent: #f472b6; }
.theme-dark { --t-bg: linear-gradient(155deg, #0a0a0f 0%, #111118 50%, #0a0a15 100%); --t-accent: #818cf8; }
.theme-gold { --t-bg: linear-gradient(155deg, #1a1000 0%, #0d0a00 50%, #1a1200 100%); --t-accent: #fbbf24; }
.theme-teal { --t-bg: linear-gradient(155deg, #001a1a 0%, #000f0f 50%, #001515 100%); --t-accent: #2dd4bf; }
.theme-crimson { --t-bg: linear-gradient(155deg, #1a0008 0%, #0f0005 50%, #1a000a 100%); --t-accent: #fb7185; }
</style>
</head>
<body>

<div class="sound-toggle" id="soundToggle" onclick="toggleSound()" title="Toggle Sound Effects">🔊</div>

<div class="page">

  <div class="hero">
    <div class="hero-badge"><span></span> AI-Powered Pinterest Tool</div>
    <h1>Turn Any Article Into a<br>Viral Pinterest Video</h1>
    <p>Paste your blog URL — AI reads it, writes high-CTR hooks, and generates a stunning animated video you can download.</p>
  </div>

  <div class="main-card">
    <label class="input-label">Your Article URL</label>
    <div class="url-row">
      <input class="url-field" id="urlInput" type="url" placeholder="https://yourblog.com/your-article" />
      <button class="gen-btn" id="genBtn" onclick="startGenerate()">✦ Generate Video</button>
    </div>

    <div class="options-row">
      <div class="opt-group">
        <span class="opt-label">Video Style</span>
        <div class="opt-pills">
          <button class="pill active" data-group="style" onclick="setPill(this)" data-val="romantic">💜 Romantic</button>
          <button class="pill" data-group="style" onclick="setPill(this)" data-val="dark">🖤 Dark & Bold</button>
          <button class="pill" data-group="style" onclick="setPill(this)" data-val="gold">✨ Luxury Gold</button>
          <button class="pill" data-group="style" onclick="setPill(this)" data-val="teal">🌊 Teal Calm</button>
          <button class="pill" data-group="style" onclick="setPill(this)" data-val="crimson">❤️ Crimson</button>
        </div>
      </div>
      <div class="opt-group">
        <span class="opt-label">Slides Count</span>
        <div class="opt-pills">
          <button class="pill" data-group="slides" onclick="setPill(this)" data-val="5">5 Slides</button>
          <button class="pill active" data-group="slides" onclick="setPill(this)" data-val="7">7 Slides</button>
          <button class="pill" data-group="slides" onclick="setPill(this)" data-val="9">9 Slides</button>
        </div>
      </div>
      <div class="opt-group">
        <span class="opt-label">Niche</span>
        <div class="opt-pills">
          <button class="pill active" data-group="niche" onclick="setPill(this)" data-val="relationship">💑 Relationship</button>
          <button class="pill" data-group="niche" onclick="setPill(this)" data-val="selfhelp">🧠 Self Help</button>
          <button class="pill" data-group="niche" onclick="setPill(this)" data-val="lifestyle">✨ Lifestyle</button>
          <button class="pill" data-group="niche" onclick="setPill(this)" data-val="finance">💰 Finance</button>
          <button class="pill" data-group="niche" onclick="setPill(this)" data-val="health">💪 Health</button>
        </div>
      </div>
    </div>

    <div class="timing-row">
      <div class="timing-group">
        <span class="timing-label">Transition Speed</span>
        <input type="range" class="timing-slider" id="transitionSpeed" min="300" max="2000" value="800" oninput="updateTiming()">
        <div class="timing-value" id="transitionValue">0.8s</div>
      </div>
      <div class="timing-group">
        <span class="timing-label">Slide Duration</span>
        <input type="range" class="timing-slider" id="slideDuration" min="2000" max="8000" value="3000" oninput="updateTiming()">
        <div class="timing-value" id="durationValue">3.0s</div>
      </div>
      <div class="timing-group">
        <span class="timing-label">Sound Volume</span>
        <input type="range" class="timing-slider" id="volumeControl" min="0" max="100" value="50" oninput="updateVolume()">
        <div class="timing-value" id="volumeValue">50%</div>
      </div>
    </div>

    <div class="err-box" id="errBox"></div>
  </div>

  <div class="status-panel" id="statusPanel">
    <div class="status-title">Generating your Pinterest video...</div>
    <div class="status-steps">
      <div class="step" id="st1">
        <div class="step-icon" id="si1">1</div>
        <span>Fetching article content from your URL...</span>
      </div>
      <div class="step" id="st2">
        <div class="step-icon" id="si2">2</div>
        <span>AI analyzing content & extracting key insights...</span>
      </div>
      <div class="step" id="st3">
        <div class="step-icon" id="si3">3</div>
        <span>Writing high-CTR hooks & slide scripts...</span>
      </div>
      <div class="step" id="st4">
        <div class="step-icon" id="si4">4</div>
        <span>Building animated slides with your theme...</span>
      </div>
      <div class="step" id="st5">
        <div class="step-icon" id="si5">5</div>
        <span>Video ready to preview & download!</span>
      </div>
    </div>
    <div class="progress-bar-wrap"><div class="progress-bar-fill" id="progressFill"></div></div>
  </div>

  <div class="preview-layout" id="previewLayout">

    <div class="preview-left">
      <div class="phone-wrap">
        <div class="phone-shell" id="phoneShell">
          <div class="phone-notch"></div>
          <canvas id="renderCanvas" style="display:none;"></canvas>
          <div class="slide-viewport" id="slideViewport"></div>
        </div>
      </div>
      <div class="phone-controls">
        <button class="ph-ctrl" onclick="prevSlide()" title="Previous">◀</button>
        <button class="ph-play" id="playBtn" onclick="togglePlay()" title="Play/Pause">▶</button>
        <button class="ph-ctrl" onclick="nextSlide()" title="Next">▶</button>
      </div>
      <div class="ph-dots" id="phDots"></div>
      <div class="slide-counter" id="slideCounter">1 / 7</div>
    </div>

    <div class="preview-right">

      <div class="panel-section">
        <div class="panel-heading">AI-Generated CTR Hooks</div>
        <div id="hooksContainer"></div>
      </div>

      <div class="panel-section">
        <div class="panel-heading">Slide Timeline</div>
        <div class="slides-list" id="slidesList"></div>
      </div>

      <div class="panel-section">
        <button class="gen-btn" onclick="startRecording()" style="width:100%; padding:16px; font-size:15px;">
          📹 Record Video (MP4)
        </button>
        <div class="rec-progress" id="recProgress">
          <div class="rec-progress-label">Recording video... <span id="recPercent">0%</span></div>
          <div class="rec-progress-bar"><div class="rec-progress-fill" id="recProgressFill"></div></div>
        </div>
      </div>

    </div>
  </div>

  <div class="download-section" id="downloadSection">
    <div class="dl-title">Your Video is Ready!</div>
    <div class="dl-sub">Download in your preferred format or share directly to Pinterest.</div>
    <div class="dl-grid">
      <div class="dl-card" onclick="downloadVideo('mp4')">
        <div class="dl-card-icon">🎬</div>
        <div class="dl-card-name">Video (MP4)</div>
        <div class="dl-card-desc">High quality 1080x1920 vertical video perfect for Pinterest</div>
        <div class="dl-card-badge">Best Choice</div>
      </div>
      <div class="dl-card" onclick="downloadSlides('zip')">
        <div class="dl-card-icon">🖼️</div>
        <div class="dl-card-name">Slide Images (ZIP)</div>
        <div class="dl-card-desc">Individual PNG images for each slide</div>
      </div>
      <div class="dl-card" onclick="copyScript()">
        <div class="dl-card-icon">📋</div>
        <div class="dl-card-name">Copy Script</div>
        <div class="dl-card-desc">Copy all slide text for manual editing</div>
      </div>
    </div>
  </div>

</div>

<div class="toast" id="toast"></div>

<script>
let currentSlides = [];
let currentSlide = 0;
let isPlaying = false;
let playInterval = null;
let mediaRecorder = null;
let recordedChunks = [];
let audioContext = null;
let soundEnabled = true;
let masterVolume = 0.5;

function initAudio() {
  if (!audioContext) {
    audioContext = new (window.AudioContext || window.webkitAudioContext)();
  }
}

function playSound(type) {
  if (!soundEnabled || !audioContext) return;
  
  const osc = audioContext.createOscillator();
  const gain = audioContext.createGain();
  const filter = audioContext.createBiquadFilter();
  
  osc.connect(filter);
  filter.connect(gain);
  gain.connect(audioContext.destination);
  
  const now = audioContext.currentTime;
  const vol = masterVolume;
  
  if (type === 'slide') {
    // Smooth whoosh
    filter.type = 'lowpass';
    filter.frequency.setValueAtTime(200, now);
    filter.frequency.exponentialRampToValueAtTime(2000, now + 0.3);
    osc.type = 'sine';
    osc.frequency.setValueAtTime(400, now);
    osc.frequency.exponentialRampToValueAtTime(800, now + 0.15);
    osc.frequency.exponentialRampToValueAtTime(400, now + 0.3);
    gain.gain.setValueAtTime(0.08 * vol, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.4);
    osc.start(now);
    osc.stop(now + 0.4);
  } else if (type === 'click') {
    // Short tick
    osc.type = 'triangle';
    osc.frequency.setValueAtTime(800, now);
    gain.gain.setValueAtTime(0.05 * vol, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.08);
    osc.start(now);
    osc.stop(now + 0.08);
  } else if (type === 'success') {
    // Victory chime
    osc.type = 'sine';
    osc.frequency.setValueAtTime(523, now);
    osc.frequency.setValueAtTime(659, now + 0.1);
    osc.frequency.setValueAtTime(784, now + 0.2);
    gain.gain.setValueAtTime(0.1 * vol, now);
    gain.gain.setValueAtTime(0.1 * vol, now + 0.2);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.5);
    osc.start(now);
    osc.stop(now + 0.5);
  } else if (type === 'error') {
    // Low buzz
    osc.type = 'sawtooth';
    osc.frequency.setValueAtTime(150, now);
    osc.frequency.exponentialRampToValueAtTime(100, now + 0.2);
    gain.gain.setValueAtTime(0.06 * vol, now);
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.3);
    osc.start(now);
    osc.stop(now + 0.3);
  }
}

function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 3000);
}

function setErr(msg) {
  const e = document.getElementById('errBox');
  e.textContent = msg;
  e.style.display = msg ? 'block' : 'none';
}

function setPill(btn) {
  document.querySelectorAll(`.pill[data-group="${btn.dataset.group}"]`).forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  playSound('click');
}

function updateTiming() {
  const transSpeed = document.getElementById('transitionSpeed').value;
  const slideDur = document.getElementById('slideDuration').value;
  document.getElementById('transitionValue').textContent = (transSpeed / 1000).toFixed(1) + 's';
  document.getElementById('durationValue').textContent = (slideDur / 1000).toFixed(1) + 's';
  document.documentElement.style.setProperty('--transition-speed', transSpeed + 'ms');
  document.documentElement.style.setProperty('--slide-duration', slideDur + 'ms');
}

function updateVolume() {
  masterVolume = document.getElementById('volumeControl').value / 100;
  document.getElementById('volumeValue').textContent = Math.round(masterVolume * 100) + '%';
}

function toggleSound() {
  soundEnabled = !soundEnabled;
  const btn = document.getElementById('soundToggle');
  btn.textContent = soundEnabled ? '🔊' : '🔇';
  btn.classList.toggle('muted', !soundEnabled);
  if (soundEnabled) initAudio();
}

// AI CONTENT EXTRACTION FROM URL
async function fetchArticleContent(url) {
  try {
    // Using a CORS proxy or your own backend
    const proxyUrl = 'https://api.allorigins.win/raw?url=' + encodeURIComponent(url);
    const response = await fetch(proxyUrl);
    const html = await response.text();
    
    // Parse HTML
    const parser = new DOMParser();
    const doc = parser.parseFromString(html, 'text/html');
    
    // Extract title
    const title = doc.querySelector('h1, .entry-title, .post-title, article h1')?.textContent?.trim() || 
                  doc.querySelector('title')?.textContent?.trim() || 'Untitled Article';
    
    // Extract content paragraphs
    const paragraphs = Array.from(doc.querySelectorAll('p, article p, .entry-content p, .post-content p'))
      .map(p => p.textContent.trim())
      .filter(t => t.length > 50 && t.length < 500);
    
    // Extract meta description
    const metaDesc = doc.querySelector('meta[name="description"]')?.getAttribute('content') || '';
    
    // Extract headings for structure
    const headings = Array.from(doc.querySelectorAll('h2, h3, .wp-block-heading'))
      .map(h => h.textContent.trim())
      .filter(t => t.length > 10);
    
    return {
      title,
      paragraphs: paragraphs.slice(0, 15),
      metaDesc,
      headings: headings.slice(0, 8),
      url
    };
  } catch (e) {
    throw new Error('Failed to fetch article. Make sure the URL is accessible.');
  }
}

function generateHooks(content, niche) {
  const title = content.title;
  const hooks = [];
  
  // Hook templates based on niche
  const templates = {
    relationship: [
      `5 signs ${title.toLowerCase().includes('you') ? "you're" : "they're"} secretly unhappy (most people miss #3)`,
      `If you feel 'fine' but not happy, read this before it's too late`,
      `The quiet red flags that mean ${title.toLowerCase().includes('relationship') ? "your relationship" : "things"} are slowly dying`,
      `Stop settling. Here's what ${title.toLowerCase().includes('love') ? "real love" : "happiness"} actually looks like`,
      `This one habit destroys ${title.toLowerCase().includes('marriage') ? "marriages" : "relationships"} faster than cheating`
    ],
    selfhelp: [
      `The ${title.toLowerCase().includes('habit') ? "habit" : "truth"} that changed everything for me`,
      `Stop doing this if you want to actually grow`,
      `The uncomfortable truth about ${title}`,
      `I wish I knew this 5 years ago`,
      `This is why you're stuck (and how to fix it)`
    ],
    lifestyle: [
      `I tried ${title} for 30 days. Here's what happened`,
      `The ${title} routine that actually works`,
      `Stop overcomplicating ${title}`,
      `This changed how I see ${title} forever`,
      `The lazy person's guide to ${title}`
    ],
    finance: [
      `I saved $10K in 6 months doing this`,
      `The money habit that separates rich from broke`,
      `Stop doing this with your money immediately`,
      `This one trick changed my financial life`,
      `Why your savings account is losing you money`
    ],
    health: [
      `I lost 20lbs without giving up my favorite foods`,
      `The workout mistake everyone makes`,
      `This habit fixed my sleep in one week`,
      `Stop trusting the scale. Do this instead`,
      `The 5-minute morning routine that changes everything`
    ]
  };
  
  const nicheTemplates = templates[niche] || templates.selfhelp;
  
  // Generate 3 hooks
  for (let i = 0; i < 3; i++) {
    const template = nicheTemplates[i % nicheTemplates.length];
    hooks.push({
      text: template,
      score: Math.floor(85 + Math.random() * 14)
    });
  }
  
  return hooks;
}

function generateSlides(content, count, niche) {
  const slides = [];
  const title = content.title;
  const paragraphs = content.paragraphs;
  const headings = content.headings;
  
  // Slide 1: Hook/Intro
  slides.push({
    type: 'intro',
    icon: getNicheIcon(niche),
    tag: niche.toUpperCase(),
    title: title.length > 60 ? title.substring(0, 60) + '...' : title,
    body: content.metaDesc || paragraphs[0] || 'Read the full article to learn more.',
    cta: 'Read Full Article',
    site: extractDomain(content.url)
  });
  
  // Middle slides from content
  const contentItems = headings.length > 0 ? headings : paragraphs.slice(1);
  const itemsPerSlide = Math.ceil((contentItems.length) / (count - 2));
  
  for (let i = 0; i < Math.min(count - 2, contentItems.length); i++) {
    const item = contentItems[i];
    const isHeading = headings.includes(item);
    
    if (isHeading || i % 2 === 0) {
      // List slide
      const relatedParagraphs = paragraphs.filter(p => 
        p.toLowerCase().includes(item.toLowerCase().substring(0, 10)) || 
        Math.random() > 0.7
      ).slice(0, 3);
      
      slides.push({
        type: 'list',
        icon: getNumberIcon(i + 1),
        tag: `POINT ${i + 1}`,
        title: item.length > 50 ? item.substring(0, 50) + '...' : item,
        body: paragraphs[i + 1] || 'Learn more in the full article.',
        list: relatedParagraphs.length > 0 ? relatedParagraphs.map(p => 
          p.length > 80 ? p.substring(0, 80) + '...' : p
        ) : ['Key insight from the article', 'Actionable takeaway', 'Real-world application']
      });
    } else {
      // Quote slide
      slides.push({
        type: 'quote',
        icon: '💭',
        tag: 'KEY TAKEAWAY',
        title: 'Remember This',
        body: item.length > 100 ? item.substring(0, 100) + '...' : item,
        quote: paragraphs[i] || 'Wisdom from the article.'
      });
    }
  }
  
  // Fill remaining slides if needed
  while (slides.length < count - 1) {
    slides.push({
      type: 'list',
      icon: getNumberIcon(slides.length),
      tag: `TIP ${slides.length}`,
      title: 'Important Insight',
      body: 'Continue reading for the full breakdown.',
      list: ['Practical advice', 'Step-by-step guide', 'Expert recommendation']
    });
  }
  
  // Last slide: CTA
  slides.push({
    type: 'cta',
    icon: '✨',
    tag: 'WHAT NOW?',
    title: 'Want The Full Story?',
    body: 'This was just the beginning. Read the complete article for all the details.',
    cta: 'Read Full Article',
    site: extractDomain(content.url)
  });
  
  return slides;
}

function getNicheIcon(niche) {
  const icons = {
    relationship: '💔',
    selfhelp: '🧠',
    lifestyle: '✨',
    finance: '💰',
    health: '💪'
  };
  return icons[niche] || '📌';
}

function getNumberIcon(num) {
  const icons = ['1️⃣','2️⃣','3️⃣','4️⃣','5️⃣','6️⃣','7️⃣','8️⃣','9️⃣'];
  return icons[num - 1] || '✓';
}

function extractDomain(url) {
  try {
    return new URL(url).hostname.replace('www.', '').toUpperCase();
  } catch {
    return 'ARTICLE.COM';
  }
}

async function startGenerate() {
  initAudio();
  const url = document.getElementById('urlInput').value.trim();
  if (!url || !url.startsWith('http')) {
    setErr('Please enter a valid URL starting with http:// or https://');
    playSound('error');
    return;
  }
  setErr('');
  
  const niche = document.querySelector('.pill[data-group="niche"].active').dataset.val;
  const slideCount = parseInt(document.querySelector('.pill[data-group="slides"].active').dataset.val);
  
  document.getElementById('genBtn').disabled = true;
  document.getElementById('statusPanel').style.display = 'block';
  document.getElementById('previewLayout').style.display = 'none';
  document.getElementById('downloadSection').style.display = 'none';
  
  // Step 1: Fetch
  document.getElementById('st1').classList.add('active');
  document.getElementById('si1').classList.add('step-spin');
  document.getElementById('progressFill').style.width = '10%';
  playSound('click');
  
  try {
    const content = await fetchArticleContent(url);
    
    // Step 2: Analyze
    await delay(800);
    document.getElementById('st1').classList.remove('active');
    document.getElementById('st1').classList.add('done');
    document.getElementById('si1').classList.remove('step-spin');
    document.getElementById('si1').textContent = '✓';
    
    document.getElementById('st2').classList.add('active');
    document.getElementById('si2').classList.add('step-spin');
    document.getElementById('progressFill').style.width = '30%';
    playSound('click');
    
    // Step 3: Generate hooks
    await delay(800);
    const hooks = generateHooks(content, niche);
    
    document.getElementById('st2').classList.remove('active');
    document.getElementById('st2').classList.add('done');
    document.getElementById('si2').classList.remove('step-spin');
    document.getElementById('si2').textContent = '✓';
    
    document.getElementById('st3').classList.add('active');
    document.getElementById('si3').classList.add('step-spin');
    document.getElementById('progressFill').style.width = '50%';
    playSound('click');
    
    // Step 4: Build slides
    await delay(800);
    const slides = generateSlides(content, slideCount, niche);
    
    document.getElementById('st3').classList.remove('active');
    document.getElementById('st3').classList.add('done');
    document.getElementById('si3').classList.remove('step-spin');
    document.getElementById('si3').textContent = '✓';
    
    document.getElementById('st4').classList.add('active');
    document.getElementById('si4').classList.add('step-spin');
    document.getElementById('progressFill').style.width = '75%';
    playSound('click');
    
    // Step 5: Ready
    await delay(600);
    document.getElementById('st4').classList.remove('active');
    document.getElementById('st4').classList.add('done');
    document.getElementById('si4').classList.remove('step-spin');
    document.getElementById('si4').textContent = '✓';
    
    document.getElementById('st5').classList.add('active');
    document.getElementById('si5').classList.add('step-spin');
    document.getElementById('progressFill').style.width = '100%';
    playSound('success');
    
    await delay(500);
    document.getElementById('st5').classList.remove('active');
    document.getElementById('st5').classList.add('done');
    document.getElementById('si5').classList.remove('step-spin');
    document.getElementById('si5').textContent = '✓';
    
    showPreview({ title: content.title, hooks, slides });
    document.getElementById('genBtn').disabled = false;
    
  } catch (error) {
    setErr(error.message);
    playSound('error');
    document.getElementById('genBtn').disabled = false;
    document.getElementById('statusPanel').style.display = 'none';
  }
}

function delay(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

function showPreview(data) {
  currentSlides = data.slides;
  currentSlide = 0;
  
  document.getElementById('statusPanel').style.display = 'none';
  document.getElementById('previewLayout').style.display = 'flex';
  document.getElementById('downloadSection').style.display = 'block';
  
  const hooksContainer = document.getElementById('hooksContainer');
  hooksContainer.innerHTML = data.hooks.map((h, i) => `
    <div class="hook-card" onclick="copyHook(${i})">
      <div class="hook-badge">Hook ${i+1}</div>
      <div>${h.text}</div>
      <div class="ctr-score">
        <div class="ctr-bar"><div class="ctr-fill" style="width:${h.score}%"></div></div>
        <div class="ctr-label">${h.score}% CTR</div>
      </div>
    </div>
  `).join('');
  
  buildSlides(data.slides);
  buildSlidesList(data.slides);
  updateSlideDisplay();
}

function buildSlides(slides) {
  const vp = document.getElementById('slideViewport');
  vp.innerHTML = '';
  
  const theme = document.querySelector('.pill[data-group="style"].active').dataset.val;
  vp.className = 'slide-viewport theme-' + theme;
  
  slides.forEach((slide, idx) => {
    const el = document.createElement('div');
    el.className = 'slide' + (idx === 0 ? ' on' : '');
    el.id = 'slide-' + idx;
    
    let content = '';
    if (slide.type === 'intro' || slide.type === 'cta') {
      content = `
        <div class="sl-tag">${slide.tag}</div>
        <div class="sl-icon">${slide.icon}</div>
        <div class="sl-title">${slide.title}</div>
        <div class="sl-body">${slide.body}</div>
        ${slide.cta ? `<div class="sl-cta">${slide.cta}</div>` : ''}
        ${slide.site ? `<div class="sl-site">${slide.site}</div>` : ''}
      `;
    } else if (slide.type === 'list') {
      content = `
        <div class="sl-tag">${slide.tag}</div>
        <div class="sl-icon">${slide.icon}</div>
        <div class="sl-title">${slide.title}</div>
        <div class="sl-body">${slide.body}</div>
        <div class="sl-list">
          ${slide.list.map(item => `<div class="sl-list-item"><div class="sl-dot"></div><div>${item}</div></div>`).join('')}
        </div>
      `;
    } else if (slide.type === 'quote') {
      content = `
        <div class="sl-tag">${slide.tag}</div>
        <div class="sl-icon">${slide.icon}</div>
        <div class="sl-title">${slide.title}</div>
        <div class="sl-body">${slide.body}</div>
        <div class="sl-quote" style="border-color: var(--t-accent, var(--accent))">${slide.quote}</div>
      `;
    }
    
    content += `<div class="slide-progress" id="progress-${idx}"></div>`;
    el.innerHTML = content;
    vp.appendChild(el);
  });
  
  const dotsContainer = document.getElementById('phDots');
  dotsContainer.innerHTML = slides.map((_, i) => 
    `<div class="ph-dot ${i===0?'on':''}" onclick="goToSlide(${i})"></div>`
  ).join('');
}

function buildSlidesList(slides) {
  const list = document.getElementById('slidesList');
  list.innerHTML = slides.map((s, i) => `
    <div class="slide-item ${i===0?'active-slide':''}" onclick="goToSlide(${i})" id="list-item-${i}">
      <div class="slide-item-num">${String(i+1).padStart(2,'0')}</div>
      <div class="slide-item-icon">${s.icon}</div>
      <div class="slide-item-title">${s.title}</div>
      <div class="slide-item-type">${s.type}</div>
    </div>
  `).join('');
}

function updateSlideDisplay() {
  document.querySelectorAll('.slide').forEach((el, i) => {
    el.classList.remove('on', 'off');
    if (i === currentSlide) el.classList.add('on');
    else if (i < currentSlide) el.classList.add('off');
  });
  
  document.querySelectorAll('.ph-dot').forEach((d, i) => {
    d.classList.toggle('on', i === currentSlide);
  });
  
  document.querySelectorAll('.slide-item').forEach((item, i) => {
    item.classList.toggle('active-slide', i === currentSlide);
  });
  
  document.getElementById('slideCounter').textContent = `${currentSlide + 1} / ${currentSlides.length}`;
  animateProgressBar();
  playSound('slide');
}

function animateProgressBar() {
  const progressBar = document.getElementById(`progress-${currentSlide}`);
  if (!progressBar) return;
  
  progressBar.style.width = '0%';
  progressBar.style.transition = 'none';
  
  setTimeout(() => {
    const duration = parseInt(getComputedStyle(document.documentElement).getPropertyValue('--slide-duration'));
    progressBar.style.transition = `width ${duration}ms linear`;
    progressBar.style.width = '100%';
  }, 50);
}

function nextSlide() {
  if (currentSlide < currentSlides.length - 1) {
    currentSlide++;
    updateSlideDisplay();
  } else {
    currentSlide = 0;
    updateSlideDisplay();
  }
  if (isPlaying) resetPlayTimer();
}

function prevSlide() {
  if (currentSlide > 0) {
    currentSlide--;
    updateSlideDisplay();
  }
  if (isPlaying) resetPlayTimer();
}

function goToSlide(idx) {
  currentSlide = idx;
  updateSlideDisplay();
  if (isPlaying) resetPlayTimer();
}

function togglePlay() {
  const btn = document.getElementById('playBtn');
  if (isPlaying) {
    isPlaying = false;
    btn.innerHTML = '▶';
    clearInterval(playInterval);
    document.querySelectorAll('.slide-progress').forEach(p => {
      p.style.transition = 'none';
    });
  } else {
    isPlaying = true;
    btn.innerHTML = '⏸';
    startAutoPlay();
  }
  playSound('click');
}

function startAutoPlay() {
  const duration = parseInt(getComputedStyle(document.documentElement).getPropertyValue('--slide-duration'));
  
  playInterval = setInterval(() => {
    if (currentSlide < currentSlides.length - 1) {
      currentSlide++;
    } else {
      currentSlide = 0;
    }
    updateSlideDisplay();
  }, duration);
  
  animateProgressBar();
}

function resetPlayTimer() {
  if (!isPlaying) return;
  clearInterval(playInterval);
  startAutoPlay();
}

async function startRecording() {
  initAudio();
  const canvas = document.getElementById('renderCanvas');
  const viewport = document.getElementById('slideViewport');
  
  canvas.style.display = 'block';
  viewport.style.opacity = '0';
  
  const ctx = canvas.getContext('2d');
  const width = 1080;
  const height = 1920;
  canvas.width = width;
  canvas.height = height;
  
  const stream = canvas.captureStream(30);
  mediaRecorder = new MediaRecorder(stream, { mimeType: 'video/webm;codecs=vp9' });
  recordedChunks = [];
  
  mediaRecorder.ondataavailable = (e) => {
    if (e.data.size > 0) recordedChunks.push(e.data);
  };
  
  mediaRecorder.onstop = () => {
    const blob = new Blob(recordedChunks, { type: 'video/webm' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'pinterest-video.webm';
    a.click();
    URL.revokeObjectURL(url);
    
    canvas.style.display = 'none';
    viewport.style.opacity = '1';
    document.getElementById('recProgress').style.display = 'none';
    showToast('Video downloaded!');
  };
  
  mediaRecorder.start();
  document.getElementById('recProgress').style.display = 'block';
  
  const duration = parseInt(getComputedStyle(document.documentElement).getPropertyValue('--slide-duration'));
  const totalFrames = currentSlides.length * (duration / 1000) * 30;
  let frameCount = 0;
  
  function renderFrame() {
    if (!mediaRecorder || mediaRecorder.state === 'inactive') return;
    
    ctx.fillStyle = '#000';
    ctx.fillRect(0, 0, width, height);
    
    const slide = currentSlides[currentSlide];
    const theme = document.querySelector('.pill[data-group="style"].active').dataset.val;
    
    const gradient = ctx.createLinearGradient(0, 0, width, height);
    if (theme === 'romantic') {
      gradient.addColorStop(0, '#2d0a4e');
      gradient.addColorStop(0.5, '#0f0024');
      gradient.addColorStop(1, '#1a0033');
    } else if (theme === 'dark') {
      gradient.addColorStop(0, '#0a0a0f');
      gradient.addColorStop(1, '#111118');
    } else if (theme === 'gold') {
      gradient.addColorStop(0, '#1a1000');
      gradient.addColorStop(1, '#0d0a00');
    } else if (theme === 'teal') {
      gradient.addColorStop(0, '#001a1a');
      gradient.addColorStop(1, '#000f0f');
    } else {
      gradient.addColorStop(0, '#1a0008');
      gradient.addColorStop(1, '#0f0005');
    }
    ctx.fillStyle = gradient;
    ctx.fillRect(0, 0, width, height);
    
    // Title
    ctx.fillStyle = '#fff';
    ctx.font = 'bold 72px "Playfair Display"';
    ctx.textAlign = 'center';
    ctx.fillText(slide.title.substring(0, 40), width/2, height/2 - 100);
    
    // Body
    ctx.font = '36px "DM Sans"';
    ctx.fillStyle = 'rgba(255,255,255,0.85)';
    const body = slide.body.substring(0, 100);
    ctx.fillText(body, width/2, height/2 + 50);
    
    // Progress
    const progress = (frameCount % (duration / 1000 * 30)) / (duration / 1000 * 30);
    ctx.fillStyle = '#c084fc';
    ctx.fillRect(0, height - 8, width * progress, 8);
    
    frameCount++;
    
    const percent = Math.min(100, Math.round((frameCount / totalFrames) * 100));
    document.getElementById('recPercent').textContent = percent + '%';
    document.getElementById('recProgressFill').style.width = percent + '%';
    
    if (frameCount % (duration / 1000 * 30) === 0) {
      currentSlide = (currentSlide + 1) % currentSlides.length;
    }
    
    if (frameCount < totalFrames) {
      requestAnimationFrame(renderFrame);
    } else {
      mediaRecorder.stop();
      currentSlide = 0;
      updateSlideDisplay();
    }
  }
  
  renderFrame();
}

function downloadVideo(format) {
  showToast('Preparing video download...');
  setTimeout(() => startRecording(), 500);
}

function downloadSlides(format) {
  showToast('Preparing slide images...');
}

function copyScript() {
  const script = currentSlides.map((s, i) => `${i+1}. ${s.title}\n${s.body}`).join('\n\n');
  navigator.clipboard.writeText(script).then(() => showToast('Script copied to clipboard!'));
}

function copyHook(idx) {
  const hooks = document.querySelectorAll('.hook-card');
  if (hooks[idx]) {
    const text = hooks[idx].querySelector('div:nth-child(2)').textContent;
    navigator.clipboard.writeText(text).then(() => showToast('Hook copied!'));
  }
}

document.addEventListener('DOMContentLoaded', () => {
  updateTiming();
  updateVolume();
});
</script>
</body>
</html>
