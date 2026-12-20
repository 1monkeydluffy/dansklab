<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dansk Lab — тренажёр датского</title>
  <style>
    :root {
      --bg: #f6f7f9;
      --surface: #ffffff;
      --surface-alt: #eef1f5;
      --text: #1a1f2c;
      --muted: #64748b;
      --border: #e2e8f0;
      --accent: #c8102e;
      --accent-hover: #a50d26;
      --accent-soft: #fdecef;
      --ok: #15803d;
      --ok-soft: #dcfce7;
      --warn: #b45309;
      --warn-soft: #fef3c7;
      --ai: #4f46e5;
      --ai-soft: #eef2ff;
      --shadow: 0 8px 24px rgba(15, 23, 42, 0.06);
      --radius: 16px;
    }

    [data-theme="dark"] {
      --bg: #0f131a;
      --surface: #171d27;
      --surface-alt: #202836;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --border: #2a3444;
      --accent: #e11d48;
      --accent-hover: #f43f5e;
      --accent-soft: #3a1620;
      --ok: #4ade80;
      --ok-soft: #143222;
      --warn: #fbbf24;
      --warn-soft: #382a10;
      --ai: #818cf8;
      --ai-soft: #1e1b4b;
      --shadow: 0 10px 28px rgba(0, 0, 0, 0.35);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      min-height: 100vh;
      padding: 16px;
    }

    .app {
      max-width: 720px;
      margin: 0 auto;
    }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 18px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .flag {
      width: 28px;
      height: 20px;
      border-radius: 4px;
      background: #c8102e;
      position: relative;
      flex-shrink: 0;
    }
    .flag::before, .flag::after {
      content: "";
      position: absolute;
      background: #fff;
    }
    .flag::before { left: 8px; top: 0; width: 4px; height: 100%; }
    .flag::after { top: 8px; left: 0; height: 4px; width: 100%; }

    .brand h1 { font-size: 1.25rem; font-weight: 700; letter-spacing: -0.02em; }
    .brand small { display: block; color: var(--muted); font-size: 0.78rem; }

    .header-actions {
      display: flex;
      gap: 8px;
    }

    button {
      font: inherit;
      cursor: pointer;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      border-radius: 10px;
      padding: 8px 12px;
      transition: 0.15s ease;
    }
    button:hover { background: var(--surface-alt); }
    button:disabled { opacity: 0.55; cursor: not-allowed; }

    .btn-primary {
      background: var(--accent);
      color: #fff;
      border-color: var(--accent);
      font-weight: 600;
    }
    .btn-primary:hover { background: var(--accent-hover); }

    .btn-ai {
      background: var(--ai-soft);
      color: var(--ai);
      border-color: color-mix(in srgb, var(--ai) 35%, transparent);
      font-weight: 600;
    }
    .btn-ai:hover { background: color-mix(in srgb, var(--ai) 18%, transparent); }

    .btn-icon {
      padding: 8px 10px;
      font-size: 1rem;
    }

    nav.tabs {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
      background: var(--surface-alt);
      padding: 4px;
      border-radius: 12px;
      margin-bottom: 18px;
    }

    nav.tabs button {
      border: none;
      background: transparent;
      color: var(--muted);
      font-weight: 600;
      padding: 10px;
      border-radius: 9px;
    }
    nav.tabs button.active {
      background: var(--surface);
      color: var(--text);
      box-shadow: 0 2px 8px rgba(0,0,0,0.06);
    }

    .panel { display: none; }
    .panel.active { display: block; }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 22px;
      box-shadow: var(--shadow);
      margin-bottom: 14px;
    }

    .meta-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 14px;
      flex-wrap: wrap;
    }

    .badge {
      display: inline-block;
      padding: 3px 10px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 600;
      background: var(--accent-soft);
      color: var(--accent);
    }
    .badge-muted {
      background: var(--surface-alt);
      color: var(--muted);
    }

    .word-main {
      font-size: 1.7rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      margin-bottom: 6px;
    }

    .word-sub {
      color: var(--muted);
      font-size: 0.95rem;
      margin-bottom: 14px;
    }

    .audio-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 14px;
    }

    .answer-box {
      margin-top: 14px;
      padding-top: 14px;
      border-top: 1px dashed var(--border);
    }

    .translation {
      font-size: 1.2rem;
      font-weight: 600;
      margin-bottom: 8px;
    }

    .example {
      background: var(--surface-alt);
      border-radius: 10px;
      padding: 10px 12px;
      font-size: 0.92rem;
      margin-top: 8px;
    }

    .ai-box {
      margin-top: 12px;
      background: var(--ai-soft);
      border: 1px solid color-mix(in srgb, var(--ai) 25%, transparent);
      border-radius: 12px;
      padding: 12px;
      font-size: 0.9rem;
      white-space: pre-wrap;
    }

    .rating-row {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-top: 16px;
    }

    .rate-bad { background: var(--accent-soft); color: var(--accent); border-color: transparent; font-weight: 600; }
    .rate-mid { background: var(--warn-soft); color: var(--warn); border-color: transparent; font-weight: 600; }
    .rate-good { background: var(--ok-soft); color: var(--ok); border-color: transparent; font-weight: 600; }

    .dk-keys {
      display: flex;
      gap: 6px;
      margin: 8px 0;
      flex-wrap: wrap;
    }
    .dk-keys button {
      font-weight: 700;
      min-width: 40px;
      padding: 6px 10px;
    }

    input[type="text"], input[type="password"], textarea, select {
      width: 100%;
      font: inherit;
      padding: 10px 12px;
      border: 1px solid var(--border);
      border-radius: 10px;
      background: var(--bg);
      color: var(--text);
      outline: none;
    }
    input:focus, textarea:focus, select:focus {
      border-color: var(--accent);
    }

    .field { margin-bottom: 12px; }
    .field label {
      display: block;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 4px;
      color: var(--muted);
    }

    .row-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }
    @media (max-width: 520px) {
      .row-2 { grid-template-columns: 1fr; }
    }

    .list-item {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 12px;
      padding: 12px 0;
      border-bottom: 1px solid var(--border);
    }
    .list-item:last-child { border-bottom: none; }

    .status {
      font-size: 0.88rem;
      margin-top: 8px;
      padding: 8px 12px;
      border-radius: 10px;
    }
    .status.ok { background: var(--ok-soft); color: var(--ok); }
    .status.err { background: var(--accent-soft); color: var(--accent); }
    .status.info { background: var(--surface-alt); color: var(--muted); }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.55);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 50;
    }
    .modal-backdrop.open { display: flex; }

    .modal {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 20px;
      width: 100%;
      max-width: 460px;
      box-shadow: var(--shadow);
    }

    .link-btn {
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font: inherit;
      font-size: 0.88rem;
      padding: 8px 12px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
    }
    .link-btn:hover { background: var(--surface-alt); }
  </style>
</head>
<body>
  <div class="app">
    <header>
      <div class="brand">
        <div class="flag" aria-hidden="true"></div>
        <div>
          <h1>Dansk Lab</h1>
          <small>Тренажёр датского · Ordnet + Gemini AI</small>
        </div>
      </div>
      <div class="header-actions">
        <button class="btn-icon" id="themeBtn" title="Сменить тему">🌓</button>
        <button class="btn-icon" id="settingsBtn" title="Настройки AI">⚙️</button>
      </div>
    </header>

    <nav class="tabs">
      <button class="active" data-tab="study">Учить</button>
      <button data-tab="write">Письмо</button>
      <button data-tab="vocab">Словарь</button>
    </nav>

    <!-- ВКЛАДКА: УЧИТЬ -->
    <section id="tab-study" class="panel active">
      <div class="card" id="studyCard"></div>
    </section>

    <!-- ВКЛАДКА: ПИСЬМО -->
    <section id="tab-write" class="panel">
      <div class="card" id="writeCard"></div>
    </section>

    <!-- ВКЛАДКА: СЛОВАРЬ -->
    <section id="tab-vocab" class="panel">
      <div class="card">
        <h2 style="font-size:1.05rem; margin-bottom:12px;">Добавить слово или фразу</h2>
        <div class="field">
          <label for="inDa">Датский (можно с артиклем en/et)</label>
          <input type="text" id="inDa" placeholder="например: et hus или hvordan går det?" />
          <div class="dk-keys">
            <button type="button" data-insert="inDa" data-char="æ">æ</button>
            <button type="button" data-insert="inDa" data-char="ø">ø</button>
            <button type="button" data-insert="inDa" data-char="å">å</button>
            <button type="button" class="btn-ai" id="aiFillBtn">✨ Заполнить с ИИ</button>
            <a class="link-btn" id="formOrdnetLink" href="https://ordnet.dk/ddo" target="_blank" rel="noopener">↗ Ordnet</a>
          </div>
        </div>

        <div class="row-2">
          <div class="field">
            <label for="inRu">Перевод</label>
            <input type="text" id="inRu" placeholder="дом / как дела?" />
          </div>
          <div class="field">
            <label for="inTag">Тег / категория</label>
            <input type="text" id="inTag" placeholder="разговор, работа, экзамен" />
          </div>
        </div>

        <div class="field">
          <label for="inForms">Род / формы (en/et, мн.ч., глагол)</label>
          <input type="text" id="inForms" placeholder="et hus, huset, huse" />
        </div>

        <div class="field">
          <label for="inExample">Пример в живой речи</label>
          <input type="text" id="inExample" placeholder="Vi bor i et lille hus tæt på vandet." />
        </div>

        <div class="field">
          <label for="inSound">Как звучит / пометка</label>
          <input type="text" id="inSound" placeholder="d часто проглатывается" />
        </div>

        <button class="btn-primary" id="addBtn" style="width:100%;">Добавить в словарь</button>
        <div id="addStatus"></div>
      </div>

      <div class="card">
        <div class="meta-row">
          <h2 style="font-size:1.05rem;">Мой словарь (<span id="vocabCount">0</span>)</h2>
          <div style="display:flex; gap:6px; flex-wrap:wrap;">
            <button id="exportBtn">↓ Экспорт JSON</button>
            <button id="importBtn">↑ Импорт</button>
            <input type="file" id="importFile" accept=".json" style="display:none;" />
          </div>
        </div>
        <div id="vocabList"></div>
      </div>
    </section>
  </div>

  <!-- МОДАЛКА НАСТРОЕК AI -->
  <div class="modal-backdrop" id="settingsModal">
    <div class="modal">
      <div class="meta-row">
        <h2 style="font-size:1.1rem;">Настройки Gemini AI</h2>
        <button id="closeSettingsBtn">✕</button>
      </div>
      <p style="font-size:0.86rem; color:var(--muted); margin-bottom:12px;">
        Ключ хранится только в твоём браузере (<code>localStorage</code>) и никуда не отправляется, кроме официального Gemini API.
      </p>
      <div class="field">
        <label for="apiKeyInput">Gemini API Key</label>
        <input type="password" id="apiKeyInput" placeholder="AIza..." />
      </div>
      <div class="field">
        <label for="modelSelect">Модель</label>
        <div style="display:flex; gap:6px;">
          <input type="text" id="modelSelect" list="modelsList" placeholder="например: gemini-flash-latest" />
          <datalist id="modelsList">
            <option value="gemini-flash-latest"></option>
            <option value="gemini-pro-latest"></option>
          </datalist>
          <button type="button" id="loadModelsBtn" title="Подгрузить доступные модели">↻</button>
        </div>
        <small id="modelsStatus" style="color:var(--muted); font-size:0.78rem;"></small>
      </div>
      <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; margin-top:14px;">
        <a class="link-btn" href="https://aistudio.google.com/apikey" target="_blank" rel="noopener">↗ Получить ключ</a>
        <button class="btn-primary" id="saveSettingsBtn">Сохранить</button>
      </div>
    </div>
  </div>

  <script>
    const DEFAULT_CARDS = [
      {
        id: "1",
        da: "Hvordan går det?",
        ru: "Как дела?",
        forms: "разговорная фраза",
        example: "Hej! Hvordan går det med dig i dag?",
        sound: "«d» в går и dig звучит очень мягко или почти не слышно",
        tag: "разговор",
        score: 0
      },
      {
        id: "2",
        da: "Det gør ikke noget",
        ru: "Ничего страшного / неважно",
        forms: "разговорная фраза",
        example: "Undskyld jeg er sen! — Det gør ikke noget.",
        sound: "произносится слитно, ближе к «де гё ик ноэд»",
        tag: "разговор",
        score: 0
      },
      {
        id: "3",
        da: "et hus",
        ru: "дом",
        forms: "et hus, huset, huse",
        example: "Vi bor i et lille hus.",
        sound: "долгий «u», чёткое «s»",
        tag: "ба
