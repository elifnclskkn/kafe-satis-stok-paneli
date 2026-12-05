[index (2).html](https://github.com/user-attachments/files/35924535/index.2.html)

<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Mola Kahve · Satış ve Stok Defteri</title>
<meta name="description" content="Küçük bir kafe için satış, kâr ve stok takip paneli. Tek HTML dosyası, kütüphane yok.">

<!--
  Mola Kahve · Satış ve Stok Defteri
  ----------------------------------
  Küçük bir kafe için yaptığım satış, kâr ve stok takip paneli.
  Tek dosya: HTML + CSS + düz JavaScript. Hiçbir kütüphane kullanmadım,
  dışarıdan sadece fontları (jsDelivr) çekiyorum. İnternet yoksa sistem fontlarıyla da çalışıyor.

  Yazan: [Adın Soyadın] · YBS 1. sınıf · 2026
-->

<link rel="preconnect" href="https://cdn.jsdelivr.net" crossorigin>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource-variable/dm-sans/index.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource-variable/lora/index.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource-variable/caveat/index.css">

<script>
  // Tema, sayfa çizilmeden önce seçilsin diye en başta. Yoksa koyu modda açılışta bir an beyaz ekran görünüyor.
  (function () {
    var theme = null;
    try { theme = localStorage.getItem('mola-tema'); } catch (e) {}
    if (!theme) theme = matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
    document.documentElement.dataset.theme = theme;
  })();
</script>

<style>
  /* Renkler: krem kâğıt, espresso, karamel. Gece modu aynı paletin koyu hali. */
  :root {
    color-scheme: light;
    --page: #f3ebdf;
    --dots: rgba(110, 76, 48, 0.08);
    --surface: #fffbf5;
    --surface-2: #f6eee2;
    --line: #eadfce;
    --grid: #efe4d4;
    --text: #3b2a1e;
    --text-2: #8b7462;
    --espresso: #3b2a1e;
    --on-espresso: #fffbf5;
    --caramel: #b86b35;
    --caramel-soft: #f4e1cd;
    --sticky: #fbe8a6;
    --sticky-text: #4a3a12;
    --good: #2f7a3a;
    --bad: #b23a2e;
    --bad-soft: rgba(178, 58, 46, 0.11);
    --warn: #96650a;
    --shadow: 0 1px 0 rgba(59, 42, 30, 0.04), 0 12px 28px -16px rgba(59, 42, 30, 0.28);

    --font-body: "DM Sans Variable", "DM Sans", system-ui, -apple-system, "Segoe UI", sans-serif;
    --font-head: "Lora Variable", "Lora", Georgia, "Times New Roman", serif;
    --font-hand: "Caveat Variable", "Caveat", "Segoe Print", "Bradley Hand", cursive;
    --font-mono: ui-monospace, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace;
  }

  [data-theme="dark"] {
    color-scheme: dark;
    --page: #16100c;
    --dots: rgba(255, 228, 196, 0.045);
    --surface: #211912;
    --surface-2: #2c2219;
    --line: #3b2e23;
    --grid: #33281e;
    --text: #f3e9dd;
    --text-2: #b39e8a;
    --espresso: #f3e9dd;
    --on-espresso: #211912;
    --caramel: #d08a52;
    --caramel-soft: #4a3220;
    --sticky: #3f3418;
    --sticky-text: #f6e7b5;
    --good: #72d17f;
    --bad: #ff8f80;
    --bad-soft: rgba(255, 120, 100, 0.15);
    --warn: #f0c35a;
    --shadow: none;
  }

  *, *::before, *::after { box-sizing: border-box; }
  [hidden] { display: none !important; }
  h1, h2, h3, p { margin: 0; }
  button, input, select { font: inherit; color: inherit; }
  :focus-visible { outline: 2px solid var(--caramel); outline-offset: 2px; }

  body {
    margin: 0;
    font: 14px/1.5 var(--font-body);
    color: var(--text);
    background-color: var(--page);
    background-image: radial-gradient(var(--dots) 1px, transparent 1.5px);
    background-size: 22px 22px;
    -webkit-font-smoothing: antialiased;
  }

  .page { max-width: 1280px; margin: 0 auto; padding: 26px 24px 48px; }
  .muted { color: var(--text-2); }
  .small { font-size: 12.5px; }
  .sr-only {
    position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px;
    overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; border: 0;
  }

  /* ---------- Başlık ---------- */
  .top { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 16px; margin-bottom: 22px; }
  .brand { display: flex; align-items: center; gap: 14px; }
  .brand-mark {
    flex: none; width: 54px; height: 54px; border-radius: 50%;
    display: grid; place-items: center;
    background: var(--caramel-soft); color: var(--caramel);
  }
  .brand-name { font-family: var(--font-hand); font-size: 42px; font-weight: 700; line-height: 0.9; }
  .squiggle { display: block; color: var(--caramel); margin: 2px 0 4px; }
  .brand-tagline { font-family: var(--font-head); font-style: italic; color: var(--text-2); font-size: 14px; }
  .top-actions { display: flex; flex-wrap: wrap; gap: 8px; }

  /* ---------- Butonlar ---------- */
  .btn {
    display: inline-flex; align-items: center; justify-content: center; gap: 7px;
    height: 38px; padding: 0 16px; border-radius: 999px;
    border: 1px solid var(--line); background: var(--surface);
    font-size: 13.5px; font-weight: 500; white-space: nowrap; cursor: pointer;
    transition: background-color .15s, opacity .15s, transform .08s;
  }
  .btn:hover { background: var(--surface-2); }
  .btn:active { transform: translateY(1px); }
  .btn:disabled { opacity: .4; cursor: not-allowed; transform: none; }
  .btn-dark { background: var(--espresso); color: var(--on-espresso); border-color: transparent; }
  .btn-dark:hover { background: var(--espresso); opacity: .9; }
  .btn-ghost { background: transparent; border-color: transparent; color: var(--text-2); }
  .btn-ghost:hover { background: var(--surface-2); color: var(--text); }
  .btn-full { width: 100%; height: 44px; }
  .btn-small { height: 30px; padding: 0 12px; font-size: 12.5px; }
  .btn.is-confirming { background: var(--bad); border-color: transparent; color: #fff; }
  [data-theme="light"] .icon-sun, [data-theme="dark"] .icon-moon { display: none; }

  .link {
    border: 0; background: none; padding: 0; cursor: pointer;
    font-size: 13px; font-weight: 600; color: var(--caramel);
    text-decoration: underline; text-underline-offset: 3px;
  }

  /* ---------- Filtreler ---------- */
  .toolbar { display: flex; flex-wrap: wrap; align-items: center; gap: 10px 14px; margin-bottom: 18px; }
  .seg { display: inline-flex; padding: 3px; border-radius: 999px; background: var(--surface); border: 1px solid var(--line); }
  .seg button {
    height: 30px; padding: 0 14px; border: 0; border-radius: 999px; background: transparent;
    font-size: 13px; font-weight: 500; color: var(--text-2); cursor: pointer;
  }
  .seg button[aria-pressed="true"] { background: var(--espresso); color: var(--on-espresso); }
  .seg button:disabled { opacity: .35; cursor: not-allowed; }
  .divider { width: 1px; height: 22px; background: var(--line); }
  .chips { display: flex; flex-wrap: wrap; gap: 6px; }
  .chip {
    height: 32px; padding: 0 13px; border-radius: 999px;
    border: 1px solid var(--line); background: var(--surface);
    font-size: 13px; cursor: pointer;
  }
  .chip:hover { background: var(--surface-2); }
  .chip[aria-pressed="true"] { background: var(--caramel-soft); border-color: var(--caramel); font-weight: 600; }
  .chip-count { font-size: 11.5px; color: var(--text-2); margin-left: 3px; }

  /* ---------- Kartlar ---------- */
  .card { background: var(--surface); border: 1px solid var(--line); border-radius: 18px; box-shadow: var(--shadow); padding: 20px 22px; }
  .card-head { display: flex; flex-wrap: wrap; align-items: flex-start; justify-content: space-between; gap: 12px; margin-bottom: 16px; }
  .card-title { font-family: var(--font-head); font-size: 17px; font-weight: 600; }
  .card-sub { margin-top: 2px; font-size: 13px; color: var(--text-2); }
  .controls { display: flex; flex-wrap: wrap; gap: 8px; }

  /* ---------- Özet kartları ---------- */
  .kpis { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 16px; margin-bottom: 16px; }
  .kpi-label { display: flex; align-items: center; gap: 9px; font-size: 13px; font-weight: 500; color: var(--text-2); }
  .kpi-icon {
    width: 30px; height: 30px; border-radius: 9px; display: grid; place-items: center;
    background: var(--surface-2); color: var(--caramel); font-weight: 700;
  }
  .kpi-value { margin-top: 12px; font-family: var(--font-head); font-size: 30px; font-weight: 600; line-height: 1.15; letter-spacing: -0.01em; }
  .kpi-sub { margin-top: 4px; font-size: 13px; color: var(--text-2); }
  .kpi-delta { margin-top: 10px; padding-top: 10px; border-top: 1px dashed var(--line); font-size: 12.5px; color: var(--text-2); }
  .delta { font-weight: 700; }
  .delta.up { color: var(--good); }
  .delta.down { color: var(--bad); }
  .kpi.is-alert .kpi-icon { background: var(--bad-soft); color: var(--bad); }

  /* ---------- Yerleşim ---------- */
  .layout { display: grid; grid-template-columns: minmax(0, 1fr) 350px; gap: 16px; align-items: start; }
  .col { display: grid; grid-template-columns: minmax(0, 1fr); gap: 16px; min-width: 0; }

  /* ---------- Yapışkan not ---------- */
  .note {
    position: relative; margin: 8px 6px 4px;
    padding: 22px 22px 18px; border-radius: 3px 3px 16px 3px;
    background: var(--sticky); color: var(--sticky-text);
    font-family: var(--font-hand); font-size: 21px; line-height: 1.25;
    transform: rotate(-1.3deg);
    box-shadow: 0 14px 20px -16px rgba(59, 42, 30, 0.55);
  }
  .note::before {   /* üstteki bant */
    content: ""; position: absolute; top: -11px; left: 50%;
    width: 88px; height: 24px; transform: translateX(-50%) rotate(2.5deg);
    background: rgba(255, 255, 255, 0.5); border: 1px solid rgba(0, 0, 0, 0.04);
  }
  [data-theme="dark"] .note::before { background: rgba(255, 255, 255, 0.1); }
  .note-title { font-size: 27px; font-weight: 700; }
  .note ul { list-style: none; margin: 4px 0 0; padding: 0; }
  .note li { position: relative; padding-left: 16px; margin-top: 5px; }
  .note li::before { content: "–"; position: absolute; left: 0; }
  .note b { font-weight: 700; }

  /* ---------- Günlük ciro grafiği (SVG'yi JS ile çiziyorum) ---------- */
  .trend { position: relative; min-height: 236px; }
  .trend svg { display: block; overflow: visible; }
  .trend text { font-family: var(--font-body); }
  .trend .grid { stroke: var(--grid); }
  .trend .base { stroke: var(--text-2); stroke-opacity: .45; }
  .trend .tick, .trend .xlabel { fill: var(--text-2); font-size: 11px; }
  .trend .xlabel.is-today { fill: var(--text); font-weight: 700; }
  .trend .peak { fill: var(--text); font-size: 11.5px; font-weight: 600; }
  .trend .column { fill: var(--caramel); transition: opacity .15s; }
  .trend .column.is-partial { opacity: .5; }
  .trend.is-hovering .column { opacity: .35; }
  .trend.is-hovering .column.is-active { opacity: 1; }
  .trend .hit { fill: transparent; outline: none; }
  .trend .hit:focus-visible { fill: var(--surface-2); fill-opacity: .6; }
  .legend { display: flex; align-items: center; gap: 14px; font-size: 12px; color: var(--text-2); }
  .legend span { display: inline-flex; align-items: center; gap: 6px; }
  .swatch { width: 10px; height: 10px; border-radius: 3px; background: var(--caramel); }
  .swatch.is-partial { opacity: .5; }

  /* ---------- Dağılım (yatay çubuklar) ---------- */
  .bars { display: grid; gap: 2px; }
  .bar-row {
    display: grid; grid-template-columns: 180px minmax(0, 1fr); align-items: center; gap: 14px;
    padding: 7px 8px; border-radius: 10px;
  }
  .bar-row:hover, .bar-row:focus-visible { background: var(--surface-2); }
  .bar-label { font-size: 13px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .bar-track { display: flex; align-items: center; gap: 8px; min-width: 0; }
  .bar {
    width: calc((100% - 100px) * var(--ratio)); min-width: 2px; height: 16px;
    border-radius: 0 4px 4px 0; background: var(--caramel);
    transform-origin: left center;
  }
  .bar-value { font-size: 12.5px; font-weight: 600; white-space: nowrap; font-variant-numeric: tabular-nums; }
  .bars.intro .bar { animation: grow .6s cubic-bezier(.2, .7, .2, 1) both; }
  @keyframes grow { from { transform: scaleX(0); } }
  .footnote { margin-top: 12px; font-size: 12.5px; color: var(--text-2); }

  /* ---------- Ürün tablosu ---------- */
  .table-tools { display: flex; flex-wrap: wrap; align-items: center; gap: 12px; }
  .table-tools input[type="search"] { width: 190px; height: 34px; }
  .check { display: inline-flex; align-items: center; gap: 7px; font-size: 13px; color: var(--text-2); cursor: pointer; }
  .check input { width: 16px; height: 16px; margin: 0; accent-color: var(--caramel); }
  .table-wrap { position: relative; overflow-x: auto; margin: 0 -22px; }
  table { width: 100%; border-collapse: collapse; font-size: 13.5px; }
  th, td { padding: 11px 10px; text-align: left; white-space: nowrap; border-bottom: 1px solid var(--grid); }
  th:first-child, td:first-child { padding-left: 22px; }
  th:last-child, td:last-child { padding-right: 22px; }
  th { font-size: 12.5px; font-weight: 500; color: var(--text-2); }
  th button { display: inline-flex; align-items: center; gap: 4px; padding: 0; border: 0; background: none; color: inherit; font: inherit; cursor: pointer; }
  th button:hover, th[aria-sort] button { color: var(--text); }
  th.num button { flex-direction: row-reverse; }
  .arrow { width: 8px; font-size: 9px; }
  .num { text-align: right; font-variant-numeric: tabular-nums; }
  tbody tr:hover { background: var(--surface-2); }
  tbody tr.is-out td:not(.actions) { color: var(--text-2); }
  tfoot td { font-weight: 700; border-bottom: 0; }
  .product-name { font-weight: 600; }
  .product-cat { font-size: 12px; color: var(--text-2); }
  .actions { width: 1%; text-align: right; }
  .actions .btn + .btn { margin-left: 2px; }
  .abc { display: inline-grid; place-items: center; width: 24px; height: 24px; border-radius: 7px; font-size: 12px; font-weight: 700; }
  .abc-A { background: var(--espresso); color: var(--on-espresso); }
  .abc-B { background: var(--caramel-soft); color: var(--text); }
  .abc-C { background: var(--surface-2); color: var(--text-2); }
  .stock-cell { display: inline-flex; align-items: center; gap: 7px; }
  .badge {
    display: inline-flex; align-items: center; gap: 4px; padding: 2px 8px 2px 6px; border-radius: 999px;
    background: var(--bad-soft); color: var(--bad); font-size: 11.5px; font-weight: 700;
  }
  .days { display: inline-flex; align-items: center; gap: 4px; }
  .days.warn { color: var(--warn); font-weight: 700; }
  .table-foot { margin-top: 14px; padding-top: 2px; font-size: 12.5px; color: var(--text-2); }
  .empty { padding: 26px 12px; text-align: center; color: var(--text-2); }

  /* ---------- Kasa (sekmeli formlar) ---------- */
  .tabs { display: flex; gap: 4px; padding: 4px; margin-top: 14px; border-radius: 12px; background: var(--surface-2); }
  .tabs button {
    flex: 1; height: 32px; border: 0; border-radius: 9px; background: transparent;
    font-size: 13px; font-weight: 500; color: var(--text-2); cursor: pointer;
  }
  .tabs button[aria-selected="true"] { background: var(--surface); color: var(--text); box-shadow: 0 1px 2px rgba(59, 42, 30, 0.14); }
  form { display: grid; gap: 13px; margin-top: 16px; }
  .field { display: grid; gap: 6px; }
  .field label { font-size: 12.5px; font-weight: 600; color: var(--text-2); }
  .field-row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  input[type="text"], input[type="number"], input[type="search"], select {
    width: 100%; height: 40px; padding: 0 12px;
    border: 1px solid var(--line); border-radius: 12px; background: var(--surface-2);
    transition: border-color .15s, background-color .15s;
  }
  input:focus, select:focus { outline: none; border-color: var(--caramel); background: var(--surface); }
  [aria-invalid="true"] { border-color: var(--bad) !important; }
  .preview { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; padding: 12px; border-radius: 12px; background: var(--surface-2); }
  .preview.two { grid-template-columns: repeat(2, 1fr); }
  .preview span { display: block; font-size: 11.5px; color: var(--text-2); }
  .preview strong { font-size: 15px; font-weight: 700; font-variant-numeric: tabular-nums; }
  .form-error { font-size: 13px; color: var(--bad); }
  .form-error:empty { display: none; }
  #registerCard.is-highlighted { box-shadow: 0 0 0 2px var(--caramel); }

  /* ---------- Sipariş önerileri ---------- */
  .list { list-style: none; margin: 0; padding: 0; }
  .list li { display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 10px 0; border-top: 1px solid var(--grid); }
  .list li:first-child { border-top: 0; padding-top: 0; }
  .list .empty { display: block; padding: 6px 0; text-align: left; }

  /* ---------- Son işlemler (fiş görünümü) ---------- */
  .receipt {
    position: relative; margin-bottom: 12px;
    padding: 20px 22px 18px; border-radius: 14px 14px 0 0;
    background: var(--surface); box-shadow: var(--shadow);
    font-family: var(--font-mono); font-size: 12.5px;
  }
  .receipt::after {   /* fişin tırtıklı alt kenarı */
    content: ""; position: absolute; left: 0; right: 0; bottom: -10px; height: 10px;
    background:
      linear-gradient(135deg, var(--surface) 50%, transparent 50%) 0 0 / 14px 10px repeat-x,
      linear-gradient(225deg, var(--surface) 50%, transparent 50%) 0 0 / 14px 10px repeat-x;
  }
  .receipt-head { text-align: center; letter-spacing: .12em; font-weight: 700; }
  .receipt-sub { text-align: center; color: var(--text-2); font-size: 11.5px; margin-top: 2px; }
  .receipt hr { border: 0; border-top: 1px dashed var(--text-2); opacity: .5; margin: 12px 0; }
  .receipt ul { list-style: none; margin: 0; padding: 0; display: grid; gap: 10px; }
  .r-line { display: flex; justify-content: space-between; gap: 10px; }
  .r-line span:first-child { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .r-line span:last-child { white-space: nowrap; font-weight: 700; }
  .r-meta { color: var(--text-2); font-size: 11.5px; }
  .is-restock .r-line span:last-child { color: var(--caramel); }
  .receipt-total { display: flex; justify-content: space-between; font-weight: 700; font-size: 13.5px; }
  .receipt-thanks { margin-top: 10px; text-align: center; color: var(--text-2); font-size: 11.5px; }

  /* ---------- Tooltip ve bildirim ---------- */
  .tooltip {
    position: fixed; z-index: 20; pointer-events: none;
    min-width: 170px; max-width: 260px; padding: 9px 12px;
    background: var(--surface); border: 1px solid var(--line); border-radius: 12px;
    box-shadow: 0 10px 26px rgba(59, 42, 30, 0.18); font-size: 12px;
  }
  .tt-value { font-size: 15px; font-weight: 700; }
  .tt-label { display: flex; align-items: center; gap: 6px; margin-top: 1px; color: var(--text-2); }
  .tt-key { flex: none; width: 12px; height: 2px; border-radius: 1px; background: var(--caramel); }
  .tt-meta { margin-top: 6px; padding-top: 6px; border-top: 1px solid var(--grid); color: var(--text-2); }

  .toast {
    position: fixed; left: 50%; bottom: 22px; z-index: 30;
    display: flex; align-items: center; gap: 16px;
    max-width: calc(100vw - 32px); padding: 12px 18px; border-radius: 14px;
    background: var(--espresso); color: var(--on-espresso);
    font-size: 13.5px; font-weight: 500;
    box-shadow: 0 14px 34px rgba(0, 0, 0, 0.25);
    opacity: 0; transform: translate(-50%, 12px); pointer-events: none;
    transition: opacity .2s, transform .2s;
  }
  .toast.is-visible { opacity: 1; transform: translate(-50%, 0); pointer-events: auto; }
  .toast[data-type="error"] { background: var(--bad); color: #fff; }
  .toast button { flex: none; padding: 0; border: 0; background: none; color: inherit; font-weight: 700; text-decoration: underline; text-underline-offset: 3px; cursor: pointer; }

  footer { margin-top: 32px; text-align: center; font-size: 12.5px; color: var(--text-2); }
  footer .hand { font-family: var(--font-hand); font-size: 19px; color: var(--text); }

  /* ---------- Küçük ekranlar ---------- */
  @media (max-width: 1100px) {
    .kpis { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  }
  @media (max-width: 1040px) {
    .layout { grid-template-columns: minmax(0, 1fr); }
  }
  @media (max-width: 640px) {
    .page { padding: 18px 14px 36px; }
    .kpis { grid-template-columns: minmax(0, 1fr); }
    .divider { display: none; }
    .bar-row { grid-template-columns: 112px minmax(0, 1fr); gap: 10px; }
    .table-tools, .table-tools input[type="search"] { width: 100%; }
    .brand-name { font-size: 36px; }
  }
  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { animation: none !important; transition: none !important; }
  }
</style>
</head>

<body>
<div class="page">

  <header class="top">
    <div class="brand">
      <div class="brand-mark" aria-hidden="true">
        <svg width="28" height="28" viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M6 13h16v6.5a6.5 6.5 0 0 1-6.5 6.5h-3A6.5 6.5 0 0 1 6 19.5V13Z"/>
          <path d="M22 14.5h1.8a3.2 3.2 0 0 1 0 6.4H22"/>
          <path d="M11 4.5c-1.2 1.4 1.2 2.6 0 4.2M15.5 3.5c-1.2 1.6 1.2 3 0 4.8"/>
          <path d="M4.5 28.5h19"/>
        </svg>
      </div>
      <div>
        <h1 class="brand-name" id="shopName">Mola Kahve</h1>
        <svg class="squiggle" width="150" height="9" viewBox="0 0 150 9" aria-hidden="true">
          <path d="M2 5.5C18 1.5 30 8.5 48 5S80 1.5 98 5.5s32 2.5 50-2" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"/>
        </svg>
        <p class="brand-tagline">satış &amp; stok defteri · <span id="today"></span></p>
      </div>
    </div>

    <div class="top-actions">
      <button class="btn" id="csvBtn" type="button" title="Seçili dönemin satışlarını Excel'de açılabilen CSV olarak indir">
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 4v11M7 10l5 5 5-5M5 20h14"/></svg>
        CSV indir
      </button>
      <button class="btn" id="themeBtn" type="button">
        <svg class="icon-moon" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 14.5A8 8 0 1 1 9.5 4a6.5 6.5 0 0 0 10.5 10.5Z"/></svg>
        <svg class="icon-sun" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M4.9 4.9l1.4 1.4M17.7 17.7l1.4 1.4M2 12h2M20 12h2M4.9 19.1l1.4-1.4M17.7 6.3l1.4-1.4"/></svg>
        <span id="themeLabel">Gece modu</span>
      </button>
      <button class="btn btn-ghost" id="resetBtn" type="button">Örnek verileri yükle</button>
    </div>
  </header>

  <!-- Dönem ve kategori filtreleri: alttaki bütün rakamları etkiliyor -->
  <nav class="toolbar" aria-label="Filtreler">
    <div class="seg" role="group" aria-label="Dönem">
      <button type="button" data-period="today">Bugün</button>
      <button type="button" data-period="7d">7 gün</button>
      <button type="button" data-period="30d">30 gün</button>
    </div>
    <span class="divider" aria-hidden="true"></span>
    <div class="chips" id="categoryChips"></div>
  </nav>

  <section class="kpis" aria-label="Özet">
    <article class="card kpi">
      <div class="kpi-label"><span class="kpi-icon" aria-hidden="true">₺</span>Ciro</div>
      <div class="kpi-value" id="kpiRevenue">–</div>
      <div class="kpi-sub" id="kpiRevenueSub"></div>
      <div class="kpi-delta" id="kpiRevenueDelta"></div>
    </article>

    <article class="card kpi">
      <div class="kpi-label">
        <span class="kpi-icon" aria-hidden="true"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 17l5-5 4 4 7-7"/><path d="M14 9h6v6"/></svg></span>
        Brüt kâr
      </div>
      <div class="kpi-value" id="kpiProfit">–</div>
      <div class="kpi-sub" id="kpiProfitSub"></div>
      <div class="kpi-delta" id="kpiProfitDelta"></div>
    </article>

    <article class="card kpi">
      <div class="kpi-label">
        <span class="kpi-icon" aria-hidden="true"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 8h14l-1.2 11.1a2 2 0 0 1-2 1.9H8.2a2 2 0 0 1-2-1.9L5 8Z"/><path d="M9 8V6a3 3 0 0 1 6 0v2"/></svg></span>
        Satılan ürün
      </div>
      <div class="kpi-value" id="kpiUnits">–</div>
      <div class="kpi-sub" id="kpiUnitsSub"></div>
      <div class="kpi-delta" id="kpiUnitsDelta"></div>
    </article>

    <article class="card kpi" id="kpiCriticalCard">
      <div class="kpi-label">
        <span class="kpi-icon" aria-hidden="true"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M10.3 3.9 2.4 17.5A2 2 0 0 0 4.1 20.5h15.8a2 2 0 0 0 1.7-3L13.7 3.9a2 2 0 0 0-3.4 0Z"/><path d="M12 9v4M12 17h.01"/></svg></span>
        Kritik stok
      </div>
      <div class="kpi-value" id="kpiCritical">–</div>
      <div class="kpi-sub" id="kpiCriticalSub"></div>
      <div class="kpi-delta"><button class="link" id="showCriticalBtn" type="button">Tabloda göster</button></div>
    </article>
  </section>

  <div class="layout">
    <main class="col">

      <section class="card" aria-labelledby="trendTitle">
        <div class="card-head">
          <div>
            <h2 class="card-title" id="trendTitle">Günlük ciro</h2>
            <p class="card-sub" id="trendSub"></p>
          </div>
          <div class="legend" aria-hidden="true">
            <span><i class="swatch"></i>Ciro</span>
            <span><i class="swatch is-partial"></i>Devam ediyor</span>
          </div>
        </div>
        <div class="trend" id="trend"></div>
      </section>

      <section class="card" aria-labelledby="breakdownTitle">
        <div class="card-head">
          <div>
            <h2 class="card-title" id="breakdownTitle">Satışların dağılımı</h2>
            <p class="card-sub" id="breakdownSub"></p>
          </div>
          <div class="controls" id="breakdownControls">
            <div class="seg" role="group" aria-label="Gruplama">
              <button type="button" data-group="category">Kategori</button>
              <button type="button" data-group="product">Ürün</button>
            </div>
            <div class="seg" role="group" aria-label="Ölçü">
              <button type="button" data-metric="revenue">Ciro</button>
              <button type="button" data-metric="profit">Kâr</button>
              <button type="button" data-metric="units">Adet</button>
            </div>
          </div>
        </div>
        <div class="bars intro" id="breakdown" role="list"></div>
        <p class="footnote" id="breakdownNote"></p>
      </section>

      <section class="card" aria-labelledby="tableTitle">
        <div class="card-head">
          <div>
            <h2 class="card-title" id="tableTitle">Ürünler <span class="muted small" id="tableCount"></span></h2>
            <p class="card-sub" id="tableSub"></p>
          </div>
          <div class="table-tools">
            <input type="search" id="searchInput" placeholder="Ürün ara…" aria-label="Ürün ara">
            <label class="check"><input type="checkbox" id="criticalOnly"> Sadece kritik stok</label>
          </div>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th scope="col" data-sort="name"><button type="button">Ürün <span class="arrow"></span></button></th>
                <th scope="col" data-sort="abc" title="ABC analizi: son 30 günün cirosuna göre"><button type="button">Sınıf <span class="arrow"></span></button></th>
                <th scope="col" class="num" data-sort="price"><button type="button">Fiyat <span class="arrow"></span></button></th>
                <th scope="col" class="num" data-sort="margin" title="(Satış fiyatı − maliyet) / satış fiyatı"><button type="button">Marj <span class="arrow"></span></button></th>
                <th scope="col" class="num" data-sort="stock"><button type="button">Stok <span class="arrow"></span></button></th>
                <th scope="col" class="num" data-sort="daysLeft" title="Son 14 günün satış hızıyla mevcut stok kaç gün yeter"><button type="button">Yeter <span class="arrow"></span></button></th>
                <th scope="col" class="num" data-sort="units"><button type="button">Satılan <span class="arrow"></span></button></th>
                <th scope="col" class="num" data-sort="revenue"><button type="button">Ciro <span class="arrow"></span></button></th>
                <th scope="col"><span class="sr-only">İşlemler</span></th>
              </tr>
            </thead>
            <tbody id="productRows"></tbody>
            <tfoot id="productTotals"></tfoot>
          </table>
        </div>
        <p class="table-foot">
          <b>ABC analizi:</b> A = son 30 günde cironun yaklaşık %80'ini getiren ürünler,
          B = sonraki %15, C = kalan %5. A sınıfı ürünlerde stok bitmesin!
        </p>
      </section>
    </main>

    <aside class="col">
      <div class="note" id="note" aria-live="polite"></div>

      <section class="card" id="registerCard" aria-labelledby="registerTitle">
        <h2 class="card-title" id="registerTitle">Kasa</h2>
        <div class="tabs" role="tablist" aria-label="Kasa işlemleri">
          <button type="button" role="tab" id="tab-sale" data-tab="sale" aria-controls="saleForm">Satış</button>
          <button type="button" role="tab" id="tab-restock" data-tab="restock" aria-controls="restockForm">Stok girişi</button>
          <button type="button" role="tab" id="tab-product" data-tab="product" aria-controls="productForm">Yeni ürün</button>
        </div>

        <form id="saleForm" role="tabpanel" data-panel="sale" aria-labelledby="tab-sale" novalidate>
          <div class="field">
            <label for="saleProduct">Ürün</label>
            <select id="saleProduct"></select>
          </div>
          <div class="field">
            <label for="saleQty">Adet</label>
            <input id="saleQty" type="number" min="1" step="1" value="1" inputmode="numeric">
          </div>
          <div class="preview" aria-live="polite">
            <div><span>Tutar</span><strong id="salePreviewTotal">–</strong></div>
            <div><span>Kâr</span><strong id="salePreviewProfit">–</strong></div>
            <div><span>Kalan stok</span><strong id="salePreviewStock">–</strong></div>
          </div>
          <p class="form-error" id="saleError" role="alert"></p>
          <button class="btn btn-dark btn-full" type="submit">Satışı kaydet</button>
        </form>

        <form id="restockForm" role="tabpanel" data-panel="restock" aria-labelledby="tab-restock" novalidate hidden>
          <div class="field">
            <label for="restockProduct">Ürün</label>
            <select id="restockProduct"></select>
          </div>
          <div class="field">
            <label for="restockQty">Gelen adet</label>
            <input id="restockQty" type="number" min="1" step="1" value="10" inputmode="numeric">
          </div>
          <div class="preview two" aria-live="polite">
            <div><span>Şu anki stok</span><strong id="restockPreviewNow">–</strong></div>
            <div><span>Yeni stok</span><strong id="restockPreviewNew">–</strong></div>
          </div>
          <p class="form-error" id="restockError" role="alert"></p>
          <button class="btn btn-dark btn-full" type="submit">Stoğa ekle</button>
        </form>

        <form id="productForm" role="tabpanel" data-panel="product" aria-labelledby="tab-product" novalidate hidden>
          <div class="field">
            <label for="newName">Ürün adı</label>
            <input id="newName" type="text" maxlength="60" placeholder="ör. Filtre Kahve 250 g" autocomplete="off">
          </div>
          <div class="field">
            <label for="newCategory">Kategori</label>
            <input id="newCategory" type="text" maxlength="30" list="categoryList" placeholder="Seç ya da yeni yaz" autocomplete="off">
            <datalist id="categoryList"></datalist>
          </div>
          <div class="field-row">
            <div class="field">
              <label for="newPrice">Satış fiyatı (₺)</label>
              <input id="newPrice" type="number" min="0.01" step="0.01" placeholder="0,00">
            </div>
            <div class="field">
              <label for="newCost">Maliyet (₺)</label>
              <input id="newCost" type="number" min="0" step="0.01" placeholder="0,00">
            </div>
          </div>
          <div class="field-row">
            <div class="field">
              <label for="newStock">Başlangıç stoğu</label>
              <input id="newStock" type="number" min="0" step="1" placeholder="0" inputmode="numeric">
            </div>
            <div class="preview" style="grid-template-columns: 1fr; align-content: center;">
              <div><span>Kâr marjı</span><strong id="newMarginPreview">–</strong></div>
            </div>
          </div>
          <p class="form-error" id="productError" role="alert"></p>
          <button class="btn btn-dark btn-full" type="submit">Ürünü ekle</button>
        </form>
      </section>

      <section class="card" aria-labelledby="reorderTitle">
        <div class="card-head" style="margin-bottom: 12px;">
          <div>
            <h2 class="card-title" id="reorderTitle">Sipariş önerileri</h2>
            <p class="card-sub">Stoğu 14 gün yetecek seviyeye tamamlar</p>
          </div>
          <button class="btn btn-small" id="copyOrderBtn" type="button" title="Tedarikçiye gönderilecek listeyi panoya kopyala">Listeyi kopyala</button>
        </div>
        <ul class="list" id="reorderList"></ul>
      </section>

      <section class="receipt" aria-labelledby="receiptTitle">
        <div class="receipt-head" id="receiptTitle">MOLA KAHVE</div>
        <div class="receipt-sub">son işlemler</div>
        <hr>
        <ul id="activityList"></ul>
        <hr>
        <div class="receipt-total"><span>BUGÜN TOPLAM</span><span id="receiptTotal">₺0</span></div>
        <div class="receipt-thanks">* yine bekleriz *</div>
      </section>
    </aside>
  </div>

  <footer>
    <p class="hand">kahve, kod ve biraz da sabır ile yapıldı ☕</p>
    <p>Veriler yalnızca bu tarayıcıda (localStorage) saklanır · Ürünler, fiyatlar ve satış geçmişi örnek amaçlı ve kurgusaldır.</p>
  </footer>
</div>

<div class="tooltip" id="tooltip" hidden></div>
<div class="toast" id="toast" role="status" aria-live="polite"></div>

<script>
'use strict';

// ------------------------------------------------------------------
// AYARLAR · panelin davranışını bu sayılarla değiştirebilirsin
// ------------------------------------------------------------------
const SHOP_NAME = 'Mola Kahve';
const STORAGE_KEY = 'mola-defter-v2';
const THEME_KEY = 'mola-tema';

const CRITICAL_LIMIT = 5;      // stok bu sayının altındaysa "kritik"
const SPEED_WINDOW_DAYS = 14;  // satış hızı = son 14 günde satılan / 14
const REORDER_DAYS = 5;        // stok 5 günden az yetecekse sipariş öner
const TARGET_DAYS = 14;        // önerilen sipariş stoğu 14 günlük seviyeye tamamlasın
const ABC_WINDOW_DAYS = 30;    // ABC analizinde son 30 güne bakıyorum
const MAX_BARS = 8;            // dağılım grafiğinde en fazla 8 ürün
const HISTORY_DAYS = 60;       // örnek veride kaç günlük geçmiş üretilsin

const DAY_MS = 24 * 60 * 60 * 1000;

const PERIODS = {
  today: { days: 1,  label: 'Bugün',      compare: 'düne göre (aynı saate kadar)', when: 'Bugün' },
  '7d':  { days: 7,  label: 'Son 7 gün',  compare: 'önceki 7 güne göre',           when: 'Bu hafta' },
  '30d': { days: 30, label: 'Son 30 gün', compare: 'önceki 30 güne göre',          when: 'Son 30 günde' },
};


// ------------------------------------------------------------------
// ÖRNEK VERİ
// cost = alış maliyeti. popularity sadece örnek satış geçmişi üretirken
// kullanılıyor: sayı büyüdükçe o ürün daha sık satılıyor.
// ------------------------------------------------------------------
const SAMPLE_PRODUCTS = [
  { name: 'Etiyopya Yirgacheffe 250 g', category: 'Kahve Çekirdeği', price: 520, cost: 300, stock: 40,  popularity: 7 },
  { name: 'Kolombiya Supremo 250 g',    category: 'Kahve Çekirdeği', price: 450, cost: 255, stock: 4,   popularity: 10 },
  { name: 'Brezilya Santos 250 g',      category: 'Kahve Çekirdeği', price: 390, cost: 215, stock: 70,  popularity: 10 },
  { name: 'Türk Kahvesi 100 g',         category: 'Kahve Çekirdeği', price: 140, cost: 70,  stock: 60,  popularity: 7 },
  { name: 'San Sebastian Cheesecake',   category: 'Tatlı',           price: 190, cost: 75,  stock: 75,  popularity: 12 },
  { name: 'Brownie',                    category: 'Tatlı',           price: 135, cost: 45,  stock: 18,  popularity: 10 },
  { name: 'Tiramisu',                   category: 'Tatlı',           price: 200, cost: 80,  stock: 3,   popularity: 6 },
  { name: 'Havuçlu Kek (dilim)',        category: 'Tatlı',           price: 120, cost: 40,  stock: 0,   popularity: 4 },
  { name: 'Cold Brew 330 ml',           category: 'Soğuk İçecek',    price: 165, cost: 60,  stock: 55,  popularity: 8 },
  { name: 'Ev Yapımı Limonata',         category: 'Soğuk İçecek',    price: 110, cost: 30,  stock: 25,  popularity: 4 },
  { name: 'Maden Suyu',                 category: 'Soğuk İçecek',    price: 35,  cost: 15,  stock: 90,  popularity: 9 },
  { name: 'French Press 600 ml',        category: 'Ekipman',         price: 850, cost: 520, stock: 6,   popularity: 0.4 },
  { name: 'V60 Dripper',                category: 'Ekipman',         price: 690, cost: 430, stock: 2,   popularity: 0.7 },
  { name: 'Termos Bardak 350 ml',       category: 'Ekipman',         price: 720, cost: 410, stock: 8,   popularity: 0.8 },
  { name: "Kağıt Filtre (100'lü)",      category: 'Ekipman',         price: 160, cost: 85,  stock: 31,  popularity: 1.8 },
];

const SAMPLE_RESTOCKS = [
  { name: 'Brezilya Santos 250 g', qty: 20, daysAgo: 3 },
  { name: 'Maden Suyu',            qty: 48, daysAgo: 1 },
];

// Math.random() her seferinde farklı sonuç verdiği için "tohumlu" (seeded) bir
// üreteç kullandım (mulberry32). Aynı tohum = aynı sayı dizisi, yani örnek
// verileri her yüklediğimde benzer bir geçmiş oluşuyor.
function seededRandom(seed) {
  return function () {
    seed = (seed + 0x6d2b79f5) | 0;
    let t = Math.imul(seed ^ (seed >>> 15), 1 | seed);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}

// Popülerliğe göre ağırlıklı seçim: popularity'si 12 olan ürün, 4 olandan 3 kat sık gelir
function pickByPopularity(products, random) {
  const total = products.reduce((sum, p) => sum + p.popularity, 0);
  let r = random() * total;
  for (const p of products) {
    r -= p.popularity;
    if (r <= 0) return p;
  }
  return products[products.length - 1];
}

function generateSampleSales(products) {
  const random = seededRandom(20261206);
  const now = Date.now();
  const sales = [];

  for (let daysAgo = HISTORY_DAYS; daysAgo >= 0; daysAgo--) {
    const day = addDays(startOfDay(now), -daysAgo);
    const weekday = new Date(day).getDay();
    const isWeekend = weekday === 0 || weekday === 6;
    // hafta sonu daha kalabalık; her güne biraz da rastgelelik
    const count = Math.round((isWeekend ? 40 : 28) * (0.8 + random() * 0.4));

    for (let i = 0; i < count; i++) {
      // İki rastgele sayının ortalaması ortaya yığılır → öğleden sonra yoğun,
      // sabah ve akşam sakin bir gün (08:00 - 21:30 arası)
      const hour = 8 + ((random() + random()) / 2) * 13.5;
      const date = day + Math.round(hour * 60 * 60 * 1000);
      if (date > now) continue; // gelecekte satış olmasın

      const product = pickByPopularity(products, random);
      const r = random();
      const qty = product.category === 'Ekipman' ? 1 : r < 0.6 ? 1 : r < 0.9 ? 2 : 3;
      sales.push({ productId: product.id, qty, price: product.price, cost: product.cost, date });
    }
  }

  sales.sort((a, b) => a.date - b.date);
  sales.forEach((sale, i) => { sale.id = i + 1; });
  return sales;
}

function createSampleData() {
  const withIds = SAMPLE_PRODUCTS.map((p, i) => ({ id: i + 1, ...p }));
  const sales = generateSampleSales(withIds);

  const products = withIds.map(({ popularity, ...p }) => ({ ...p, archived: false }));

  const restocks = SAMPLE_RESTOCKS.map((r, i) => ({
    id: i + 1,
    productId: products.find(p => p.name === r.name).id,
    qty: r.qty,
    date: addDays(startOfDay(Date.now()), -r.daysAgo) + 10 * 60 * 60 * 1000, // o gün 10:00
  }));

  return {
    products,
    sales,
    restocks,
    nextId: { product: products.length + 1, sale: sales.length + 1, restock: restocks.length + 1 },
  };
}


// ------------------------------------------------------------------
// VERİ (STATE) VE KAYDETME
// Satışlar tek tek kayıt olarak tutuluyor (tarih, adet, o anki fiyat ve maliyet).
// Ciro, kâr, grafikler... hepsi bu kayıtlardan hesaplanıyor.
// Fiyatı sonradan değişse bile geçmiş satışların tutarı bozulmuyor.
// ------------------------------------------------------------------
function loadData() {
  try {
    const saved = JSON.parse(localStorage.getItem(STORAGE_KEY));
    if (saved && Array.isArray(saved.products) && Array.isArray(saved.sales)) return saved;
  } catch (e) {
    // localStorage kapalı ya da veri bozuksa örnek veriyle devam
  }
  return createSampleData();
}

function saveData() {
  try { localStorage.setItem(STORAGE_KEY, JSON.stringify(data)); } catch (e) { /* kaydedemezsek de uygulama çalışsın */ }
}

let data = loadData();
let productsById = new Map();

// Ekranla ilgili seçimler (bunları kaydetmiyorum)
const view = {
  period: '7d',
  category: 'all',
  search: '',
  criticalOnly: false,
  group: 'category',  // dağılım: 'category' | 'product'
  metric: 'revenue',  // dağılım: 'revenue' | 'profit' | 'units'
  sortKey: 'revenue',
  sortDir: 'desc',
};


// ------------------------------------------------------------------
// YARDIMCILAR
// ------------------------------------------------------------------
const $ = selector => document.querySelector(selector);

const money0 = new Intl.NumberFormat('tr-TR', { style: 'currency', currency: 'TRY', maximumFractionDigits: 0 });
const money2 = new Intl.NumberFormat('tr-TR', { style: 'currency', currency: 'TRY', minimumFractionDigits: 2 });
const number = new Intl.NumberFormat('tr-TR');
const oneDecimal = new Intl.NumberFormat('tr-TR', { maximumFractionDigits: 1 });
const percent = new Intl.NumberFormat('tr-TR', { style: 'percent', maximumFractionDigits: 1 });
const percent0 = new Intl.NumberFormat('tr-TR', { style: 'percent', maximumFractionDigits: 0 });

function formatMoney(value) {
  const rounded = Math.round(value * 100) / 100;
  return Number.isInteger(rounded) ? money0.format(rounded) : money2.format(rounded);
}

// Grafik ekseni için kısa yazım: 12500 → "₺12,5 bin"
function formatShortMoney(value) {
  return value >= 1000 ? `₺${oneDecimal.format(value / 1000)} bin` : `₺${number.format(value)}`;
}

function formatWhen(timestamp) {
  const date = new Date(timestamp);
  const time = date.toLocaleTimeString('tr-TR', { hour: '2-digit', minute: '2-digit' });
  const diff = Math.round((startOfDay(Date.now()) - startOfDay(timestamp)) / DAY_MS);
  if (diff === 0) return `Bugün ${time}`;
  if (diff === 1) return `Dün ${time}`;
  return `${date.toLocaleDateString('tr-TR', { day: 'numeric', month: 'short' })} ${time}`;
}

function formatDays(days) {
  if (days === Infinity) return 'satış yok';
  if (days < 1) return '<1 gün';
  if (days > 30) return '30+ gün';
  return `~${Math.round(days)} gün`;
}

function startOfDay(timestamp) {
  const d = new Date(timestamp);
  d.setHours(0, 0, 0, 0);
  return d.getTime();
}

// Gün eklerken 24 saat eklemek yerine setDate kullanıyorum; yaz saati olan ülkelerde de doğru çalışsın
function addDays(timestamp, amount) {
  const d = new Date(timestamp);
  d.setDate(d.getDate() + amount);
  return d.getTime();
}

// Kullanıcının yazdığı metni HTML'e koymadan önce kaçırıyorum (XSS olmasın)
function esc(text) {
  return String(text).replace(/[&<>"']/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[ch]));
}

const normalize = text => text.trim().toLocaleLowerCase('tr');
const sumBy = (list, getValue) => list.reduce((total, item) => total + getValue(item), 0);

// Hem sayı hem metin sıralayabilen karşılaştırma (Infinity - Infinity = NaN olduğu için çıkarma kullanmadım)
function compare(a, b) {
  if (typeof a === 'string') return a.localeCompare(b, 'tr');
  return a === b ? 0 : a < b ? -1 : 1;
}

const ALERT_ICON = '<svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M10.3 3.9 2.4 17.5A2 2 0 0 0 4.1 20.5h15.8a2 2 0 0 0 1.7-3L13.7 3.9a2 2 0 0 0-3.4 0Z"/><path d="M12 9v4M12 17h.01"/></svg>';


// ------------------------------------------------------------------
// HESAPLAMALAR
// ------------------------------------------------------------------
function activeProducts() {
  // Silinen ürünleri tamamen silmiyorum, "archived" yapıyorum.
  // Böylece geçmiş satış raporları bozulmuyor.
  return data.products.filter(p => !p.archived);
}

function productsInView() {
  return activeProducts().filter(p => view.category === 'all' || p.category === view.category);
}

function getCategories() {
  return [...new Set(activeProducts().map(p => p.category))].sort((a, b) => a.localeCompare(b, 'tr'));
}

function getRange() {
  const { days } = PERIODS[view.period];
  const end = Date.now();
  const start = addDays(startOfDay(end), -(days - 1));
  // Karşılaştırma için aynı uzunlukta bir önceki dönem.
  // "Bugün" seçiliyse: dün 00:00'dan dünün şu anki saatine kadar (adil olsun diye)
  return { start, end, prevStart: addDays(start, -days), prevEnd: addDays(end, -days), days };
}

function salesBetween(start, end) {
  return data.sales.filter(sale => {
    if (sale.date < start || sale.date > end) return false;
    if (view.category === 'all') return true;
    const product = productsById.get(sale.productId);
    return product && product.category === view.category;
  });
}

function totals(sales) {
  const result = { revenue: 0, profit: 0, units: 0, count: sales.length };
  for (const s of sales) {
    result.revenue += s.qty * s.price;
    result.profit += s.qty * (s.price - s.cost);
    result.units += s.qty;
  }
  return result;
}

function statsByProduct(sales) {
  const stats = new Map();
  for (const s of sales) {
    const row = stats.get(s.productId) || { revenue: 0, profit: 0, units: 0 };
    row.revenue += s.qty * s.price;
    row.profit += s.qty * (s.price - s.cost);
    row.units += s.qty;
    stats.set(s.productId, row);
  }
  return stats;
}

// Ürün başına günlük ortalama satış (adet/gün)
function salesSpeed() {
  const since = Date.now() - SPEED_WINDOW_DAYS * DAY_MS;
  const speed = new Map();
  for (const s of data.sales) {
    if (s.date >= since) speed.set(s.productId, (speed.get(s.productId) || 0) + s.qty);
  }
  speed.forEach((units, id) => speed.set(id, units / SPEED_WINDOW_DAYS));
  return speed;
}

function daysLeft(product, speed) {
  if (product.stock === 0) return 0;
  const perDay = speed.get(product.id) || 0;
  return perDay === 0 ? Infinity : product.stock / perDay;
}

// ABC analizi: ürünleri ciroya göre büyükten küçüğe sırala, kümülatif paya bak.
// Cironun ilk %80'ini getirenler A, sonraki %15 B, kalanı C.
function abcClasses() {
  const since = Date.now() - ABC_WINDOW_DAYS * DAY_MS;
  const revenue = new Map();
  for (const s of data.sales) {
    if (s.date >= since) revenue.set(s.productId, (revenue.get(s.productId) || 0) + s.qty * s.price);
  }

  const sorted = activeProducts().sort((a, b) => (revenue.get(b.id) || 0) - (revenue.get(a.id) || 0));
  const total = sumBy(sorted, p => revenue.get(p.id) || 0);
  const classes = new Map();
  let running = 0;

  for (const p of sorted) {
    if (!total) { classes.set(p.id, 'C'); continue; }
    running += (revenue.get(p.id) || 0) / total;
    // kümülatif pay %80'e kadar A, %95'e kadar B, gerisi C (listenin başındaki ürün her durumda A)
    classes.set(p.id, running <= 0.8 || classes.size === 0 ? 'A' : running <= 0.95 ? 'B' : 'C');
  }
  return classes;
}

function reorderList() {
  const speed = salesSpeed();
  return productsInView()
    .map(product => {
      const perDay = speed.get(product.id) || 0;
      const left = daysLeft(product, speed);
      const target = Math.max(CRITICAL_LIMIT * 2, Math.ceil(perDay * TARGET_DAYS));
      return { product, left, qty: target - product.stock, needed: product.stock < CRITICAL_LIMIT || left < REORDER_DAYS };
    })
    .filter(item => item.needed && item.qty > 0)
    .sort((a, b) => compare(a.left, b.left));
}


// ------------------------------------------------------------------
// EKRANA ÇİZME
// Her değişiklikten sonra render() çağırıyorum; o da her bölümü veriden yeniden çiziyor.
// ------------------------------------------------------------------
function render() {
  productsById = new Map(data.products.map(p => [p.id, p]));
  renderFilters();
  renderKpis();
  renderNote();
  renderTrend();
  renderBreakdown();
  renderTable();
  renderReorder();
  renderSelects();
  renderActivity();
  updatePreviews();
}

function scopeLabel() {
  return view.category === 'all' ? 'tüm kategoriler' : view.category;
}

function renderFilters() {
  document.querySelectorAll('[data-period]').forEach(btn => {
    btn.setAttribute('aria-pressed', String(btn.dataset.period === view.period));
  });

  const categories = getCategories();
  if (view.category !== 'all' && !categories.includes(view.category)) view.category = 'all';

  const chip = (value, label, count) =>
    `<button type="button" class="chip" data-category="${esc(value)}" aria-pressed="${view.category === value}">
       ${esc(label)}<span class="chip-count">${count}</span>
     </button>`;

  const products = activeProducts();
  $('#categoryChips').innerHTML =
    chip('all', 'Tümü', products.length) +
    categories.map(c => chip(c, c, products.filter(p => p.category === c).length)).join('');
}

function deltaHtml(now, before) {
  if (before === 0) return now === 0 ? 'Henüz satış yok' : 'Önceki dönemde satış yok';
  const change = (now - before) / before;
  const up = change >= 0;
  return `<span class="delta ${up ? 'up' : 'down'}">${up ? '▲' : '▼'} ${percent.format(Math.abs(change))}</span> ${PERIODS[view.period].compare}`;
}

function renderKpis() {
  const range = getRange();
  const now = totals(salesBetween(range.start, range.end));
  const before = totals(salesBetween(range.prevStart, range.prevEnd));
  const margin = now.revenue ? now.profit / now.revenue : 0;

  $('#kpiRevenue').textContent = formatMoney(now.revenue);
  $('#kpiRevenueSub').textContent = `${PERIODS[view.period].label} · ${scopeLabel()}`;
  $('#kpiRevenueDelta').innerHTML = deltaHtml(now.revenue, before.revenue);

  $('#kpiProfit').textContent = formatMoney(now.profit);
  $('#kpiProfitSub').textContent = now.revenue ? `Kâr marjı ${percent.format(margin)}` : 'Kâr marjı –';
  $('#kpiProfitDelta').innerHTML = deltaHtml(now.profit, before.profit);

  $('#kpiUnits').textContent = `${number.format(now.units)} adet`;
  $('#kpiUnitsSub').textContent = `${number.format(now.count)} satış işlemi`;
  $('#kpiUnitsDelta').innerHTML = deltaHtml(now.units, before.units);

  const critical = productsInView().filter(p => p.stock < CRITICAL_LIMIT).sort((a, b) => a.stock - b.stock);
  $('#kpiCritical').textContent = `${critical.length} ürün`;
  $('#kpiCriticalSub').textContent = critical.length
    ? critical.slice(0, 3).map(p => p.name).join(', ') + (critical.length > 3 ? ` +${critical.length - 3}` : '')
    : `Tüm stoklar ${CRITICAL_LIMIT} adet ve üzerinde`;
  $('#kpiCriticalCard').classList.toggle('is-alert', critical.length > 0);
  $('#showCriticalBtn').hidden = critical.length === 0;
}

// Yapışkan not: verilere bakıp kendi kendine kısa yorumlar yazıyor
function renderNote() {
  const range = getRange();
  const sales = salesBetween(range.start, range.end);
  const byProduct = statsByProduct(sales);
  const lines = [];

  let best = null;
  byProduct.forEach((row, id) => {
    if (!best || row.units > best.units) best = { ...row, product: productsById.get(id) };
  });
  if (best) {
    lines.push(`${PERIODS[view.period].when} en çok <b>${esc(best.product.name)}</b> sattık (${number.format(best.units)} adet).`);
  }

  if (view.category === 'all' && sales.length) {
    const profitByCategory = new Map();
    byProduct.forEach((row, id) => {
      const category = productsById.get(id).category;
      profitByCategory.set(category, (profitByCategory.get(category) || 0) + row.profit);
    });
    const totalProfit = sumBy([...profitByCategory.values()], v => v);
    const [topCategory, topProfit] = [...profitByCategory].sort((a, b) => b[1] - a[1])[0];
    if (totalProfit > 0) lines.push(`Kârın en büyük kısmı: <b>${esc(topCategory)}</b> (${percent0.format(topProfit / totalProfit)}).`);
  }

  const reorder = reorderList();
  const soldOut = reorder.find(item => item.product.stock === 0);
  const runningLow = reorder.find(item => item.product.stock > 0 && item.left !== Infinity);
  if (soldOut) lines.push(`<b>${esc(soldOut.product.name)}</b> tükendi, siparişi unutma!`);
  if (runningLow) {
    const when = runningLow.left < 1 ? '1 günden kısa sürede' : `yaklaşık ${Math.round(runningLow.left)} gün içinde`;
    lines.push(`<b>${esc(runningLow.product.name)}</b> ${when} bitebilir.`);
  }

  if (!lines.length) lines.push('Bu dönemde henüz satış yok. Makine ısındı, ilk müşteriyi bekliyoruz ☕');

  $('#note').innerHTML = `<p class="note-title">Not:</p><ul>${lines.map(line => `<li>${line}</li>`).join('')}</ul>`;
}


// ---------- Günlük / saatlik ciro grafiği ----------
let trendBuckets = []; // tooltip, üzerine gelinen sütunun verisini buradan okuyor

function buildTrendBuckets(range) {
  const sales = salesBetween(range.start, range.end);
  const now = Date.now();
  const buckets = [];
  const two = n => String(n).padStart(2, '0');

  if (view.period === 'today') {
    // Kafe 08:00 - 22:00 açık; ama gece yarısı satış girildiyse o saat de görünsün
    const hours = sales.map(s => new Date(s.date).getHours());
    const first = Math.min(8, ...hours);
    const last = Math.max(21, ...hours);
    const currentHour = new Date(now).getHours();
    for (let h = first; h <= last; h++) {
      const start = new Date(range.start).setHours(h);
      buckets.push({
        start, end: start + 60 * 60 * 1000 - 1,
        label: h % 2 === 0 ? two(h) : '', sublabel: '',
        title: `Bugün ${two(h)}:00 – ${two(h + 1)}:00`,
        partial: h === currentHour, future: start > now,
      });
    }
  } else {
    for (let i = 0; i < range.days; i++) {
      const start = addDays(range.start, i);
      const date = new Date(start);
      const isToday = i === range.days - 1;
      const shortView = range.days <= 7;
      buckets.push({
        start, end: addDays(start, 1) - 1,
        label: isToday ? 'Bugün' : shortView ? date.toLocaleDateString('tr-TR', { weekday: 'short' }) : (i % 5 === 0 ? String(date.getDate()) : ''),
        sublabel: shortView ? String(date.getDate()) : '',
        title: date.toLocaleDateString('tr-TR', { weekday: 'long', day: 'numeric', month: 'long' }),
        partial: isToday, future: false, isToday,
      });
    }
  }

  for (const b of buckets) Object.assign(b, { revenue: 0, profit: 0, units: 0 });
  for (const s of sales) {
    const bucket = buckets.find(b => s.date >= b.start && s.date <= b.end);
    if (!bucket) continue;
    bucket.revenue += s.qty * s.price;
    bucket.profit += s.qty * (s.price - s.cost);
    bucket.units += s.qty;
  }
  return buckets;
}

// Eksen için "güzel" sayılar: 0, 2.500, 5.000, 7.500 gibi
function niceScale(maxValue, tickCount = 4) {
  if (maxValue <= 0) return { max: 1000, step: 250 };
  const rough = maxValue / tickCount;
  const power = 10 ** Math.floor(Math.log10(rough));
  const step = [1, 2, 2.5, 5, 10].map(m => m * power).find(s => s >= rough);
  return { max: Math.ceil(maxValue / step) * step, step };
}

// Üstü yuvarlatılmış, altı düz sütun
function columnPath(x, top, width, base, radius) {
  const r = Math.min(radius, width / 2, base - top);
  return `M${x},${base} V${top + r} Q${x},${top} ${x + r},${top} H${x + width - r} Q${x + width},${top} ${x + width},${top + r} V${base} Z`;
}

function renderTrend() {
  const range = getRange();
  const buckets = buildTrendBuckets(range);
  trendBuckets = buckets;

  const box = $('#trend');
  const width = Math.max(300, box.clientWidth);
  const height = 236;
  const pad = { top: 24, right: 6, bottom: buckets.some(b => b.sublabel) ? 40 : 28, left: 62 };
  const plotW = width - pad.left - pad.right;
  const plotH = height - pad.top - pad.bottom;
  const base = pad.top + plotH;

  const total = sumBy(buckets, b => b.revenue);
  const { max, step } = niceScale(Math.max(...buckets.map(b => b.revenue)));
  const y = value => base - (value / max) * plotH;
  const band = plotW / buckets.length;
  const barW = Math.min(24, band * 0.62);

  $('#trendTitle').textContent = view.period === 'today' ? 'Saatlik ciro' : 'Günlük ciro';
  $('#trendSub').textContent = `${PERIODS[view.period].label} · ${scopeLabel()} · toplam ${formatMoney(total)}`;

  let svg = `<svg width="${width}" height="${height}" viewBox="0 0 ${width} ${height}" role="img"
                  aria-label="${esc($('#trendTitle').textContent)}: toplam ${esc(formatMoney(total))}">`;

  // yatay çizgiler + eksen yazıları
  for (let v = step; v <= max + 0.001; v += step) {
    svg += `<line class="grid" x1="${pad.left}" x2="${width - pad.right}" y1="${y(v)}" y2="${y(v)}"/>`;
    svg += `<text class="tick" x="${pad.left - 10}" y="${y(v) + 4}" text-anchor="end">${formatShortMoney(v)}</text>`;
  }
  svg += `<text class="tick" x="${pad.left - 10}" y="${base + 4}" text-anchor="end">₺0</text>`;

  // en yüksek sütunun değerini üstüne yazıyorum (her sütuna yazınca okunmuyor)
  const peakIndex = total ? buckets.reduce((best, b, i) => (b.revenue > buckets[best].revenue ? i : best), 0) : -1;

  buckets.forEach((b, i) => {
    const cx = pad.left + band * i + band / 2;
    if (b.revenue > 0) {
      const cls = `column${b.partial ? ' is-partial' : ''}`;
      svg += `<path class="${cls}" data-index="${i}" d="${columnPath(cx - barW / 2, y(b.revenue), barW, base, 4)}"/>`;
    }
    if (i === peakIndex) {
      svg += `<text class="peak" x="${cx}" y="${y(b.revenue) - 7}" text-anchor="middle">${formatShortMoney(b.revenue)}</text>`;
    }
    if (b.label) {
      svg += `<text class="xlabel${b.isToday ? ' is-today' : ''}" x="${cx}" y="${base + 17}" text-anchor="middle">${esc(b.label)}</text>`;
    }
    if (b.sublabel) {
      svg += `<text class="xlabel" x="${cx}" y="${base + 31}" text-anchor="middle">${esc(b.sublabel)}</text>`;
    }
    // görünmez geniş alan: fareyle tam sütunun üstüne gelmek gerekmesin
    svg += `<rect class="hit" data-index="${i}" x="${pad.left + band * i}" y="${pad.top}" width="${band}" height="${plotH}" tabindex="0"
                  aria-label="${esc(b.title)}: ${esc(formatMoney(b.revenue))}"/>`;
  });

  svg += `<line class="base" x1="${pad.left}" x2="${width - pad.right}" y1="${base}" y2="${base}"/></svg>`;
  box.innerHTML = svg;
}


// ---------- Dağılım (kategori / ürün) ----------
function renderBreakdown() {
  const range = getRange();
  const sales = salesBetween(range.start, range.end);
  // Tek kategori seçiliyken "kategoriye göre" tek çubuk olur, anlamsız; ürüne geçiyorum
  const group = view.category === 'all' ? view.group : 'product';
  const metric = view.metric;

  const rowsByKey = new Map();
  statsByProduct(sales).forEach((stat, id) => {
    const product = productsById.get(id);
    const key = group === 'category' ? product.category : product.name;
    const row = rowsByKey.get(key) || { label: key, revenue: 0, profit: 0, units: 0 };
    row.revenue += stat.revenue;
    row.profit += stat.profit;
    row.units += stat.units;
    rowsByKey.set(key, row);
  });

  let rows = [...rowsByKey.values()].filter(r => r[metric] > 0).sort((a, b) => b[metric] - a[metric]);
  const total = sumBy(rows, r => r[metric]);
  const hidden = Math.max(0, rows.length - MAX_BARS);
  rows = rows.slice(0, MAX_BARS);
  const max = Math.max(0, ...rows.map(r => r[metric]));

  document.querySelectorAll('[data-group]').forEach(btn => {
    btn.setAttribute('aria-pressed', String(btn.dataset.group === group));
    if (btn.dataset.group === 'category') btn.disabled = view.category !== 'all';
  });
  document.querySelectorAll('[data-metric]').forEach(btn => {
    btn.setAttribute('aria-pressed', String(btn.dataset.metric === metric));
  });

  const metricName = { revenue: 'ciro', profit: 'brüt kâr', units: 'satış adedi' }[metric];
  $('#breakdownSub').textContent = `${group === 'category' ? 'Kategorilere' : 'Ürünlere'} göre ${metricName} · ${PERIODS[view.period].label.toLocaleLowerCase('tr')}`;

  const formatValue = value => metric === 'units' ? `${number.format(value)} adet` : formatMoney(value);
  const box = $('#breakdown');

  if (!rows.length) {
    box.innerHTML = '<p class="empty">Bu dönemde satış yok.</p>';
    $('#breakdownNote').textContent = '';
    return;
  }

  box.innerHTML = rows.map(r => {
    const share = total ? r[metric] / total : 0;
    return `<div class="bar-row" role="listitem" tabindex="0"
                 data-label="${esc(r.label)}" data-revenue="${r.revenue}" data-profit="${r.profit}" data-units="${r.units}" data-share="${share}"
                 aria-label="${esc(r.label)}: ${esc(formatValue(r[metric]))}, pay ${percent.format(share)}">
              <span class="bar-label" title="${esc(r.label)}">${esc(r.label)}</span>
              <span class="bar-track">
                <span class="bar" style="--ratio: ${max ? r[metric] / max : 0}"></span>
                <span class="bar-value">${formatValue(r[metric])}</span>
              </span>
            </div>`;
  }).join('');

  $('#breakdownNote').textContent = hidden
    ? `En yüksek ${MAX_BARS} ürün gösteriliyor, ${hidden} ürün daha var. Paylar hepsine göre hesaplandı.`
    : '';
}


// ---------- Ürün tablosu ----------
function renderTable() {
  const range = getRange();
  const stats = statsByProduct(salesBetween(range.start, range.end));
  const speed = salesSpeed();
  const abc = abcClasses();
  const query = normalize(view.search);

  const rows = productsInView()
    .map(p => {
      const s = stats.get(p.id) || { units: 0, revenue: 0 };
      return {
        ...p,
        units: s.units,
        revenue: s.revenue,
        margin: (p.price - p.cost) / p.price,
        daysLeft: daysLeft(p, speed),
        abc: abc.get(p.id) || 'C',
      };
    })
    .filter(p => !query || normalize(p.name).includes(query))
    .filter(p => !view.criticalOnly || p.stock < CRITICAL_LIMIT)
    .sort((a, b) => compare(a[view.sortKey], b[view.sortKey]) * (view.sortDir === 'asc' ? 1 : -1));

  $('#tableCount').textContent = `(${rows.length})`;
  $('#tableSub').textContent = `Satılan ve ciro: ${PERIODS[view.period].label.toLocaleLowerCase('tr')} · "Yeter": son ${SPEED_WINDOW_DAYS} günün satış hızına göre`;

  document.querySelectorAll('th[data-sort]').forEach(th => {
    const active = th.dataset.sort === view.sortKey;
    th.querySelector('.arrow').textContent = active ? (view.sortDir === 'asc' ? '▲' : '▼') : '';
    if (active) th.setAttribute('aria-sort', view.sortDir === 'asc' ? 'ascending' : 'descending');
    else th.removeAttribute('aria-sort');
  });

  if (!rows.length) {
    $('#productRows').innerHTML = '<tr><td colspan="9" class="empty">Bu filtrelere uyan ürün yok.</td></tr>';
    $('#productTotals').innerHTML = '';
    return;
  }

  $('#productRows').innerHTML = rows.map(p => {
    const stockBadge = p.stock < CRITICAL_LIMIT
      ? `<span class="badge">${ALERT_ICON}${p.stock === 0 ? 'Tükendi' : 'Kritik'}</span>`
      : '';
    const daysCell = p.stock === 0
      ? '<span class="muted">–</span>'
      : p.daysLeft < REORDER_DAYS
        ? `<span class="days warn">${ALERT_ICON}${formatDays(p.daysLeft)}</span>`
        : `<span class="days">${formatDays(p.daysLeft)}</span>`;

    return `<tr class="${p.stock === 0 ? 'is-out' : ''}">
      <td><div class="product-name">${esc(p.name)}</div><div class="product-cat">${esc(p.category)}</div></td>
      <td><span class="abc abc-${p.abc}" title="${p.abc} sınıfı">${p.abc}</span></td>
      <td class="num">${formatMoney(p.price)}</td>
      <td class="num">${percent0.format(p.margin)}</td>
      <td class="num"><span class="stock-cell">${stockBadge}${number.format(p.stock)}</span></td>
      <td class="num">${daysCell}</td>
      <td class="num">${number.format(p.units)}</td>
      <td class="num">${formatMoney(p.revenue)}</td>
      <td class="actions">
        <button type="button" class="btn btn-small" data-action="sell" data-id="${p.id}" ${p.stock === 0 ? 'disabled' : ''} aria-label="${esc(p.name)} sat">Sat</button>
        <button type="button" class="btn btn-small btn-ghost" data-action="archive" data-id="${p.id}" aria-label="${esc(p.name)} ürününü sil">Sil</button>
      </td>
    </tr>`;
  }).join('');

  $('#productTotals').innerHTML = `<tr>
    <td colspan="4">Toplam</td>
    <td class="num">${number.format(sumBy(rows, p => p.stock))}</td>
    <td></td>
    <td class="num">${number.format(sumBy(rows, p => p.units))}</td>
    <td class="num">${formatMoney(sumBy(rows, p => p.revenue))}</td>
    <td></td>
  </tr>`;
}


// ---------- Sipariş önerileri ----------
function renderReorder() {
  const list = reorderList();
  $('#copyOrderBtn').hidden = list.length === 0;

  if (!list.length) {
    $('#reorderList').innerHTML = '<li class="empty">Şu an sipariş gereken ürün yok 👌</li>';
    return;
  }

  $('#reorderList').innerHTML = list.map(({ product, left, qty }) => `
    <li>
      <div>
        <div class="product-name">${esc(product.name)}</div>
        <div class="small muted">Stok ${number.format(product.stock)} · ${product.stock === 0 ? 'tükendi' : `${formatDays(left)} yeter`}</div>
      </div>
      <button type="button" class="btn btn-small" data-restock="${product.id}" data-qty="${qty}" title="Stok girişi formunu doldur">+${number.format(qty)} ekle</button>
    </li>`).join('');
}


// ---------- Kasa formlarındaki ürün listeleri ----------
function productOptions({ disableEmpty }) {
  return getCategories().map(category => {
    const options = activeProducts()
      .filter(p => p.category === category)
      .sort((a, b) => a.name.localeCompare(b.name, 'tr'))
      .map(p => {
        const disabled = disableEmpty && p.stock === 0;
        const info = p.stock === 0 ? 'tükendi' : `stok ${p.stock}`;
        return `<option value="${p.id}" ${disabled ? 'disabled' : ''}>${esc(p.name)} · ${formatMoney(p.price)} (${info})</option>`;
      }).join('');
    return `<optgroup label="${esc(category)}">${options}</optgroup>`;
  }).join('');
}

function renderSelects() {
  for (const [id, disableEmpty] of [['#saleProduct', true], ['#restockProduct', false]]) {
    const select = $(id);
    const previous = select.value;
    select.innerHTML = `<option value="">Ürün seç…</option>${productOptions({ disableEmpty })}`;
    const option = select.querySelector(`option[value="${previous}"]`);
    select.value = option && !option.disabled ? previous : '';
  }
  $('#categoryList').innerHTML = getCategories().map(c => `<option value="${esc(c)}"></option>`).join('');
}

function updatePreviews() {
  // satış
  const saleProduct = productsById.get(Number($('#saleProduct').value));
  const qty = $('#saleQty').valueAsNumber;
  if (saleProduct && qty >= 1) {
    $('#salePreviewTotal').textContent = formatMoney(saleProduct.price * qty);
    $('#salePreviewProfit').textContent = formatMoney((saleProduct.price - saleProduct.cost) * qty);
    $('#salePreviewStock').textContent = qty > saleProduct.stock ? 'Yetersiz' : number.format(saleProduct.stock - qty);
  } else {
    $('#salePreviewTotal').textContent = '–';
    $('#salePreviewProfit').textContent = '–';
    $('#salePreviewStock').textContent = saleProduct ? number.format(saleProduct.stock) : '–';
  }

  // stok girişi
  const restockProduct = productsById.get(Number($('#restockProduct').value));
  const incoming = $('#restockQty').valueAsNumber;
  $('#restockPreviewNow').textContent = restockProduct ? number.format(restockProduct.stock) : '–';
  $('#restockPreviewNew').textContent = restockProduct && incoming >= 1 ? number.format(restockProduct.stock + incoming) : '–';

  // yeni ürün marjı
  const price = $('#newPrice').valueAsNumber;
  const cost = $('#newCost').valueAsNumber;
  $('#newMarginPreview').textContent = price > 0 && cost >= 0 ? percent.format((price - cost) / price) : '–';
}


// ---------- Son işlemler (fiş) ----------
function renderActivity() {
  const items = [
    ...data.sales.slice(-8).map(s => ({ type: 'sale', date: s.date, item: s })),
    ...data.restocks.slice(-8).map(r => ({ type: 'restock', date: r.date, item: r })),
  ].sort((a, b) => b.date - a.date).slice(0, 6);

  $('#activityList').innerHTML = items.length ? items.map(({ type, item }) => {
    const name = esc(productsById.get(item.productId)?.name ?? 'Silinmiş ürün');
    if (type === 'sale') {
      return `<li>
        <div class="r-line"><span>${name}</span><span>+${formatMoney(item.qty * item.price)}</span></div>
        <div class="r-meta">${item.qty} adet × ${formatMoney(item.price)} · ${formatWhen(item.date)}</div>
      </li>`;
    }
    return `<li class="is-restock">
      <div class="r-line"><span>${name}</span><span>+${item.qty} stok</span></div>
      <div class="r-meta">Stok girişi · ${formatWhen(item.date)}</div>
    </li>`;
  }).join('') : '<li class="r-meta">Henüz işlem yok.</li>';

  // fişin altındaki "bugün toplam" kategori filtresinden bağımsız
  const todayStart = startOfDay(Date.now());
  const todayTotal = sumBy(data.sales.filter(s => s.date >= todayStart), s => s.qty * s.price);
  $('#receiptTotal').textContent = formatMoney(todayTotal);
}


// ------------------------------------------------------------------
// İŞLEMLER (verinin değiştiği yerler)
// Hepsi { ok: true } ya da { ok: false, field, message } döndürüyor;
// formlar da buna göre hata gösteriyor.
// ------------------------------------------------------------------
function sellProduct(productId, qty) {
  const product = productsById.get(productId);
  if (!product || product.archived) return { ok: false, field: 'product', message: 'Önce bir ürün seç.' };
  if (!Number.isInteger(qty) || qty < 1) return { ok: false, field: 'qty', message: 'Adet 1 veya daha büyük bir tam sayı olmalı.' };
  if (product.stock === 0) return { ok: false, field: 'product', message: `${product.name} tükendi.` };
  if (qty > product.stock) {
    return { ok: false, field: 'qty', message: `Stok yetmiyor: ${product.name} için en fazla ${product.stock} adet satabilirsin.` };
  }

  product.stock -= qty;
  const sale = { id: data.nextId.sale++, productId, qty, price: product.price, cost: product.cost, date: Date.now() };
  data.sales.push(sale);
  saveData();
  return { ok: true, sale, product };
}

function undoSale(saleId) {
  const index = data.sales.findIndex(s => s.id === saleId);
  if (index === -1) return;
  const [sale] = data.sales.splice(index, 1);
  const product = data.products.find(p => p.id === sale.productId);
  if (product) product.stock += sale.qty;
  saveData();
  render();
  showToast('Satış geri alındı, stok iade edildi.');
}

function restockProduct(productId, qty) {
  const product = productsById.get(productId);
  if (!product || product.archived) return { ok: false, field: 'product', message: 'Önce bir ürün seç.' };
  if (!Number.isInteger(qty) || qty < 1 || qty > 10000) return { ok: false, field: 'qty', message: 'Gelen adet 1 ile 10.000 arasında bir tam sayı olmalı.' };

  product.stock += qty;
  data.restocks.push({ id: data.nextId.restock++, productId, qty, date: Date.now() });
  saveData();
  return { ok: true, product };
}

function addProduct({ name, category, price, cost, stock }) {
  name = name.trim();
  category = category.trim();

  if (!name) return { ok: false, field: 'name', message: 'Ürün adını yazmadın.' };
  if (activeProducts().some(p => normalize(p.name) === normalize(name))) {
    return { ok: false, field: 'name', message: 'Bu isimde bir ürün zaten var.' };
  }
  if (!category) return { ok: false, field: 'category', message: 'Bir kategori seç ya da yeni bir tane yaz.' };
  if (!(price > 0)) return { ok: false, field: 'price', message: 'Satış fiyatı 0’dan büyük olmalı.' };
  if (!(cost >= 0)) return { ok: false, field: 'cost', message: 'Maliyeti yaz (bilmiyorsan 0 girebilirsin).' };
  if (cost >= price) return { ok: false, field: 'cost', message: 'Maliyet satış fiyatından düşük olmalı, yoksa her satışta zarar ederiz 🙂' };
  if (!Number.isInteger(stock) || stock < 0) return { ok: false, field: 'stock', message: 'Stok 0 veya daha büyük bir tam sayı olmalı.' };

  // "tatlı" yazılırsa yeni kategori açmak yerine var olan "Tatlı"ya bağlıyorum
  const existing = getCategories().find(c => normalize(c) === normalize(category));
  const product = {
    id: data.nextId.product++,
    name,
    category: existing || category,
    price: Math.round(price * 100) / 100,
    cost: Math.round(cost * 100) / 100,
    stock,
    archived: false,
  };
  data.products.push(product);
  saveData();
  return { ok: true, product };
}

function archiveProduct(productId) {
  const product = data.products.find(p => p.id === productId);
  if (!product) return null;
  product.archived = true;
  saveData();
  return product;
}

// Excel'de açılabilen CSV. Türkçe Excel ondalık ayırıcı olarak virgül kullandığı için
// sütun ayırıcıyı noktalı virgül yaptım. Başa BOM (﻿) ekledim ki ğ, ş, İ bozulmasın.
function exportCsv() {
  const range = getRange();
  const sales = salesBetween(range.start, range.end);
  if (!sales.length) {
    showToast('Bu dönemde dışa aktarılacak satış yok.', { type: 'error' });
    return;
  }

  const decimal = value => value.toFixed(2).replace('.', ',');
  const cell = value => {
    const text = String(value);
    return /[;"\n]/.test(text) ? `"${text.replace(/"/g, '""')}"` : text;
  };

  const header = ['Tarih', 'Saat', 'Ürün', 'Kategori', 'Adet', 'Birim fiyat', 'Tutar', 'Maliyet', 'Kâr'];
  const lines = sales.map(s => {
    const product = productsById.get(s.productId);
    const date = new Date(s.date);
    return [
      date.toLocaleDateString('tr-TR'),
      date.toLocaleTimeString('tr-TR', { hour: '2-digit', minute: '2-digit' }),
      product ? product.name : '?',
      product ? product.category : '',
      s.qty,
      decimal(s.price),
      decimal(s.qty * s.price),
      decimal(s.qty * s.cost),
      decimal(s.qty * (s.price - s.cost)),
    ];
  });

  const csv = '﻿' + [header, ...lines].map(row => row.map(cell).join(';')).join('\r\n');
  const url = URL.createObjectURL(new Blob([csv], { type: 'text/csv;charset=utf-8' }));
  const link = document.createElement('a');
  link.href = url;
  const today = new Date();
  const stamp = `${today.getFullYear()}-${String(today.getMonth() + 1).padStart(2, '0')}-${String(today.getDate()).padStart(2, '0')}`;
  link.download = `mola-satislar-${view.period}-${stamp}.csv`;
  document.body.append(link);
  link.click();
  link.remove();
  setTimeout(() => URL.revokeObjectURL(url), 1000);
  showToast(`${number.format(sales.length)} satış CSV olarak indirildi.`);
}

async function copyOrderList() {
  const list = reorderList();
  const text = [
    `${SHOP_NAME} · sipariş listesi (${new Date().toLocaleDateString('tr-TR')})`,
    ...list.map(item => `- ${item.product.name}: ${item.qty} adet`),
  ].join('\n');
  try {
    await navigator.clipboard.writeText(text);
    showToast('Sipariş listesi panoya kopyalandı.');
  } catch (e) {
    showToast('Kopyalanamadı, tarayıcı panoya erişime izin vermedi.', { type: 'error' });
  }
}


// ------------------------------------------------------------------
// KÜÇÜK ARAYÜZ PARÇALARI: tooltip, bildirim, sekmeler, onay
// ------------------------------------------------------------------
const tooltip = $('#tooltip');

function showTooltip(html, x, y) {
  tooltip.innerHTML = html;
  tooltip.hidden = false;
  const { width, height } = tooltip.getBoundingClientRect();
  const left = x + 16 + width > window.innerWidth ? x - width - 16 : x + 16;
  const top = Math.min(y + 16, window.innerHeight - height - 8);
  tooltip.style.left = `${Math.max(8, left)}px`;
  tooltip.style.top = `${Math.max(8, top)}px`;
}

function hideTooltip() {
  tooltip.hidden = true;
  $('#trend').classList.remove('is-hovering');
  document.querySelectorAll('.column.is-active').forEach(c => c.classList.remove('is-active'));
}

function trendTooltip(index) {
  const b = trendBuckets[index];
  if (b.future) return `<div class="tt-label">${esc(b.title)}</div><div class="tt-meta">Henüz bu saate gelmedik.</div>`;
  return `<div class="tt-value">${formatMoney(b.revenue)}</div>
          <div class="tt-label"><span class="tt-key"></span>${esc(b.title)}${b.partial ? ' (devam ediyor)' : ''}</div>
          <div class="tt-meta">Kâr ${formatMoney(b.profit)} · ${number.format(b.units)} adet</div>`;
}

function highlightColumn(index) {
  $('#trend').classList.add('is-hovering');
  document.querySelectorAll('.column').forEach(c => c.classList.toggle('is-active', c.dataset.index === String(index)));
}

function breakdownTooltip(row) {
  const d = row.dataset;
  const lines = { revenue: `Ciro ${formatMoney(+d.revenue)}`, profit: `Kâr ${formatMoney(+d.profit)}`, units: `${number.format(+d.units)} adet` };
  const main = view.metric === 'units' ? `${number.format(+d.units)} adet` : formatMoney(+d[view.metric]);
  const others = Object.keys(lines).filter(key => key !== view.metric).map(key => lines[key]).join(' · ');
  return `<div class="tt-value">${main}</div>
          <div class="tt-label"><span class="tt-key"></span>${esc(d.label)}</div>
          <div class="tt-meta">${others} · Pay ${percent.format(+d.share)}</div>`;
}

let toastTimer;
function showToast(message, { type = 'ok', actionLabel, onAction } = {}) {
  const toast = $('#toast');
  toast.dataset.type = type;
  toast.innerHTML = `<span>${esc(message)}</span>`;
  if (actionLabel) {
    const button = document.createElement('button');
    button.type = 'button';
    button.textContent = actionLabel;
    button.addEventListener('click', () => {
      toast.classList.remove('is-visible');
      onAction();
    });
    toast.append(button);
  }
  toast.classList.add('is-visible');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => toast.classList.remove('is-visible'), actionLabel ? 6000 : 3200);
}

function openTab(name) {
  document.querySelectorAll('[role="tab"]').forEach(tab => {
    const selected = tab.dataset.tab === name;
    tab.setAttribute('aria-selected', String(selected));
    tab.tabIndex = selected ? 0 : -1;
  });
  document.querySelectorAll('[role="tabpanel"]').forEach(panel => {
    panel.hidden = panel.dataset.panel !== name;
  });
}

function flashRegister() {
  const card = $('#registerCard');
  card.scrollIntoView({ behavior: 'smooth', block: 'center' });
  card.classList.add('is-highlighted');
  setTimeout(() => card.classList.remove('is-highlighted'), 1200);
}

// Silme / sıfırlama gibi geri dönüşü olmayan işlemlerde "bir kez daha tıkla" onayı.
// confirm() kutusu yerine bunu seçtim; hem daha şık hem de bazı ortamlarda confirm engelleniyor.
function confirmThen(button, confirmLabel, action) {
  if (button.dataset.confirming === 'true') {
    resetConfirm(button);
    action();
    return;
  }
  button.dataset.originalLabel = button.textContent;
  button.dataset.confirming = 'true';
  button.textContent = confirmLabel;
  button.classList.add('is-confirming');
  button.confirmTimer = setTimeout(() => resetConfirm(button), 3000);
}

function resetConfirm(button) {
  clearTimeout(button.confirmTimer);
  if (button.dataset.confirming !== 'true') return;
  button.dataset.confirming = 'false';
  button.textContent = button.dataset.originalLabel;
  button.classList.remove('is-confirming');
}

function showFormError(form, message, input) {
  form.querySelectorAll('[aria-invalid]').forEach(el => el.removeAttribute('aria-invalid'));
  form.querySelector('.form-error').textContent = message || '';
  if (input) {
    input.setAttribute('aria-invalid', 'true');
    input.focus();
  }
}


// ------------------------------------------------------------------
// OLAYLAR
// ------------------------------------------------------------------

// Dönem
document.querySelector('.toolbar .seg').addEventListener('click', event => {
  const button = event.target.closest('[data-period]');
  if (!button) return;
  view.period = button.dataset.period;
  render();
});

// Kategori
$('#categoryChips').addEventListener('click', event => {
  const chip = event.target.closest('[data-category]');
  if (!chip) return;
  view.category = chip.dataset.category;
  render();
});

// Dağılım grafiği kontrolleri
$('#breakdownControls').addEventListener('click', event => {
  const button = event.target.closest('button');
  if (!button || button.disabled) return;
  if (button.dataset.group) view.group = button.dataset.group;
  if (button.dataset.metric) view.metric = button.dataset.metric;
  renderBreakdown();
});

// Grafik tooltip'leri (fare + klavye)
$('#trend').addEventListener('pointermove', event => {
  const hit = event.target.closest('.hit');
  if (!hit) return hideTooltip();
  highlightColumn(hit.dataset.index);
  showTooltip(trendTooltip(hit.dataset.index), event.clientX, event.clientY);
});
$('#trend').addEventListener('pointerleave', hideTooltip);
$('#trend').addEventListener('focusin', event => {
  const hit = event.target.closest('.hit');
  if (!hit) return;
  const rect = hit.getBoundingClientRect();
  highlightColumn(hit.dataset.index);
  showTooltip(trendTooltip(hit.dataset.index), rect.left + rect.width / 2, rect.top + rect.height / 2);
});
$('#trend').addEventListener('focusout', hideTooltip);

$('#breakdown').addEventListener('pointermove', event => {
  const row = event.target.closest('.bar-row');
  if (!row) return hideTooltip();
  showTooltip(breakdownTooltip(row), event.clientX, event.clientY);
});
$('#breakdown').addEventListener('pointerleave', hideTooltip);
$('#breakdown').addEventListener('focusin', event => {
  const row = event.target.closest('.bar-row');
  if (!row) return;
  const rect = row.getBoundingClientRect();
  showTooltip(breakdownTooltip(row), rect.left + 200, rect.bottom - 4);
});
$('#breakdown').addEventListener('focusout', hideTooltip);
window.addEventListener('scroll', hideTooltip, { passive: true });

// Pencere boyutu değişince grafiği yeni genişliğe göre tekrar çiz
let resizeTimer;
window.addEventListener('resize', () => {
  clearTimeout(resizeTimer);
  resizeTimer = setTimeout(renderTrend, 150);
});

// Tablo: arama, kritik filtresi, sıralama, satır butonları
$('#searchInput').addEventListener('input', event => {
  view.search = event.target.value;
  renderTable();
});

$('#criticalOnly').addEventListener('change', event => {
  view.criticalOnly = event.target.checked;
  renderTable();
});

$('#showCriticalBtn').addEventListener('click', () => {
  view.criticalOnly = true;
  $('#criticalOnly').checked = true;
  renderTable();
  $('#tableTitle').scrollIntoView({ behavior: 'smooth', block: 'start' });
});

document.querySelector('thead').addEventListener('click', event => {
  const th = event.target.closest('th[data-sort]');
  if (!th) return;
  const key = th.dataset.sort;
  if (view.sortKey === key) {
    view.sortDir = view.sortDir === 'asc' ? 'desc' : 'asc';
  } else {
    view.sortKey = key;
    // isim, sınıf ve "kaç gün yeter" küçükten büyüğe daha mantıklı; diğerleri büyükten küçüğe
    view.sortDir = ['name', 'abc', 'daysLeft'].includes(key) ? 'asc' : 'desc';
  }
  renderTable();
});

$('#productRows').addEventListener('click', event => {
  const button = event.target.closest('button[data-action]');
  if (!button) return;
  const id = Number(button.dataset.id);

  if (button.dataset.action === 'sell') {
    openTab('sale');
    $('#saleProduct').value = String(id);
    $('#saleQty').value = 1;
    showFormError($('#saleForm'), '');
    updatePreviews();
    flashRegister();
    $('#saleQty').focus({ preventScroll: true });
    $('#saleQty').select();
  }

  if (button.dataset.action === 'archive') {
    confirmThen(button, 'Emin misin?', () => {
      const product = archiveProduct(id);
      render();
      showToast(`${product.name} listeden kaldırıldı. Geçmiş satışları raporlarda kalmaya devam ediyor.`);
    });
  }
});

// Kasa sekmeleri (ok tuşlarıyla da geçilebiliyor)
document.querySelector('[role="tablist"]').addEventListener('click', event => {
  const tab = event.target.closest('[role="tab"]');
  if (tab) openTab(tab.dataset.tab);
});
document.querySelector('[role="tablist"]').addEventListener('keydown', event => {
  if (!['ArrowLeft', 'ArrowRight'].includes(event.key)) return;
  const tabs = [...document.querySelectorAll('[role="tab"]')];
  const current = tabs.findIndex(t => t.getAttribute('aria-selected') === 'true');
  const next = tabs[(current + (event.key === 'ArrowRight' ? 1 : tabs.length - 1)) % tabs.length];
  openTab(next.dataset.tab);
  next.focus();
});

// Formlar: önizlemeler
['#saleProduct', '#saleQty', '#restockProduct', '#restockQty', '#newPrice', '#newCost'].forEach(id => {
  $(id).addEventListener('input', updatePreviews);
});

$('#saleForm').addEventListener('submit', event => {
  event.preventDefault();
  const form = event.currentTarget;
  const qty = $('#saleQty').valueAsNumber;
  const result = sellProduct(Number($('#saleProduct').value), qty);

  if (!result.ok) {
    showFormError(form, result.message, result.field === 'qty' ? $('#saleQty') : $('#saleProduct'));
    return;
  }
  showFormError(form, '');
  $('#saleQty').value = 1;
  render();

  const { product, sale } = result;
  let message = `${qty} × ${product.name} satıldı (+${formatMoney(sale.qty * sale.price)})`;
  if (product.stock < CRITICAL_LIMIT) message += `. Dikkat, stokta ${product.stock} kaldı!`;
  showToast(message, { actionLabel: 'Geri al', onAction: () => undoSale(sale.id) });
});

$('#restockForm').addEventListener('submit', event => {
  event.preventDefault();
  const form = event.currentTarget;
  const qty = $('#restockQty').valueAsNumber;
  const result = restockProduct(Number($('#restockProduct').value), qty);

  if (!result.ok) {
    showFormError(form, result.message, result.field === 'qty' ? $('#restockQty') : $('#restockProduct'));
    return;
  }
  showFormError(form, '');
  render();
  showToast(`${result.product.name} stoğuna ${qty} adet eklendi (yeni stok: ${result.product.stock}).`);
});

$('#productForm').addEventListener('submit', event => {
  event.preventDefault();
  const form = event.currentTarget;
  const fields = { name: $('#newName'), category: $('#newCategory'), price: $('#newPrice'), cost: $('#newCost'), stock: $('#newStock') };
  const result = addProduct({
    name: fields.name.value,
    category: fields.category.value,
    price: fields.price.valueAsNumber,
    cost: fields.cost.valueAsNumber,
    stock: fields.stock.valueAsNumber,
  });

  if (!result.ok) {
    showFormError(form, result.message, fields[result.field]);
    return;
  }
  showFormError(form, '');
  form.reset();
  render();
  showToast(`${result.product.name} eklendi (${result.product.category}).`);
});

// Sipariş önerisindeki "+N ekle" → stok girişi formunu doldur
$('#reorderList').addEventListener('click', event => {
  const button = event.target.closest('[data-restock]');
  if (!button) return;
  openTab('restock');
  $('#restockProduct').value = button.dataset.restock;
  $('#restockQty').value = button.dataset.qty;
  showFormError($('#restockForm'), '');
  updatePreviews();
  flashRegister();
});

$('#copyOrderBtn').addEventListener('click', copyOrderList);
$('#csvBtn').addEventListener('click', exportCsv);

$('#themeBtn').addEventListener('click', () => {
  const next = document.documentElement.dataset.theme === 'dark' ? 'light' : 'dark';
  document.documentElement.dataset.theme = next;
  try { localStorage.setItem(THEME_KEY, next); } catch (e) {}
  updateThemeLabel();
});

function updateThemeLabel() {
  $('#themeLabel').textContent = document.documentElement.dataset.theme === 'dark' ? 'Gündüz modu' : 'Gece modu';
}

$('#resetBtn').addEventListener('click', event => {
  confirmThen(event.currentTarget, 'Her şey sıfırlansın mı?', () => {
    data = createSampleData();
    saveData();
    Object.assign(view, { category: 'all', search: '', criticalOnly: false });
    $('#searchInput').value = '';
    $('#criticalOnly').checked = false;
    render();
    showToast('Örnek veriler yeniden yüklendi.');
  });
});


// ------------------------------------------------------------------
// BAŞLAT
// ------------------------------------------------------------------
$('#shopName').textContent = SHOP_NAME;
$('#receiptTitle').textContent = SHOP_NAME.toLocaleUpperCase('tr');
document.title = `${SHOP_NAME} · Satış ve Stok Defteri`;
$('#today').textContent = new Date().toLocaleDateString('tr-TR', { day: 'numeric', month: 'long', year: 'numeric', weekday: 'long' });
updateThemeLabel();
openTab('sale');
render();
setTimeout(() => $('#breakdown').classList.remove('intro'), 800); // açılış animasyonu bir kez

// TODO (ileride): aynı anda birden fazla ürün satılabilen sepet / fiş yazdırma
</script>
</body>
</html>
