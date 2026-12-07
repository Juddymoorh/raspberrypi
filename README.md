<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Raspberry — Professional Solar Load Audit Tool</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>

  <style>
    :root {
      --primary: #e11d48; /* Raspberry theme color */
      --primary-hover: #be123c;
      --bg: #f8fafc;
      --surface: #ffffff;
      --text: #0f172a;
      --text-muted: #64748b;
      --border: #e2e8f0;
      --accent: #0ea5e9;
      --success: #10b981;
      --radius: 8px;
    }

    /* Dark Mode Variable Overrides */
    [data-theme="dark"] {
      --bg: #0f172a;
      --surface: #1e293b;
      --text: #f8fafc;
      --text-muted: #94a3b8;
      --border: #334155;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Inter', sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.5;
      padding: 20px;
      transition: background-color 0.2s, color 0.2s;
    }

    header {
      max-width: 1400px;
      margin: 0 auto 24px auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: var(--surface);
      padding: 16px 24px;
      border-radius: var(--radius);
      border: 1px solid var(--border);
    }

    .logo-container {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .logo-icon {
      width: 32px;
      height: 32px;
      background: var(--primary);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      font-weight: bold;
    }

    .logo-text {
      font-size: 20px;
      font-weight: 700;
      letter-spacing: -0.5px;
    }

    .badge {
      font-size: 12px;
      background: var(--border);
      padding: 4px 10px;
      border-radius: 99px;
      font-weight: 500;
      color: var(--text-muted);
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    #printWrapper {
      max-width: 1400px;
      margin: 0 auto;
      width: 100%;
      background-color: transparent;
      padding: 4px;
    }

    .container {
      display: grid;
      grid-template-columns: 1fr 380px;
      gap: 24px;
      width: 100%;
    }

    @media (max-width: 1150px) {
      .container {
        grid-template-columns: 1fr;
      }
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 24px;
    }

    .card-title {
      font-size: 18px;
      font-weight: 600;
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .table-wrapper {
      overflow-x: auto;
      width: 100%;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
      margin-bottom: 16px;
    }

    th {
      background: #f1f5f9;
      padding: 10px 12px;
      font-size: 13px;
      font-weight: 600;
      color: var(--text-muted);
      border-bottom: 1px solid var(--border);
      white-space: nowrap;
    }
    
    [data-theme="dark"] th {
      background: #1e293b;
    }

    td {
      padding: 8px 6px;
      border-bottom: 1px solid var(--border);
      vertical-align: middle;
    }

    input, select {
      width: 100%;
      padding: 8px 8px;
      border: 1px solid var(--border);
      border-radius: 6px;
      font-family: inherit;
      font-size: 13px;
      outline: none;
      transition: border 0.1s, background-color 0.1s, color 0.1s;
      background-color: transparent;
      color: var(--text);
    }

    input:focus, select:focus {
      border-color: var(--primary);
    }

    input[readonly] {
      background: rgba(0, 0, 0, 0.03);
      color: var(--text-muted);
      border-style: dashed;
      cursor: not-allowed;
    }
    [data-theme="dark"] input[readonly] {
      background: rgba(255, 255, 255, 0.03);
    }

    .btn {
      padding: 8px 16px;
      border-radius: 6px;
      border: none;
      font-family: inherit;
      font-size: 14px;
      font-weight: 500;
      cursor: pointer;
      transition: background 0.1s;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .btn-primary {
      background: var(--primary);
      color: white;
    }

    .btn-primary:hover {
      background: var(--primary-hover);
    }

    .btn-secondary {
      background: #f1f5f9;
      color: #0f172a;
    }

    .btn-secondary:hover {
      background: #e2e8f0;
    }
    
    [data-theme="dark"] .btn-secondary {
      background: #334155;
      color: #f8fafc;
    }
    [data-theme="dark"] .btn-secondary:hover {
      background: #475569;
    }

    .btn-danger {
      background: #fee2e2;
      color: #ef4444;
      padding: 6px 10px;
    }

    .btn-danger:hover {
      background: #fca5a5;
    }

    .param-group {
      margin-bottom: 16px;
    }

    .param-group label {
      display: block;
      font-size: 13px;
      font-weight: 500;
      margin-bottom: 6px;
      color: var(--text);
    }

    .results-card {
      background: #0f172a;
      color: white;
      border: none;
    }
    
    [data-theme="dark"] .results-card {
      background: #1e293b;
      border: 1px solid var(--border);
    }

    .metric-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 16px;
      margin-bottom: 24px;
    }

    .metric-box {
      background: rgba(255, 255, 255, 0.05);
      padding: 16px;
      border-radius: 6px;
      border-left: 3px solid var(--primary);
    }

    .metric-label {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: #94a3b8;
      margin-bottom: 4px;
    }

    .metric-value {
      font-size: 20px;
      font-weight: 700;
    }

    .recommendation-title {
      font-size: 14px;
      font-weight: 600;
      color: #cbd5e1;
      margin-bottom: 12px;
      border-top: 1px solid rgba(255,255,255,0.1);
      padding-top: 16px;
    }

    .rec-item {
      display: flex;
      justify-content: space-between;
      font-size: 14px;
      padding: 8px 0;
      border-bottom: 1px solid rgba(255,255,255,0.05);
    }

    .rec-item span:first-child {
      color: #94a3b8;
    }

    .rec-item span:last-child {
      font-weight: 600;
      color: var(--accent);
    }

    .rec-item.highlight span:last-child {
      color: var(--success);
    }

    .render-pdf-capture {
      width: 1350px !important;
      max-width: 1350px !important;
      grid-template-columns: 1fr 380px !important;
      gap: 20px !important;
    }

    .page-footer {
      max-width: 1400px;
      margin: 20px auto 0;
      text-align: center;
      color: var(--text-muted);
      font-size: 14px;
      padding: 12px 0;
    }
  </style>
</head>
<body data-theme="light">

  <datalist id="appliancesList">
    <option value="Incandescent Lamp">
    <option value="LED Lamp">
    <option value="Refrigerator">
    <option value="Air Conditioner">
    <option value="Washing Machine">
    <option value="Electric Kettle">
    <option value="Microwave Oven">
    <option value="Electric Cooker">
    <option value="Pressing Iron">
    <option value="Blender">
    <option value="Water Pump">
    <option value="Television">
    <option value="Computer/PC">
    <option value="Ceiling Fan">
    <option value="Standing/Table Fan">
  </datalist>

  <header>
    <div class="logo-container">
      <div class="logo-icon">R</div>
      <div class="logo-text">Raspberry</div>
    </div>
    <div class="header-actions">
      <button class="btn btn-secondary" id="themeToggle" onclick="toggleTheme()">🌙 Dark Mode</button>
      <button class="btn btn-secondary" onclick="window.open('main page.html?new=1', '_blank')">➕ New Page</button>
      <button class="btn btn-secondary" onclick="window.location.href='logs.html'">🗂️ View Logs</button>
      <button class="btn btn-primary" onclick="exportToPDF()">📥 Download PDF</button>
      <div class="badge">Solar Load Auditor v2.5</div>
    </div>
  </header>

  <div id="printWrapper">
    <div id="pdfContent" class="container">
      
      <div class="card">
        <div class="card-title">
          <span>Appliance Load Profile</span>
          <button class="btn btn-secondary" id="addBtnRow" onclick="addRow()">+ Add Row</button>
        </div>

        <div class="param-group" style="margin-bottom: 20px; max-width: 400px;">
          <label for="siteName" style="font-weight: 600; font-size: 14px;">Project / Site Name</label>
          <input type="text" id="siteName" placeholder="e.g. Apex Innovation Lab / Residence 4B" style="font-size: 15px; border-width: 2px;">
        </div>

        <div class="table-wrapper">
          <table>
            <thead>
              <tr>
                <th style="width: 18%;">Appliance Name</th>
                <th style="width: 6%;">Qty</th>
                <th style="width: 10%;">Power (W)</th>
                <th style="width: 11%;">Actual Power</th>
                <th style="width: 11%;">Morning (Hrs)</th>
                <th style="width: 11%;">Actual Morning</th>
                <th style="width: 10%;">Night (Hrs)</th>
                <th style="width: 11%;">Actual Night</th>
                <th style="width: 8%;">Load factor</th>
                <th style="width: 4%;" class="action-column-head"></th>
              </tr>
            </thead>
            <tbody id="loadTableBody">
              </tbody>
          </table>
        </div>
      </div>

      <div id="sidebarSettings" style="display: flex; flex-direction: column; gap: 24px;">
        
        <div class="card">
          <div class="card-title">System Settings</div>
          
          <div class="param-group">
            <label for="sunHours">Peak Sun Hours (per day)</label>
            <input type="number" id="sunHours" value="4.5" step="0.1" min="1" oninput="calculateAudit()">
          </div>

          <div class="param-group">
            <label for="panelSize">Panel Size (Watts)</label>
            <input type="number" id="panelSize" value="450" step="10" min="1" oninput="calculateAudit()">
          </div>
        </div>

        <div class="card results-card">
          <div class="card-title" style="color: white;">Audit Summary</div>
          
          <div class="metric-grid">
            <div class="metric-box">
              <div class="metric-label">Total Connected Power</div>
              <div class="metric-value" id="totalWatts">0.00 kW</div>
            </div>
          </div>

          <div class="recommendation-title">Recommended Component Targets</div>
          
          <div class="rec-item">
            <span>Inverter Capacity</span>
            <span id="recInverter">0.00 kW</span>
          </div>
          <div class="rec-item">
            <span>Total Panel Array</span>
            <span id="recSolar">0 </span>
          </div>
          <div class="rec-item highlight">
            <span>Battery Size</span>
            <span id="recLithium">0.00 kWh</span>
          </div>
          
        </div>

      </div>
    </div>
  </div>

  <footer class="page-footer">Made by Raspberry</footer>

  <script>
    const applianceLoadFactors = {
      "incandescent lamp": 1.00,
      "led lamp": 1.00,
      "refrigerator": 0.50,
      "air conditioner": 0.50,
      "washing machine": 1.00,
      "electric kettle": 1.00,
      "microwave oven": 1.00,
      "electric cooker": 1.00,
      "pressing iron": 1.00,
      "blender": 1.00,
      "water pump": 0.85,
      "television": 1.00,
      "computer/pc": 0.30,
      "ceiling fan": 1.00,
      "standing/table fan": 1.00
    };

    const initialLoads = [
      { name: 'LED Lamp', qty: 6, watts: 12, morningHrs: 2, nightHrs: 4, factor: 1.00 },
      { name: 'Refrigerator', qty: 1, watts: 150, morningHrs: 5, nightHrs: 12, factor: 0.50 },
      { name: 'Computer/PC', qty: 2, watts: 100, morningHrs: 3, nightHrs: 2, factor: 0.30 },
      { name: 'Water Pump', qty: 1, watts: 750, morningHrs: 0.5, nightHrs: 0, factor: 0.85 }
    ];

    const STORAGE_KEY = 'raspberrySolarAuditState';
    const HISTORY_KEY = 'raspberrySolarAuditHistory';

    function init() {
      const tbody = document.getElementById('loadTableBody');
      tbody.innerHTML = '';

      const urlParams = new URLSearchParams(window.location.search);
      const startFresh = urlParams.get('new') === '1';
      const savedState = startFresh ? null : loadState();
      const savedRows = savedState?.rows || [];

      if (savedRows.length > 0) {
        savedRows.forEach(load => addRow(load.name, load.qty, load.watts, load.morningHrs, load.nightHrs, load.factor));
      } else {
        initialLoads.forEach(load => addRow(load.name, load.qty, load.watts, load.morningHrs, load.nightHrs, load.factor));
      }

      const siteNameInput = document.getElementById('siteName');
      const sunHoursInput = document.getElementById('sunHours');
      const panelSizeInput = document.getElementById('panelSize');

      if (siteNameInput) siteNameInput.value = savedState?.siteName || '';
      if (sunHoursInput) sunHoursInput.value = savedState?.sunHours || 4.5;
      if (panelSizeInput) panelSizeInput.value = savedState?.panelSize || 450;

      if (savedState?.theme === 'dark') {
        document.body.setAttribute('data-theme', 'dark');
        const btn = document.getElementById('themeToggle');
        if (btn) btn.innerText = '☀️ Light Mode';
      } else {
        document.body.setAttribute('data-theme', 'light');
        const btn = document.getElementById('themeToggle');
        if (btn) btn.innerText = '🌙 Dark Mode';
      }

      calculateAudit();
      window.addEventListener('beforeunload', saveState);
    }

    function saveState() {
      try {
        const state = {
          id: Date.now().toString(),
          savedAt: new Date().toISOString(),
          theme: document.body.getAttribute('data-theme') || 'light',
          siteName: document.getElementById('siteName')?.value || '',
          sunHours: document.getElementById('sunHours')?.value || '',
          panelSize: document.getElementById('panelSize')?.value || '',
          rows: Array.from(document.querySelectorAll('#loadTableBody tr')).map(row => {
            const inputs = row.querySelectorAll('input');
            return {
              name: inputs[0]?.value || '',
              qty: inputs[1]?.value || '',
              watts: inputs[2]?.value || '',
              morningHrs: inputs[4]?.value || '',
              nightHrs: inputs[6]?.value || '',
              factor: inputs[8]?.value || ''
            };
          })
        };
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));

        const history = loadHistory();
        const updatedHistory = [state, ...history.filter(entry => entry.id !== state.id)].slice(0, 20);
        localStorage.setItem(HISTORY_KEY, JSON.stringify(updatedHistory));
      } catch (error) {
        console.warn('Could not save audit state:', error);
      }
    }

    function loadState() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        return saved ? JSON.parse(saved) : null;
      } catch (error) {
        console.warn('Could not load saved audit state:', error);
        return null;
      }
    }

    function loadHistory() {
      try {
        const saved = localStorage.getItem(HISTORY_KEY);
        return saved ? JSON.parse(saved) : [];
      } catch (error) {
        console.warn('Could not load audit history:', error);
        return [];
      }
    }

    function addRow(name = '', qty = 1, watts = '', morningHrs = '', nightHrs = '', factor = '') {
      const tbody = document.getElementById('loadTableBody');
      const tr = document.createElement('tr');
      
      tr.innerHTML = `
        <td><input type="text" list="appliancesList" placeholder="Type..." value="${name}" oninput="handleNameInput(this)"></td>
        <td><input type="number" min="1" value="${qty}" oninput="calculateAudit()" style="padding: 8px 4px;"></td>
        <td><input type="number" min="0" placeholder="W" value="${watts}" oninput="calculateAudit()"></td>
        <td><input type="text" placeholder="0.00" readonly></td>
        <td><input type="number" min="0" max="24" step="0.5" placeholder="Hrs" value="${morningHrs}" oninput="calculateAudit()"></td>
        <td><input type="text" placeholder="0.00" readonly></td>
        <td><input type="number" min="0" max="24" step="0.5" placeholder="Hrs" value="${nightHrs}" oninput="calculateAudit()"></td>
        <td><input type="text" placeholder="0.00" readonly></td>
        <td><input type="number" min="0" max="1" step="0.01" placeholder="Factor" value="${factor}" oninput="calculateAudit()"></td>
        <td style="text-align: center;" class="action-cell">
          <button class="btn btn-danger" onclick="deleteRow(this)">×</button>
        </td>
      `;
      tbody.appendChild(tr);
      calculateAudit();
    }

    function handleNameInput(inputElement) {
      const fullName = inputElement.value.trim();
      const nameValue = fullName.toLowerCase();
      const row = inputElement.closest('tr');
      const factorInput = row.querySelectorAll('input')[8];
      const powerInput = row.querySelectorAll('input')[2];

      const hpMatch = fullName.match(/\((\d+(?:\.\d+)?)\s*hp\)/i);
      if (hpMatch) {
        const hp = parseFloat(hpMatch[1]);
        const watts = hp * 745;
        powerInput.value = watts.toFixed(0);
      }

      if (applianceLoadFactors.hasOwnProperty(nameValue)) {
        factorInput.value = applianceLoadFactors[nameValue].toFixed(2);
      }
      calculateAudit();
    }

    function deleteRow(button) {
      button.closest('tr').remove();
      calculateAudit();
    }

    function calculateAudit() {
      const rows = document.querySelectorAll('#loadTableBody tr');
      
      let summationActualPower = 0;
      let summationActualMorning = 0;
      let summationActualNight = 0;

      rows.forEach(row => {
        const inputs = row.querySelectorAll('input');
        
        const qty = parseFloat(inputs[1].value) || 0;
        const watts = parseFloat(inputs[2].value) || 0;
        const morningHrs = parseFloat(inputs[4].value) || 0;
        const nightHrs = parseFloat(inputs[6].value) || 0;
        const loadFactor = parseFloat(inputs[8].value) || 0;

        // Formula 1: Actual power = Qty * power ÷ 1000
        const actualPower = (qty * watts) / 1000;
        inputs[3].value = actualPower.toFixed(3) + " kW";

        // Formula 2: Actual morning = actual power * load factor * morning
        const actualMorning = actualPower * loadFactor * morningHrs;
        inputs[5].value = actualMorning.toFixed(3) + " kWh";

        // Formula 3: Actual night = actual power * load factor * night
        const actualNight = actualPower * loadFactor * nightHrs;
        inputs[7].value = actualNight.toFixed(3) + " kWh";

        summationActualPower += actualPower;
        summationActualMorning += actualMorning;
        summationActualNight += actualNight;
      });

      const sunHours = parseFloat(document.getElementById('sunHours').value) || 4.5;
      const panelSizeW = parseFloat(document.getElementById('panelSize').value) || 450;

      // UPDATED Formula 4: Total connected power = summation of actual power
      const totalConnectedPower = summationActualPower;

      // Formula 5: Inverter capacity = total connected power + 20% of the total connected power
      const inverterCapacity = totalConnectedPower + (0.20 * totalConnectedPower);

      // Formula 6: Total panel array = (Actual morning + actual night) ÷ peak sun hour ÷ panel size * 1000
      let totalPanelArrayW = 0;
      if (sunHours > 0 && panelSizeW > 0) {
        totalPanelArrayW = Math.ceil(((summationActualMorning + summationActualNight) / sunHours / panelSizeW) * 1000);
      }

      // Formula 7: Battery size = summation of actual night + 20% of summation of actual night
      const batterySizeKwh = summationActualNight + (0.20 * summationActualNight);

      // Render metrics data seamlessly onto interface components
      document.getElementById('totalWatts').innerText = `${totalConnectedPower.toFixed(2)} kW`;
      document.getElementById('recInverter').innerText = `${inverterCapacity.toFixed(2)} kW`;
      document.getElementById('recSolar').innerText = `${totalPanelArrayW} panels`;
      document.getElementById('recLithium').innerText = `${batterySizeKwh.toFixed(2)} kWh`;
      saveState();
    }

    function toggleTheme() {
      const body = document.body;
      const btn = document.getElementById('themeToggle');
      if (body.getAttribute('data-theme') === 'light') {
        body.setAttribute('data-theme', 'dark');
        btn.innerText = '☀️ Light Mode';
      } else {
        body.setAttribute('data-theme', 'light');
        btn.innerText = '🌙 Dark Mode';
      }
      saveState();
    }

    function exportToPDF() {
      const container = document.getElementById('pdfContent');
      const siteNameInput = document.getElementById('siteName').value.trim();
      const filenameStr = siteNameInput ? `Solar_Audit_${siteNameInput.replace(/\s+/g, '_')}.pdf` : 'Solar_Load_Audit_Report.pdf';
      
      document.getElementById('addBtnRow').style.display = 'none';
      document.querySelector('.action-column-head').style.display = 'none';
      document.querySelectorAll('.action-cell').forEach(cell => cell.style.display = 'none');

      container.classList.add('render-pdf-capture');

      const opt = {
        margin:       [10, 10, 10, 10],
        filename:     filenameStr,
        image:        { type: 'jpeg', quality: 0.98 },
        html2canvas:  { 
          scale: 2, 
          useCORS: true, 
          logging: false,
          letterRendering: true
        },
        jsPDF:        { unit: 'mm', format: 'a3', orientation: 'landscape' }
      };

      html2pdf().set(opt).from(container).save().then(() => {
        document.getElementById('addBtnRow').style.display = 'inline-flex';
        document.querySelector('.action-column-head').style.display = 'table-cell';
        document.querySelectorAll('.action-cell').forEach(cell => cell.style.display = 'table-cell');
        container.classList.remove('render-pdf-capture');
      }).catch(err => {
        console.error("PDF execution exception log: ", err);
        document.getElementById('addBtnRow').style.display = 'inline-flex';
        document.querySelector('.action-column-head').style.display = 'table-cell';
        document.querySelectorAll('.action-cell').forEach(cell => cell.style.display = 'table-cell');
        container.classList.remove('render-pdf-capture');
      });
    }

    window.onload = init;
  </script>
</body>
</html>
