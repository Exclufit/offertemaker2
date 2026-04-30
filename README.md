<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Exclufit · Trajectconfiguratie</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,700;1,500&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<style>
  :root {
    --sand:       #F4EFE6;
    --sand-dark:  #EAE3D8;
    --sand-deep:  #DDD4C4;
    --ink:        #1C1A17;
    --ink-soft:   #4A4640;
    --ink-muted:  #8A8278;
    --sage:       #5C8C6B;
    --sage-light: #EAF1EC;
    --sage-mid:   #7AB89A;
    --amber:      #C4893A;
    --amber-light:#FBF0E2;
    --white:      #FDFCFA;
    --red:        #C0483C;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--sand);
    color: var(--ink);
    min-height: 100vh;
  }

  /* ── HEADER ── */
  .header {
    background: var(--ink);
    padding: 28px 48px;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .header-left { display: flex; flex-direction: column; gap: 4px; }

  .header-label {
    font-size: 10px;
    font-weight: 600;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--sage-mid);
  }

  .header-title {
    font-family: 'Playfair Display', serif;
    font-size: 22px;
    font-weight: 700;
    color: #F0EDE8;
  }

  .btn-print {
    background: var(--sage);
    color: white;
    border: none;
    padding: 12px 28px;
    font-family: 'DM Sans', sans-serif;
    font-size: 13px;
    font-weight: 600;
    border-radius: 6px;
    cursor: pointer;
    letter-spacing: 0.5px;
    transition: background 0.2s, transform 0.15s;
  }

  .btn-print:hover { background: #4a7559; transform: translateY(-1px); }
  .btn-print:disabled { background: var(--ink-muted); cursor: not-allowed; transform: none; }

  /* ── LAYOUT ── */
  .layout {
    display: grid;
    grid-template-columns: 1fr 380px;
    gap: 0;
    min-height: calc(100vh - 80px);
  }

  /* ── LEFT: CONFIGURATOR ── */
  .configurator {
    padding: 40px 48px;
    overflow-y: auto;
  }

  /* ── CLIENT INFO ── */
  .client-section {
    background: var(--white);
    border-radius: 14px;
    padding: 28px 32px;
    margin-bottom: 28px;
    box-shadow: 0 2px 12px rgba(0,0,0,0.06);
  }

  .section-header {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 20px;
  }

  .section-num {
    width: 28px; height: 28px;
    background: var(--ink);
    color: white;
    border-radius: 50%;
    font-size: 12px;
    font-weight: 700;
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0;
  }

  .section-title-text {
    font-family: 'Playfair Display', serif;
    font-size: 17px;
    font-weight: 700;
    color: var(--ink);
  }

  .input-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
  }

  .input-group {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .input-group label {
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: var(--ink-muted);
  }

  .input-group input, .input-group select {
    font-family: 'DM Sans', sans-serif;
    font-size: 14px;
    color: var(--ink);
    background: var(--sand);
    border: 1.5px solid var(--sand-deep);
    border-radius: 8px;
    padding: 10px 14px;
    outline: none;
    transition: border-color 0.15s;
  }

  .input-group input:focus, .input-group select:focus {
    border-color: var(--sage);
  }

  /* ── BLOCK SECTION ── */
  .block-section {
    background: var(--white);
    border-radius: 14px;
    padding: 28px 32px;
    margin-bottom: 20px;
    box-shadow: 0 2px 12px rgba(0,0,0,0.06);
  }

  .block-section.active {
    border: 2px solid var(--sage);
  }

  /* ── ITEMS ── */
  .items-grid {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-top: 16px;
  }

  .item-row {
    display: flex;
    align-items: center;
    gap: 14px;
    padding: 14px 16px;
    border-radius: 10px;
    background: var(--sand);
    transition: background 0.15s;
    cursor: pointer;
    user-select: none;
  }

  .item-row:hover { background: var(--sand-dark); }

  .item-row.checked {
    background: var(--sage-light);
  }

  .item-check {
    width: 22px; height: 22px;
    border-radius: 6px;
    border: 2px solid var(--sand-deep);
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0;
    transition: all 0.15s;
  }

  .item-row.checked .item-check {
    background: var(--sage);
    border-color: var(--sage);
  }

  .item-row.checked .item-check::after {
    content: '✓';
    color: white;
    font-size: 13px;
    font-weight: 700;
  }

  .item-info { flex: 1; }

  .item-name {
    font-size: 14px;
    font-weight: 500;
    color: var(--ink);
    margin-bottom: 2px;
  }

  .item-detail {
    font-size: 12px;
    color: var(--ink-muted);
  }

  .item-price {
    font-size: 14px;
    font-weight: 600;
    color: var(--ink-soft);
    text-align: right;
    min-width: 70px;
  }

  .item-row.checked .item-price {
    color: var(--sage);
  }

  /* Qty controls */
  .qty-control {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .qty-btn {
    width: 26px; height: 26px;
    background: var(--sand-deep);
    border: none;
    border-radius: 6px;
    font-size: 16px;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    color: var(--ink);
    transition: background 0.15s;
    font-weight: 700;
    line-height: 1;
  }

  .qty-btn:hover { background: var(--sage-mid); color: white; }

  .qty-num {
    font-size: 14px;
    font-weight: 600;
    color: var(--ink);
    min-width: 20px;
    text-align: center;
  }

  /* Korting rij */
  .discount-row {
    background: var(--amber-light);
    border: 1.5px dashed var(--amber);
  }

  .discount-row.checked {
    background: #FEF3E2;
  }

  .discount-row .item-check {
    border-color: var(--amber);
  }

  .discount-row.checked .item-check {
    background: var(--amber);
    border-color: var(--amber);
  }

  .discount-row .item-price {
    color: var(--red);
  }

  .discount-row.checked .item-price {
    color: var(--red);
  }

  /* ── RIGHT: PRIJSOVERZICHT ── */
  .summary {
    background: var(--ink);
    color: #F0EDE8;
    padding: 40px 36px;
    position: sticky;
    top: 0;
    height: calc(100vh - 80px);
    overflow-y: auto;
    display: flex;
    flex-direction: column;
  }

  .summary-title {
    font-family: 'Playfair Display', serif;
    font-size: 20px;
    font-weight: 700;
    color: #F0EDE8;
    margin-bottom: 6px;
  }

  .summary-subtitle {
    font-size: 12px;
    color: var(--ink-muted);
    margin-bottom: 32px;
  }

  .summary-client {
    font-size: 13px;
    color: var(--sage-mid);
    margin-bottom: 24px;
    font-style: italic;
  }

  .summary-items {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 0;
  }

  .summary-item {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    padding: 12px 0;
    border-bottom: 1px solid rgba(255,255,255,0.08);
    gap: 12px;
  }

  .summary-item-name {
    font-size: 13px;
    color: #D4CFC8;
    line-height: 1.4;
    flex: 1;
  }

  .summary-item-price {
    font-size: 13px;
    font-weight: 600;
    color: #F0EDE8;
    white-space: nowrap;
  }

  .summary-item.discount .summary-item-price {
    color: #F4846C;
  }

  .summary-empty {
    font-size: 13px;
    color: var(--ink-muted);
    font-style: italic;
    padding: 20px 0;
  }

  .summary-divider {
    height: 1px;
    background: rgba(255,255,255,0.15);
    margin: 20px 0;
  }

  .summary-totaal-label {
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--ink-muted);
    margin-bottom: 8px;
  }

  .summary-totaal {
    font-family: 'Playfair Display', serif;
    font-size: 42px;
    font-weight: 700;
    color: var(--sage-mid);
    line-height: 1;
    margin-bottom: 6px;
  }

  .summary-korting-note {
    font-size: 12px;
    color: #F4846C;
    margin-bottom: 20px;
  }

  .summary-termijnen {
    background: rgba(255,255,255,0.06);
    border-radius: 10px;
    padding: 16px 18px;
    margin-bottom: 20px;
  }

  .summary-term-title {
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: var(--sage-mid);
    margin-bottom: 10px;
  }

  .summary-term-row {
    display: flex;
    justify-content: space-between;
    font-size: 13px;
    color: #C8C4BC;
    padding: 4px 0;
  }

  .summary-term-row strong {
    color: #F0EDE8;
  }

  .summary-note {
    font-size: 11px;
    color: var(--ink-muted);
    line-height: 1.5;
    margin-top: auto;
    padding-top: 16px;
    border-top: 1px solid rgba(255,255,255,0.08);
  }

  /* ── FYSIOTHERAPIE SECTIE ── */
  .fysio-section {
    background: var(--amber-light);
    border: 2px solid var(--amber);
    border-radius: 14px;
    padding: 24px 28px;
    margin-bottom: 20px;
  }

  .fysio-section .section-num {
    background: var(--amber);
  }

  /* ── NO ITEMS ── */
  .no-selection {
    font-size: 13px;
    color: var(--ink-muted);
    font-style: italic;
    padding: 12px 0;
    text-align: center;
  }

  /* ── ANIMATIONS ── */
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(8px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .summary-item { animation: fadeIn 0.2s ease; }

  /* ── RESPONSIVE ── */
  @media (max-width: 900px) {
    .layout { grid-template-columns: 1fr; }
    .summary { position: static; height: auto; }
    .configurator { padding: 24px 20px; }
    .header { padding: 20px 24px; }
  }
</style>
</head>
<body>

<div class="header">
  <div class="header-left">
    <div class="header-label">Exclufit · Fyzio Totaal</div>
    <div class="header-title">Trajectconfiguratie</div>
  </div>
  <button class="btn-print" onclick="generatePDF()" id="pdfBtn">
    ↓ Exporteer als PDF
  </button>
</div>

<div class="layout">

  <!-- ── CONFIGURATOR ── -->
  <div class="configurator">

    <!-- Klantgegevens -->
    <div class="client-section">
      <div class="section-header">
        <div class="section-num">1</div>
        <div class="section-title-text">Klantgegevens</div>
      </div>
      <div class="input-row">
        <div class="input-group">
          <label>Naam</label>
          <input type="text" id="clientNaam" placeholder="Voor- en achternaam" oninput="updateSummary()">
        </div>
        <div class="input-group">
          <label>Datum gesprek</label>
          <input type="date" id="clientDatum" oninput="updateSummary()">
        </div>
        <div class="input-group">
          <label>Begeleider</label>
          <select id="clientCoach" onchange="updateSummary()">
            <option value="Mayke">Mayke</option>
            <option value="Mayke & Lynn">Mayke & Lynn</option>
          </select>
        </div>
        <div class="input-group">
          <label>Startdatum traject</label>
          <input type="date" id="clientStart" oninput="updateSummary()">
        </div>
      </div>
    </div>

    <!-- Basispakket -->
    <div class="block-section" id="sec-basis">
      <div class="section-header">
        <div class="section-num">2</div>
        <div class="section-title-text">Basispakket</div>
      </div>
      <div class="items-grid" id="grid-basis"></div>
    </div>

    <!-- Vaste onderdelen -->
    <div class="block-section" id="sec-onderdelen">
      <div class="section-header">
        <div class="section-num">3</div>
        <div class="section-title-text">Onderdelen traject</div>
      </div>
      <div class="items-grid" id="grid-onderdelen"></div>
    </div>

    <!-- Add-ons -->
    <div class="block-section" id="sec-addons">
      <div class="section-header">
        <div class="section-num">4</div>
        <div class="section-title-text">Verdieping · Add-ons</div>
      </div>
      <div class="items-grid" id="grid-addons"></div>
    </div>

    <!-- Fysiotherapie declaratie -->
    <div class="fysio-section" id="sec-fysio">
      <div class="section-header">
        <div class="section-num">5</div>
        <div class="section-title-text">Fysiotherapie declaratie · Korting</div>
      </div>
      <p style="font-size:13px; color: var(--ink-soft); margin-bottom:16px; line-height:1.6;">
        Worden er in dit traject ook fysiotherapiezittingen gedeclareerd? Elke zitting levert <strong>€40 korting</strong> op het Exclufit-traject.
      </p>
      <div class="items-grid" id="grid-fysio"></div>
    </div>

  </div>

  <!-- ── SUMMARY ── -->
  <div class="summary" id="summary-panel">
    <div class="summary-title">Prijsoverzicht</div>
    <div class="summary-subtitle">Exclufit · Fyzio Totaal</div>
    <div class="summary-client" id="sum-client">Vul klantgegevens in...</div>

    <div class="summary-items" id="sum-items">
      <div class="summary-empty">Selecteer onderdelen om te beginnen</div>
    </div>

    <div class="summary-divider"></div>

    <div class="summary-totaal-label">Totaal investering</div>
    <div class="summary-totaal" id="sum-totaal">€ 0</div>
    <div class="summary-korting-note" id="sum-korting" style="display:none"></div>

    <div class="summary-termijnen" id="sum-termijnen" style="display:none">
      <div class="summary-term-title">Betalingsopties</div>
      <div id="sum-term-rows"></div>
    </div>

    <div class="summary-note">
      Prijzen zijn inclusief persoonlijke begeleiding.<br>
      Betalingsregeling altijd mogelijk — vraag ernaar.<br>
      Fyzio Totaal · Wierden
    </div>
  </div>

</div>

<script>
// ── DATA ──────────────────────────────────────────────

const BASIS = [
  { id: 'ka', naam: 'Kennismaking A · 6 weken', detail: 'Volledige begeleiding door Mayke — intake, 6 sessies, evaluatie', prijs: 695 },
  { id: 'kb', naam: 'Kennismaking B · 6 weken', detail: 'Mayke + 3 pilates sessies Lynn — intake, 3 sessies, 3 pilates, evaluatie', prijs: 695 },
  { id: 'dm_instap', naam: '3 Maanden · Instap', detail: '2x/week training — 12 sessies Mayke + 12 sessies Lynn', prijs: 1495 },
  { id: 'dm_std', naam: '3 Maanden · Standaard', detail: '2x/week training — 12 sessies Mayke + 12 sessies Lynn', prijs: 1795 },
  { id: 'dm_prem', naam: '3 Maanden · Premium', detail: '2x/week training — 12 sessies Mayke + 12 sessies Lynn', prijs: 1995 },
];

const ONDERDELEN = [
  { id: 'intake', naam: 'Intake gesprek', detail: '60 minuten', eenheid: 'sessie', prijs: 87, qty: 1, minQty: 1, maxQty: 1 },
  { id: 'sessie_mayke', naam: 'Sessie · Mayke', detail: '60 minuten persoonlijke begeleiding', eenheid: 'sessies', prijs: 87, qty: 1, minQty: 1, maxQty: 20 },
  { id: 'training_mayke', naam: 'Training · Mayke', detail: '45 minuten training + coaching', eenheid: 'trainingen', prijs: 65, qty: 1, minQty: 1, maxQty: 24 },
  { id: 'training_lynn', naam: 'Training · Lynn', detail: '45 minuten training', eenheid: 'trainingen', prijs: 60, qty: 1, minQty: 1, maxQty: 24 },
  { id: 'pilates_lynn', naam: 'Pilates · Lynn', detail: '60 minuten pilates sessie', eenheid: 'sessies', prijs: 80, qty: 1, minQty: 1, maxQty: 12 },
  { id: 'evaluatie', naam: 'Evaluatie gesprek', detail: '30 minuten', eenheid: 'sessie', prijs: 44, qty: 1, minQty: 1, maxQty: 3 },
  { id: 'afronding', naam: 'Afrondingsgesprek', detail: '30 minuten', eenheid: 'sessie', prijs: 44, qty: 1, minQty: 1, maxQty: 1 },
];

const ADDONS = [
  { id: 'adem', naam: 'Add-on · Ademhaling', detail: '4 sessies van 30 min · Julia', prijs: 200 },
  { id: 'voeding', naam: 'Add-on · Voeding', detail: '4 sessies van 30 min · Julia', prijs: 200 },
];

const FYSIO_OPTS = [
  { id: 'f1', naam: '1 fysiotherapiezitting', detail: '€40 korting', korting: 40, qty: 1 },
  { id: 'f2', naam: '2 fysiotherapiezittingen', detail: '2 × €40 = €80 korting', korting: 80, qty: 2 },
  { id: 'f3', naam: '3 fysiotherapiezittingen', detail: '3 × €40 = €120 korting', korting: 120, qty: 3 },
  { id: 'f4', naam: '4 fysiotherapiezittingen', detail: '4 × €40 = €160 korting', korting: 160, qty: 4 },
  { id: 'f5', naam: '5 fysiotherapiezittingen', detail: '5 × €40 = €200 korting', korting: 200, qty: 5 },
  { id: 'f_custom', naam: 'Aangepast aantal zittingen', detail: 'Voer het aantal in', korting: 0, qty: 0, custom: true },
];

// ── STATE ──────────────────────────────────────────────
let state = {
  basis: null,
  onderdelen: {},   // id → qty (0 = niet geselecteerd)
  addons: new Set(),
  fysio: null,
  fysioCustomQty: 0,
  mode: 'pakket',   // 'pakket' or 'custom'
};

// ── RENDER GRIDS ──────────────────────────────────────

function renderBasis() {
  const grid = document.getElementById('grid-basis');
  grid.innerHTML = '';

  // Mode toggle
  const modeWrap = document.createElement('div');
  modeWrap.style.cssText = 'display:flex;gap:10px;margin-bottom:14px;';

  ['pakket', 'custom'].forEach(m => {
    const btn = document.createElement('button');
    btn.textContent = m === 'pakket' ? '📦 Kies pakket' : '🔧 Stel zelf samen';
    btn.style.cssText = `padding:8px 18px;border-radius:20px;border:2px solid ${m === state.mode ? 'var(--sage)' : 'var(--sand-deep)'};background:${m === state.mode ? 'var(--sage-light)' : 'var(--sand)'};font-family:inherit;font-size:13px;font-weight:600;cursor:pointer;color:var(--ink);transition:all 0.15s;`;
    btn.onclick = () => { state.mode = m; state.basis = null; renderAll(); };
    modeWrap.appendChild(btn);
  });
  grid.appendChild(modeWrap);

  if (state.mode === 'pakket') {
    BASIS.forEach(item => {
      grid.appendChild(makeCheckRow(item, state.basis === item.id, () => {
        state.basis = state.basis === item.id ? null : item.id;
        renderBasis();
        updateSummary();
      }));
    });
  } else {
    const note = document.createElement('div');
    note.style.cssText = 'font-size:13px;color:var(--ink-muted);padding:8px 0 4px;font-style:italic;';
    note.textContent = 'Stel het traject op maat samen via de onderdelen hieronder.';
    grid.appendChild(note);
  }
}

function renderOnderdelen() {
  const grid = document.getElementById('grid-onderdelen');
  grid.innerHTML = '';

  const visible = state.mode === 'custom';
  document.getElementById('sec-onderdelen').style.display = visible ? 'block' : 'none';
  if (!visible) return;

  ONDERDELEN.forEach(item => {
    const qty = state.onderdelen[item.id] || 0;
    const checked = qty > 0;
    grid.appendChild(makeQtyRow(item, qty, checked,
      () => {
        if (state.onderdelen[item.id]) {
          delete state.onderdelen[item.id];
        } else {
          state.onderdelen[item.id] = item.qty;
        }
        renderOnderdelen();
        updateSummary();
      },
      (delta) => {
        const cur = state.onderdelen[item.id] || 0;
        const next = Math.min(item.maxQty, Math.max(item.minQty, cur + delta));
        if (next === 0) delete state.onderdelen[item.id];
        else state.onderdelen[item.id] = next;
        renderOnderdelen();
        updateSummary();
      }
    ));
  });
}

function renderAddons() {
  const grid = document.getElementById('grid-addons');
  grid.innerHTML = '';
  ADDONS.forEach(item => {
    grid.appendChild(makeCheckRow(item, state.addons.has(item.id), () => {
      if (state.addons.has(item.id)) state.addons.delete(item.id);
      else state.addons.add(item.id);
      renderAddons();
      updateSummary();
    }));
  });
}

function renderFysio() {
  const grid = document.getElementById('grid-fysio');
  grid.innerHTML = '';
  FYSIO_OPTS.forEach(item => {
    const row = makeCheckRow(
      { ...item, naam: item.naam, detail: item.detail, prijs: -item.korting },
      state.fysio === item.id,
      () => {
        state.fysio = state.fysio === item.id ? null : item.id;
        renderFysio();
        updateSummary();
      },
      true
    );
    grid.appendChild(row);

    // Custom input
    if (item.custom && state.fysio === 'f_custom') {
      const inp = document.createElement('div');
      inp.style.cssText = 'display:flex;align-items:center;gap:12px;padding:10px 16px;background:var(--amber-light);border-radius:8px;margin-top:4px;';
      inp.innerHTML = `<label style="font-size:13px;color:var(--ink-soft);font-weight:500;">Aantal zittingen:</label>
        <input type="number" min="0" max="20" value="${state.fysioCustomQty}"
          style="width:70px;padding:6px 10px;border-radius:6px;border:1.5px solid var(--amber);font-family:inherit;font-size:14px;font-weight:600;background:white;outline:none;"
          oninput="state.fysioCustomQty=parseInt(this.value)||0;updateSummary()">
        <span style="font-size:13px;color:var(--red);font-weight:600;" id="custom-korting-label">
          = €${state.fysioCustomQty * 40} korting
        </span>`;
      grid.appendChild(inp);
    }
  });
}

function renderAll() {
  renderBasis();
  renderOnderdelen();
  renderAddons();
  renderFysio();
  updateSummary();
}

// ── ROW FACTORIES ──────────────────────────────────────

function makeCheckRow(item, checked, onClick, isKorting = false) {
  const row = document.createElement('div');
  row.className = `item-row${checked ? ' checked' : ''}${isKorting ? ' discount-row' : ''}`;
  row.onclick = onClick;

  const priceStr = item.prijs < 0
    ? `− € ${Math.abs(item.prijs)}`
    : `€ ${item.prijs}`;

  row.innerHTML = `
    <div class="item-check"></div>
    <div class="item-info">
      <div class="item-name">${item.naam}</div>
      <div class="item-detail">${item.detail}</div>
    </div>
    <div class="item-price">${priceStr}</div>
  `;
  return row;
}

function makeQtyRow(item, qty, checked, onCheck, onDelta) {
  const row = document.createElement('div');
  row.className = `item-row${checked ? ' checked' : ''}`;

  const totalPrijs = qty * item.prijs;

  row.innerHTML = `
    <div class="item-check" id="chk-${item.id}" onclick=""></div>
    <div class="item-info">
      <div class="item-name">${item.naam}</div>
      <div class="item-detail">${item.detail} · € ${item.prijs} p/stuk</div>
    </div>
    <div class="qty-control" onclick="event.stopPropagation()">
      <button class="qty-btn" onclick="qtyDelta('${item.id}', -1)">−</button>
      <span class="qty-num">${qty}</span>
      <button class="qty-btn" onclick="qtyDelta('${item.id}', +1)">+</button>
    </div>
    <div class="item-price">€ ${totalPrijs}</div>
  `;

  row.querySelector('.item-check').addEventListener('click', (e) => {
    e.stopPropagation();
    onCheck();
  });

  row.addEventListener('click', () => {
    if (!checked) { state.onderdelen[item.id] = item.minQty; renderOnderdelen(); updateSummary(); }
  });

  return row;
}

window.qtyDelta = function(id, delta) {
  const item = ONDERDELEN.find(i => i.id === id);
  if (!item) return;
  const cur = state.onderdelen[id] || 0;
  const next = Math.max(0, Math.min(item.maxQty, cur + delta));
  if (next === 0) delete state.onderdelen[id];
  else state.onderdelen[id] = next;
  renderOnderdelen();
  updateSummary();
};

// ── SUMMARY ───────────────────────────────────────────

function updateSummary() {
  const naam = document.getElementById('clientNaam').value.trim();
  const datum = document.getElementById('clientDatum').value;
  const coach = document.getElementById('clientCoach').value;
  const start = document.getElementById('clientStart').value;

  // Client label
  const clientEl = document.getElementById('sum-client');
  if (naam) {
    let line = naam;
    if (datum) line += ` · ${formatDate(datum)}`;
    if (coach) line += ` · ${coach}`;
    clientEl.textContent = line;
  } else {
    clientEl.textContent = 'Vul klantgegevens in...';
  }

  // Items
  const lines = [];
  let subtotaal = 0;

  if (state.mode === 'pakket' && state.basis) {
    const item = BASIS.find(b => b.id === state.basis);
    if (item) {
      lines.push({ naam: item.naam, prijs: item.prijs, discount: false });
      subtotaal += item.prijs;
    }
  }

  if (state.mode === 'custom') {
    Object.entries(state.onderdelen).forEach(([id, qty]) => {
      const item = ONDERDELEN.find(i => i.id === id);
      if (item && qty > 0) {
        const total = qty * item.prijs;
        lines.push({ naam: `${qty}× ${item.naam}`, prijs: total, discount: false });
        subtotaal += total;
      }
    });
  }

  state.addons.forEach(id => {
    const item = ADDONS.find(a => a.id === id);
    if (item) {
      lines.push({ naam: item.naam, prijs: item.prijs, discount: false });
      subtotaal += item.prijs;
    }
  });

  // Korting
  let kortingBedrag = 0;
  if (state.fysio) {
    if (state.fysio === 'f_custom') {
      kortingBedrag = state.fysioCustomQty * 40;
      if (kortingBedrag > 0) lines.push({ naam: `Fysiotherapie declaratie (${state.fysioCustomQty}×)`, prijs: -kortingBedrag, discount: true });
    } else {
      const opt = FYSIO_OPTS.find(f => f.id === state.fysio);
      if (opt) {
        kortingBedrag = opt.korting;
        lines.push({ naam: opt.naam, prijs: -kortingBedrag, discount: true });
      }
    }
  }

  const totaal = Math.max(0, subtotaal - kortingBedrag);

  // Render items
  const itemsEl = document.getElementById('sum-items');
  itemsEl.innerHTML = '';

  if (lines.length === 0) {
    itemsEl.innerHTML = '<div class="summary-empty">Selecteer onderdelen om te beginnen</div>';
  } else {
    lines.forEach(l => {
      const div = document.createElement('div');
      div.className = `summary-item${l.discount ? ' discount' : ''}`;
      div.innerHTML = `
        <span class="summary-item-name">${l.naam}</span>
        <span class="summary-item-price">${l.prijs < 0 ? '− € ' + Math.abs(l.prijs) : '€ ' + l.prijs}</span>
      `;
      itemsEl.appendChild(div);
    });

    if (kortingBedrag > 0) {
      const sub = document.createElement('div');
      sub.className = 'summary-item';
      sub.innerHTML = `<span class="summary-item-name" style="color:var(--ink-muted)">Subtotaal</span><span class="summary-item-price" style="color:#A09890">€ ${subtotaal}</span>`;
      itemsEl.insertBefore(sub, itemsEl.lastChild);
    }
  }

  // Totaal
  document.getElementById('sum-totaal').textContent = `€ ${totaal.toLocaleString('nl-NL')}`;

  const kortingNote = document.getElementById('sum-korting');
  if (kortingBedrag > 0) {
    kortingNote.textContent = `Incl. € ${kortingBedrag} fysiotherapie korting`;
    kortingNote.style.display = 'block';
  } else {
    kortingNote.style.display = 'none';
  }

  // Termijnen
  const termEl = document.getElementById('sum-termijnen');
  const termRows = document.getElementById('sum-term-rows');
  if (totaal > 0) {
    termEl.style.display = 'block';
    termRows.innerHTML = `
      <div class="summary-term-row"><span>Eenmalig</span><strong>€ ${totaal.toLocaleString('nl-NL')}</strong></div>
      ${totaal >= 500 ? `<div class="summary-term-row"><span>2 termijnen</span><strong>2 × € ${Math.round(totaal/2).toLocaleString('nl-NL')}</strong></div>` : ''}
      ${totaal >= 900 ? `<div class="summary-term-row"><span>3 termijnen</span><strong>3 × € ${Math.round(totaal/3).toLocaleString('nl-NL')}</strong></div>` : ''}
    `;
  } else {
    termEl.style.display = 'none';
  }
}

function formatDate(d) {
  if (!d) return '';
  const [y, m, day] = d.split('-');
  return `${day}-${m}-${y}`;
}

// ── PDF GENERATIE ─────────────────────────────────────

async function generatePDF() {
  const { jsPDF } = window.jspdf;
  const doc = new jsPDF({ orientation: 'portrait', unit: 'mm', format: 'a4' });

  const naam = document.getElementById('clientNaam').value.trim() || 'Klant';
  const datum = document.getElementById('clientDatum').value;
  const coach = document.getElementById('clientCoach').value;
  const start = document.getElementById('clientStart').value;

  const W = 210, H = 297;
  const ml = 20, mr = 20, mt = 0;
  const cw = W - ml - mr;

  // ── Donkere header ──
  doc.setFillColor(28, 26, 23);
  doc.rect(0, 0, W, 42, 'F');

  doc.setFont('helvetica', 'bold');
  doc.setFontSize(8);
  doc.setTextColor(122, 184, 154);
  doc.text('EXCLUFIT · FYZIO TOTAAL', ml, 14);

  doc.setFont('helvetica', 'bold');
  doc.setFontSize(20);
  doc.setTextColor(240, 237, 232);
  doc.text('Trajectoverzicht', ml, 26);

  doc.setFont('helvetica', 'normal');
  doc.setFontSize(9);
  doc.setTextColor(138, 130, 120);
  doc.text('Persoonlijke begeleiding op maat · Fyzio Totaal Wierden', ml, 34);

  // ── Klantinfo blok ──
  let y = 52;
  doc.setFillColor(245, 240, 232);
  doc.roundedRect(ml, y, cw, 28, 3, 3, 'F');

  doc.setFont('helvetica', 'bold');
  doc.setFontSize(7);
  doc.setTextColor(92, 140, 107);
  doc.text('KLANTGEGEVENS', ml + 6, y + 7);

  doc.setFont('helvetica', 'bold');
  doc.setFontSize(12);
  doc.setTextColor(28, 26, 23);
  doc.text(naam, ml + 6, y + 15);

  doc.setFont('helvetica', 'normal');
  doc.setFontSize(9);
  doc.setTextColor(74, 70, 64);
  let infoLine = [];
  if (datum) infoLine.push(`Gespreksdatum: ${formatDate(datum)}`);
  if (coach) infoLine.push(`Begeleider: ${coach}`);
  if (start) infoLine.push(`Start traject: ${formatDate(start)}`);
  doc.text(infoLine.join('   ·   '), ml + 6, y + 22);

  y += 36;

  // ── Samenstelling ──
  doc.setFont('helvetica', 'bold');
  doc.setFontSize(7);
  doc.setTextColor(92, 140, 107);
  doc.text('SAMENSTELLING TRAJECT', ml, y);
  y += 6;

  // Collect lines
  const lines = [];
  let subtotaal = 0;

  if (state.mode === 'pakket' && state.basis) {
    const item = BASIS.find(b => b.id === state.basis);
    if (item) { lines.push({ naam: item.naam, detail: item.detail, prijs: item.prijs, discount: false }); subtotaal += item.prijs; }
  }

  if (state.mode === 'custom') {
    Object.entries(state.onderdelen).forEach(([id, qty]) => {
      const item = ONDERDELEN.find(i => i.id === id);
      if (item && qty > 0) {
        const total = qty * item.prijs;
        lines.push({ naam: `${qty}× ${item.naam}`, detail: item.detail, prijs: total, discount: false });
        subtotaal += total;
      }
    });
  }

  state.addons.forEach(id => {
    const item = ADDONS.find(a => a.id === id);
    if (item) { lines.push({ naam: item.naam, detail: item.detail, prijs: item.prijs, discount: false }); subtotaal += item.prijs; }
  });

  let kortingBedrag = 0;
  let kortingLijn = null;
  if (state.fysio) {
    if (state.fysio === 'f_custom') {
      kortingBedrag = state.fysioCustomQty * 40;
      if (kortingBedrag > 0) kortingLijn = { naam: `Fysiotherapie (${state.fysioCustomQty} zittingen)`, detail: `${state.fysioCustomQty} × €40 korting`, prijs: -kortingBedrag };
    } else {
      const opt = FYSIO_OPTS.find(f => f.id === state.fysio);
      if (opt) { kortingBedrag = opt.korting; kortingLijn = { naam: opt.naam, detail: opt.detail, prijs: -kortingBedrag }; }
    }
  }

  const totaal = Math.max(0, subtotaal - kortingBedrag);

  // Draw items
  lines.forEach((l, i) => {
    const fill = i % 2 === 0;
    if (fill) {
      doc.setFillColor(250, 248, 244);
      doc.rect(ml, y, cw, 14, 'F');
    }

    doc.setFont('helvetica', 'bold');
    doc.setFontSize(10);
    doc.setTextColor(28, 26, 23);
    doc.text(l.naam, ml + 5, y + 6);

    doc.setFont('helvetica', 'normal');
    doc.setFontSize(8);
    doc.setTextColor(138, 130, 120);
    doc.text(l.detail, ml + 5, y + 11);

    doc.setFont('helvetica', 'bold');
    doc.setFontSize(10);
    doc.setTextColor(28, 26, 23);
    doc.text(`€ ${l.prijs.toLocaleString('nl-NL')}`, W - mr - 5, y + 8, { align: 'right' });

    y += 14;
  });

  // Subtotaal als er korting is
  if (kortingLijn) {
    y += 2;
    doc.setDrawColor(220, 212, 200);
    doc.line(ml, y, W - mr, y);
    y += 6;

    doc.setFont('helvetica', 'normal');
    doc.setFontSize(9);
    doc.setTextColor(138, 130, 120);
    doc.text('Subtotaal', ml + 5, y);
    doc.setFont('helvetica', 'bold');
    doc.text(`€ ${subtotaal.toLocaleString('nl-NL')}`, W - mr - 5, y, { align: 'right' });
    y += 8;

    // Korting
    doc.setFillColor(254, 243, 226);
    doc.rect(ml, y, cw, 14, 'F');
    doc.setFont('helvetica', 'bold');
    doc.setFontSize(10);
    doc.setTextColor(192, 72, 60);
    doc.text(kortingLijn.naam, ml + 5, y + 6);
    doc.setFont('helvetica', 'normal');
    doc.setFontSize(8);
    doc.setTextColor(196, 137, 58);
    doc.text(kortingLijn.detail, ml + 5, y + 11);
    doc.setFont('helvetica', 'bold');
    doc.setFontSize(10);
    doc.setTextColor(192, 72, 60);
    doc.text(`− € ${kortingBedrag}`, W - mr - 5, y + 8, { align: 'right' });
    y += 18;
  }

  // ── Totaal blok ──
  y += 4;
  doc.setFillColor(28, 26, 23);
  doc.roundedRect(ml, y, cw, 28, 3, 3, 'F');

  doc.setFont('helvetica', 'bold');
  doc.setFontSize(8);
  doc.setTextColor(122, 184, 154);
  doc.text('TOTALE INVESTERING', ml + 6, y + 8);

  doc.setFont('helvetica', 'bold');
  doc.setFontSize(22);
  doc.setTextColor(122, 184, 154);
  doc.text(`€ ${totaal.toLocaleString('nl-NL')}`, ml + 6, y + 21);

  if (kortingBedrag > 0) {
    doc.setFont('helvetica', 'normal');
    doc.setFontSize(8);
    doc.setTextColor(244, 132, 108);
    doc.text(`Inclusief € ${kortingBedrag} fysiotherapie korting`, W - mr - 6, y + 21, { align: 'right' });
  }

  y += 36;

  // ── Betalingsopties ──
  if (totaal > 0) {
    doc.setFont('helvetica', 'bold');
    doc.setFontSize(7);
    doc.setTextColor(92, 140, 107);
    doc.text('BETALINGSOPTIES', ml, y);
    y += 6;

    doc.setFillColor(234, 241, 236);
    doc.roundedRect(ml, y, cw, totaal >= 900 ? 26 : 18, 3, 3, 'F');

    doc.setFont('helvetica', 'bold');
    doc.setFontSize(9);
    doc.setTextColor(28, 26, 23);
    let py = y + 8;
    doc.text('Eenmalig', ml + 6, py);
    doc.text(`€ ${totaal.toLocaleString('nl-NL')}`, W - mr - 6, py, { align: 'right' });

    if (totaal >= 500) {
      py += 8;
      doc.setFont('helvetica', 'normal');
      doc.text('2 termijnen', ml + 6, py);
      doc.setFont('helvetica', 'bold');
      doc.text(`2 × € ${Math.round(totaal/2).toLocaleString('nl-NL')}`, W - mr - 6, py, { align: 'right' });
    }
    if (totaal >= 900) {
      py += 8;
      doc.setFont('helvetica', 'normal');
      doc.text('3 termijnen', ml + 6, py);
      doc.setFont('helvetica', 'bold');
      doc.text(`3 × € ${Math.round(totaal/3).toLocaleString('nl-NL')}`, W - mr - 6, py, { align: 'right' });
    }

    y += totaal >= 900 ? 34 : 26;
  }

  // ── Footer ──
  doc.setFillColor(245, 240, 232);
  doc.rect(0, H - 18, W, 18, 'F');
  doc.setFont('helvetica', 'normal');
  doc.setFontSize(8);
  doc.setTextColor(138, 130, 120);
  doc.text('Exclufit · Fyzio Totaal · Wierden · Persoonlijke begeleiding op maat', W / 2, H - 9, { align: 'center' });

  // Save
  const filename = naam ? `Exclufit-${naam.replace(/\s+/g,'-')}.pdf` : 'Exclufit-traject.pdf';
  doc.save(filename);
}

// ── INIT ──────────────────────────────────────────────
document.getElementById('clientDatum').valueAsDate = new Date();
renderAll();
</script>
</body>
</html>
