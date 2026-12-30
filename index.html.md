# سعراتي  
<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>سعراتي</title>  
  <style>  
    :root {  
      --bg: #0b1110;  
      --card: #131d1b;  
      --accent: #10b981;  
      --accent-soft: rgba(16, 185, 129, 0.15);  
      --text: #f3f6f5;  
      --muted: #9fb0aa;  
      --border: rgba(255,255,255,0.08);  
    }  
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }  
    body { margin: 0; background: var(--bg); color: var(--text); padding: 20px; }  
    .app { max-width: 520px; margin: auto; display: grid; gap: 14px; }  
    .card { background: var(--card); border: 1px solid var(--border); border-radius: 18px; padding: 16px; }  
    h1 { margin: 0 0 4px; font-size: 24px; color: #34d399; }  
    .muted { color: var(--muted); font-size: 13px; }  
    .row { display: flex; gap: 8px; flex-wrap: wrap; align-items: center; }  
    input, select, button {  
      border-radius: 12px; border: 1px solid var(--border);  
      padding: 10px 12px; font-size: 14px; background: #0c1412; color: var(--text);  
    }  
    button { background: var(--accent); color: #052e16; font-weight: 700; border: none; cursor: pointer; }  
    button.ghost { background: var(--accent-soft); color: #6ee7b7; border: 1px solid rgba(16,185,129,0.3); }  
    .bar { height: 10px; background: rgba(255,255,255,0.08); border-radius: 999px; overflow: hidden; margin-top: 10px; }  
    .bar > div { height: 100%; background: linear-gradient(90deg, #10b981, #d4af37); width: 0%; transition: 0.3s; }  
    .meal-item { display: flex; justify-content: space-between; padding: 8px 0; border-bottom: 1px solid var(--border); font-size: 14px; }  
    .cups { display: grid; grid-template-columns: repeat(8, 1fr); gap: 6px; margin-top: 10px; }  
    .cup { padding: 10px 0; text-align: center; border-radius: 10px; background: rgba(255,255,255,0.05); cursor: pointer; }  
    .cup.done { background: rgba(56, 189, 248, 0.25); border: 1px solid #38bdf8; }  
  </style>  
</head>  
<body>  
  <div class="app">  
    <div class="card">  
      <h1>سعراتي</h1>  
      <div class="muted">الهدف اليومي: <span id="goalText">2200</span> سعرة | المتبقي: <span id="remText">2200</span></div>  
      <div class="bar"><div id="prog"></div></div>  
      <div class="row  
