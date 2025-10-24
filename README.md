# CMYK-Color-Separator
Separador de cores 
[index.html](https://github.com/user-attachments/files/23112083/index.html)
<!DOCTYPE html>

<html lang="pt-BR">

<head>

<meta charset="utf-8" />

<meta name="viewport" content="width=device-width,initial-scale=1" />

<title>CMYK Color Separator</title>

<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>

  :root{

    --bg:#0f1220; --card:#0f1530; --muted:#99a3c8; --accent:#4f64ff;

    --cyan:#00AEEF; --magenta:#EC008C; --yellow:#FFF200; --black:#000000;

    --glass: rgba(255,255,255,0.04);

    --success: #00c896; --warning: #ffcc00; --error: #ff6b6b;

  }

  *{box-sizing:border-box; margin:0; padding:0}

  body{

    margin:0; min-height:100vh; font-family: 'Inter', system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;

    color:#e6eef8; background: linear-gradient(180deg,#0e1224,#0b0f1b 60%);

    -webkit-font-smoothing:antialiased;

    line-height:1.5;

  }

  .wrap{max-width:1100px;margin:28px auto;padding:18px}

  

  /* Header */

  header {

    text-align:center; 

    margin-bottom:28px; 

    padding:0 10px;

    position: relative;

  }

  header h1{

    margin:0;

    font-size:28px; 

    font-weight:700; 

    background: linear-gradient(90deg, var(--cyan), var(--accent)); 

    -webkit-background-clip: text; 

    -webkit-text-fill-color: transparent;

  }

  header p{

    margin:10px 0 0;

    color:var(--muted);

    font-size:15px; 

    max-width:680px; 

    margin-left:auto; 

    margin-right:auto;

  }

  

  /* Language selector */

  .lang-selector {

    position: absolute;

    top: 0;

    right: 10px;

    display: flex;

    gap: 8px;

  }

  

  .lang-btn {

    background: rgba(79, 100, 255, 0.15);

    border: none;

    color: #99a3c8;

    border-radius: 4px;

    padding: 4px 8px;

    font-size: 12px;

    cursor: pointer;

    transition: all 0.3s ease;

  }

  

  .lang-btn.active {

    background: var(--accent);

    color: white;

  }

  

  .hero-grid {

    display: grid;

    grid-template-columns: 1fr;

    gap: 24px;

    margin-bottom: 28px;

  }

  

  @media (min-width: 768px) {

    .hero-grid {

      grid-template-columns: 1fr 1fr;

    }

  }

  /* uploader */

  .uploader{

    background:var(--card); border-radius:14px; padding:20px; border:1px solid #1d274b; 

    display:flex; flex-direction:column; gap:16px;

    height:100%;

  }

  

  .upload-header {

    display: flex;

    align-items: center;

    gap: 12px;

  }

  

  .upload-header svg {

    width: 36px;

    height: 36px;

    background: rgba(79, 100, 255, 0.1);

    border-radius: 10px;

    padding: 6px;

  }

  

  .upload-header h2 {

    font-size: 18px;

    font-weight: 600;

  }

  

  .big-actions{

    display:grid; 

    grid-template-columns: 1fr 1fr;

    gap:12px;

    margin-top: 8px;

  }

  

  .choose-btn, .photo-btn, .demo-btn{

    display:flex; flex-direction:column; align-items:center; justify-content:center; 

    gap:10px; padding:16px 12px; border-radius:12px; cursor:pointer; user-select:none;

    background:linear-gradient(180deg,#141837,#0e1430); border:1px solid rgba(255,255,255,0.04); 

    color:#fff; font-weight:600; text-align:center;

    box-shadow: 0 6px 18px rgba(10,12,30,0.45);

    transition: all 0.3s ease;

  }

  

  .choose-btn:hover, .photo-btn:hover, .demo-btn:hover {

    transform: translateY(-3px);

    box-shadow: 0 8px 25px rgba(10,12,30,0.6);

    border-color: rgba(255,255,255,0.1);

  }

  

  .choose-btn:active, .photo-btn:active, .demo-btn:active {

    transform: translateY(1px);

  }

  

  .action-icon {

    font-size: 24px;

    width: 42px;

    height: 42px;

    display: flex;

    align-items: center;

    justify-content: center;

    border-radius: 50%;

    background: rgba(79, 100, 255, 0.2);

  }

  

  .choose-btn input[type=file], .photo-input { display:none; }

  .hint{color:var(--muted); font-size:13px; margin-top:12px; text-align:center;}

  .controls{display:flex; gap:12px; flex-direction:column; margin-top:auto;}

  .control-group {

    background: var(--glass); border-radius:12px; padding:14px; border:1px solid #22283f;

  }

  

  .control-row {

    display: flex;

    align-items: center;

    gap: 12px;

    margin-bottom: 12px;

  }

  

  .control-row:last-child {

    margin-bottom: 0;

  }

  

  .control label{font-size:14px; color:var(--muted); min-width: 80px;}

  .control input[type=range]{flex:1; height:6px; -webkit-appearance: none; background: #1a244e; border-radius: 10px; outline: none;}

  .control input[type=range]::-webkit-slider-thumb {

    -webkit-appearance: none;

    width: 18px;

    height: 18px;

    border-radius: 50%;

    background: var(--accent);

    cursor: pointer;

    box-shadow: 0 2px 6px rgba(0,0,0,0.3);

  }

  

  .value-display {

    min-width: 50px;

    text-align: right;

    font-weight: 600;

    color: #fff;

  }

  

  .preview-container {

    background:var(--card); border-radius:14px; padding:0; border:1px solid #1d274b; 

    overflow: hidden;

    height: 100%;

    display: flex;

    flex-direction: column;

  }

  

  .preview-header {

    padding: 14px 16px;

    background:linear-gradient(180deg,#07102a,#091231); 

    border-bottom:1px solid #122045;

    display: flex;

    align-items: center;

    justify-content: space-between;

  }

  

  .preview-header h2 {

    font-size: 16px;

    font-weight: 600;

    display: flex;

    align-items: center;

    gap: 8px;

  }

  

  .preview-content {

    flex: 1;

    display: flex;

    align-items: center;

    justify-content: center;

    padding: 20px;

    min-height: 300px;

    position: relative;

  }

  

  #previewImage {

    max-width: 100%;

    max-height: 100%;

    border-radius: 8px;

    box-shadow: 0 8px 30px rgba(0, 0, 0, 0.25);

  }

  

  .placeholder {

    text-align: center;

    color: var(--muted);

    padding: 40px 20px;

  }

  

  .placeholder svg {

    width: 60px;

    height: 60px;

    margin-bottom: 16px;

    opacity: 0.5;

  }

  

  .placeholder p {

    font-size: 14px;

    max-width: 260px;

    margin: 0 auto;

  }

  /* grid */

  .grid{display:grid; grid-template-columns:repeat(2, minmax(0,1fr)); gap:16px; margin-top:24px}

  .card{background:#0b1228; border-radius:12px; overflow:hidden; border:1px solid #1b2546; transition: all 0.3s ease;}

  .card:hover {transform: translateY(-5px); box-shadow: 0 12px 30px rgba(0, 0, 0, 0.3); border-color: #2a3a74;}

  .card header{display:flex; align-items:center; justify-content:space-between; padding:12px 16px; background:linear-gradient(180deg,#07102a,#091231); border-bottom:1px solid #122045}

  .tag{display:flex; gap:8px; align-items:center; font-weight:700; font-size:14px;}

  .dot{width:12px;height:12px;border-radius:50%}

  canvas{display:block;width:100%; height:auto; background:#fff; transition: opacity 0.3s ease;}

  .processing canvas {opacity: 0.3;}

  .actions{display:flex; gap:8px}

  .btn{

    display: inline-flex;

    align-items: center;

    gap: 6px;

    background:linear-gradient(180deg, #1a244e, #141d3f); 

    border:1px solid rgba(255,255,255,0.06); color:#eaf0ff; 

    padding:8px 14px; border-radius:8px; cursor:pointer; font-weight:600;

    font-size: 13px;

    transition: all 0.2s ease;

  }

  .btn:hover{

    background:linear-gradient(180deg, #1f2a5a, #18224b);

    border-color: rgba(255,255,255,0.1);

    transform:translateY(-2px);

    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);

  }

  .btn:active {

    transform: translateY(0);

  }

  

  .btn-download {

    background:linear-gradient(180deg, #0a2a3a, #082230);

    border-color: rgba(0, 174, 239, 0.2);

  }

  

  .btn-download:hover {

    background:linear-gradient(180deg, #0b3143, #092939);

    border-color: rgba(0, 174, 239, 0.3);

  }

  

  .footer{margin-top:20px;color:var(--muted); font-size:13px; text-align:center; padding:0 20px;}

  /* camera modal */

  .modal{position:fixed; inset:0; display:none; align-items:center; justify-content:center; z-index:9999; background:linear-gradient(180deg, rgba(3,8,23,0.9), rgba(3,8,23,0.95));}

  .cam-box{width:92%; max-width:540px; background:#071027; border-radius:12px; padding:16px; border:1px solid #142146; box-shadow:0 20px 60px rgba(2,6,16,0.7)}

  .cam-header {display: flex; align-items: center; justify-content: space-between; margin-bottom: 14px;}

  .cam-header h2 {font-size: 18px; font-weight: 600;}

  video{width:100%; height:auto; border-radius:8px; background:#000; display: block;}

  .cam-actions{display:flex; gap:12px; margin-top:16px; justify-content:center}

  .btn-capture {

    width: 60px;

    height: 60px;

    border-radius: 50%;

    background: #fff;

    border: none;

    display: flex;

    align-items: center;

    justify-content: center;

    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.4);

    cursor: pointer;

  }

  .btn-capture svg {

    width: 28px;

    height: 28px;

  }

  /* processing overlay */

  .processing-overlay {

    position: absolute;

    top: 0;

    left: 0;

    width: 100%;

    height: 100%;

    background: rgba(11, 18, 40, 0.8);

    display: flex;

    flex-direction: column;

    align-items: center;

    justify-content: center;

    color: #fff;

    z-index: 10;

    opacity: 0;

    pointer-events: none;

    transition: opacity 0.3s ease;

  }

  

  .processing .processing-overlay {

    opacity: 1;

    pointer-events: all;

  }

  

  .spinner {

    width: 50px;

    height: 50px;

    border: 4px solid rgba(79, 100, 255, 0.2);

    border-top: 4px solid var(--accent);

    border-radius: 50%;

    animation: spin 1s linear infinite;

    margin-bottom: 16px;

  }

  

  @keyframes spin {

    0% { transform: rotate(0deg); }

    100% { transform: rotate(360deg); }

  }

  

  /* responsive */

  @media (max-width:820px){ 

    .grid{grid-template-columns:1fr} 

    .big-actions{grid-template-columns:1fr}

    .hero-grid {grid-template-columns:1fr}

  }

  

  @media (max-width:480px){ 

    .card header {

      flex-direction: column;

      align-items: flex-start;

      gap: 12px;

    }

    .actions {

      width: 100%;

      justify-content: flex-end;

    }

    .lang-selector {

      position: relative;

      top: unset;

      right: unset;

      justify-content: center;

      margin-top: 12px;

    }

  }

  

  /* Toast */

  .toast {

    position: fixed;

    bottom: 20px;

    left: 50%;

    transform: translateX(-50%) translateY(100px);

    background: var(--card);

    color: #fff;

    padding: 14px 24px;

    border-radius: 12px;

    box-shadow: 0 10px 30px rgba(0,0,0,0.3);

    border: 1px solid var(--accent);

    display: flex;

    align-items: center;

    gap: 12px;

    z-index: 10000;

    opacity: 0;

    transition: all 0.4s ease;

  }

  

  .toast.visible {

    opacity: 1;

    transform: translateX(-50%) translateY(0);

  }

  

  .toast svg {

    width: 24px;

    height: 24px;

  }

  

  .toast.success {

    border-color: var(--success);

  }

  

  .toast.error {

    border-color: var(--error);

  }

</style>

</head>

<body>

  <div class="wrap">

    <header>

      <div class="lang-selector">

        <button class="lang-btn active" data-lang="pt">PT</button>

        <button class="lang-btn" data-lang="en">EN</button>

        <button class="lang-btn" data-lang="es">ES</button>

      </div>

      

      <h1 id="appTitle">Separador de Cores CMYK</h1>

      <p id="appDescription">Carregue uma imagem ou use sua câmera. O sistema separa a imagem em 4 placas de cores. Ajuste o GCR (gray component replacement) e baixe cada placa.</p>

    </header>

    <div class="hero-grid">

      <div class="uploader" id="uploader">

        <div class="upload-header">

          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">

            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>

            <polyline points="17 8 12 3 7 8"></polyline>

            <line x1="12" y1="3" x2="12" y2="15"></line>

          </svg>

          <h2 id="uploadTitle">Carregar Imagem</h2>

        </div>

        

        <div class="big-actions">

          <!-- Escolher arquivo (galeria) -->

          <label class="choose-btn" id="chooseLabel" title="Escolher imagem">

            <div class="action-icon">

              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">

                <path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h7"></path>

                <line x1="16" y1="5" x2="22" y2="5"></line>

                <line x1="19" y1="2" x2="19" y2="8"></line>

                <circle cx="9" cy="9" r="2"></circle>

                <path d="m21 15-3.086-3.086a2 2 0 0 0-2.828 0L6 21"></path>

              </svg>

            </div>

            <span id="galleryText">Galeria</span>

            <input id="fileInput" type="file" accept="image/*" />

          </label>

          <!-- Botão tirar foto (abre modal e usa getUserMedia) -->

          <button class="photo-btn" id="openCamera" title="Tirar foto com a câmera">

            <div class="action-icon">

              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">

                <path d="M14.5 4h-5L7 7H4a2 2 0 0 0-2 2v9a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V9a2 2 0 0 0-2-2h-3l-2.5-3z"></path>

                <circle cx="12" cy="13" r="3"></circle>

              </svg>

            </div>

            <span id="cameraText">Câmera</span>

          </button>

          <!-- Demo -->

          <button class="demo-btn" id="demoBtn" title="Usar imagem de demonstração">

            <div class="action-icon">

              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">

                <rect width="18" height="18" x="3" y="3" rx="2"></rect>

                <path d="M8 7v7"></path>

                <path d="M12 7v4"></path>

                <path d="M16 7v9"></path>

              </svg>

            </div>

            <span id="demoText">Demo</span>

          </button>

          

          <div class="hint" id="hintText">Arraste uma imagem para qualquer área ou clique nas opções acima</div>

        </div>

        <div class="controls">

          <div class="control-group">

            <div class="control-row">

              <label for="gcr" id="gcrLabel">GCR</label>

              <input id="gcr" type="range" min="0" max="1" step="0.05" value="1" />

              <div class="value-display" id="gcrVal">1.00</div>

            </div>

            

            <div class="control-row">

              <label for="inkPalette" id="inksLabel">Tintas</label>

              <select id="inkPalette" style="background:transparent;color:#eaf0ff;border:0;outline:none;font-weight:700; flex:1; padding: 8px 12px; border-radius: 8px; background: #0f1530;">

                <option value="process" selected id="processOption">Processo</option>

                <option value="ideal" id="idealOption">Ideais</option>

              </select>

            </div>

          </div>

          

          <button class="btn" id="reproc" style="padding:12px; justify-content:center; display:flex;">

            <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="margin-right:8px;">

              <path d="M3 12a9 9 0 0 1 9-9 9.75 9.75 0 0 1 6.74 2.74L21 8"></path>

              <path d="M21 3v5h-5"></path>

              <path d="M21 12a9 9 0 0 1-9 9 9.75 9.75 0 0 1-6.74-2.74L3 16"></path>

              <path d="M8 16H3v5"></path>

            </svg>

            <span id="reprocText">Reprocessar Imagem</span>

          </button>

        </div>

      </div>

      

      <div class="preview-container">

        <div class="preview-header">

          <h2>

            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="margin-right:10px;">

              <rect width="18" height="18" x="3" y="3" rx="2" ry="2"></rect>

              <circle cx="8.5" cy="8.5" r="1.5"></circle>

              <path d="M21 15l-5-5L5 21"></path>

            </svg>

            <span id="previewTitle">Visualização Original</span>

          </h2>

        </div>

        <div class="preview-content">

          <div class="placeholder" id="imagePlaceholder">

            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">

              <rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect>

              <circle cx="8.5" cy="8.5" r="1.5"></circle>

              <path d="M21 15l-5-5L5 21"></path>

            </svg>

            <p id="placeholderText">Nenhuma imagem carregada. Selecione uma imagem ou use sua câmera.</p>

          </div>

          <img id="previewImage" style="display:none;">

        </div>

      </div>

    </div>

    <!-- Grade com 4 placas -->

    <div class="grid" id="grid">

      <div class="card">

        <header>

          <div class="tag"><div class="dot" style="background:var(--cyan)"></div> <span id="cyanText">Cyan</span></div>

          <div class="actions"><button class="btn btn-download" data-dl="c">

            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">

              <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>

              <polyline points="7 10 12 15 17 10"></polyline>

              <line x1="12" y1="15" x2="12" y2="3"></line>

            </svg>

            PNG

          </button></div>

        </header>

        <div class="processing-overlay">

          <div class="spinner"></div>

          <div id="processingText">Processando...</div>

        </div>

        <canvas id="cCanvas"></canvas>

      </div>

      <div class="card">

        <header>

          <div class="tag"><div class="dot" style="background:var(--magenta)"></div> <span id="magentaText">Magenta</span></div>

          <div class="actions"><button class="btn btn-download" data-dl="m">

            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">

              <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>

              <polyline points="7 10 12 15 17 10"></polyline>

              <line x1="12" y1="15" x2="12" y2="3"></line>

            </svg>

            PNG

          </button></div>

        </header>

        <div class="processing-overlay">

          <div class="spinner"></div>

          <div id="processingText2">Processando...</div>

        </div>

        <canvas id="mCanvas"></canvas>

      </div>

      <div class="card">

        <header>

          <div class="tag"><div class="dot" style="background:var(--yellow)"></div> <span id="yellowText">Yellow</span></div>

          <div class="actions"><button class="btn btn-download" data-dl="y">

            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">

              <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>

              <polyline points="7 10 12 15 17 10"></polyline>

              <line x1="12" y1="15" x2="12" y2="3"></line>

            </svg>

            PNG

          </button></div>

        </header>

        <div class="processing-overlay">

          <div class="spinner"></div>

          <div id="processingText3">Processando...</div>

        </div>

        <canvas id="yCanvas"></canvas>

      </div>

      <div class="card">

        <header>

          <div class="tag"><div class="dot" style="background:var(--black)"></div> <span id="blackText">Black (K)</span></div>

          <div class="actions"><button class="btn btn-download" data-dl="k">

            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">

              <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>

              <polyline points="7 10 12 15 17 10"></polyline>

              <line x1="12" y1="15" x2="12" y2="3"></line>

            </svg>

            PNG

          </button></div>

        </header>

        <div class="processing-overlay">

          <div class="spinner"></div>

          <div id="processingText4">Processando...</div>

        </div>

        <canvas id="kCanvas"></canvas>

      </div>

    </div>

    <div class="footer" id="footerText">Nota: Para provas exatas use perfis ICC e fluxo gerenciado. Aqui é uma visualização baseada em sRGB com linearização + GCR.</div>

  </div>

  <!-- Camera modal -->

  <div class="modal" id="cameraModal" aria-hidden="true">

    <div class="cam-box" role="dialog" aria-modal="true" aria-label="Câmera">

      <div class="cam-header">

        <h2 id="cameraTitle">Tirar Foto</h2>

        <button class="btn" id="cancelCam" style="background:transparent; border:0; padding:4px; color:var(--muted)">

          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">

            <line x1="18" y1="6" x2="6" y2="18"></line>

            <line x1="6" y1="6" x2="18" y2="18"></line>

          </svg>

        </button>

      </div>

      <video id="camVideo" autoplay playsinline></video>

      <div class="cam-actions">

        <button class="btn-capture" id="snapBtn">

          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor">

            <circle cx="12" cy="12" r="10" fill="#4f64ff"/>

          </svg>

        </button>

      </div>

    </div>

  </div>

  

  <!-- Toast -->

  <div class="toast" id="toast">

    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" id="toast-icon">

      <circle cx="12" cy="12" r="10"></circle>

      <path d="M12 16v-4"></path>

      <path d="M12 8h.01"></path>

    </svg>

    <span id="toast-message">Mensagem de status</span>

  </div>

<script>

// ====== Traduções ======

const translations = {

  pt: {

    appTitle: "Separador de Cores CMYK",

    appDescription: "Carregue uma imagem ou use sua câmera. O sistema separa a imagem em 4 placas de cores. Ajuste o GCR (gray component replacement) e baixe cada placa.",

    uploadTitle: "Carregar Imagem",

    galleryText: "Galeria",

    cameraText: "Câmera",

    demoText: "Demo",

    hintText: "Arraste uma imagem para qualquer área ou clique nas opções acima",

    gcrLabel: "GCR",

    inksLabel: "Tintas",

    processOption: "Processo",

    idealOption: "Ideais",

    reprocText: "Reprocessar Imagem",

    previewTitle: "Visualização Original",

    placeholderText: "Nenhuma imagem carregada. Selecione uma imagem ou use sua câmera.",

    cyanText: "Cyan",

    magentaText: "Magenta",

    yellowText: "Yellow",

    blackText: "Black (K)",

    processingText: "Processando...",

    cameraTitle: "Tirar Foto",

    footerText: "Nota: Para provas exatas use perfis ICC e fluxo gerenciado. Aqui é uma visualização baseada em sRGB com linearização + GCR.",

    success: "Sucesso!",

    error: "Erro!",

    galleryError: "Por favor, selecione um arquivo de imagem válido.",

    loadSuccess: "Imagem carregada com sucesso!",

    loadError: "Erro ao carregar a imagem.",

    camError: "Não foi possível acessar a câmera. Por favor, use a galeria.",

    photoSuccess: "Foto capturada com sucesso!",

    processSuccess: "Separação CMYK concluída!",

    downloadSuccess: "Placa baixada!",

    demoSuccess: "Imagem demo carregada.",

    fileError: "Erro ao ler o arquivo.",

    photoError: "Erro ao processar a foto."

  },

  en: {

    appTitle: "CMYK Color Separator",

    appDescription: "Upload an image or use your camera. The system separates the image into 4 color plates. Adjust the GCR (gray component replacement) and download each plate.",

    uploadTitle: "Upload Image",

    galleryText: "Gallery",

    cameraText: "Camera",

    demoText: "Demo",

    hintText: "Drag an image to any area or click on the options above",

    gcrLabel: "GCR",

    inksLabel: "Inks",

    processOption: "Process",

    idealOption: "Ideal",

    reprocText: "Reprocess Image",

    previewTitle: "Original Preview",

    placeholderText: "No image loaded. Select an image or use your camera.",

    cyanText: "Cyan",

    magentaText: "Magenta",

    yellowText: "Yellow",

    blackText: "Black (K)",

    processingText: "Processing...",

    cameraTitle: "Take Photo",

    footerText: "Note: For accurate proofs use ICC profiles and managed workflow. This is a visualization based on sRGB with linearization + GCR.",

    success: "Success!",

    error: "Error!",

    galleryError: "Please select a valid image file.",

    loadSuccess: "Image loaded successfully!",

    loadError: "Error loading image.",

    camError: "Could not access camera. Please use gallery.",

    photoSuccess: "Photo captured successfully!",

    processSuccess: "CMYK separation completed!",

    downloadSuccess: "Plate downloaded!",

    demoSuccess: "Demo image loaded.",

    fileError: "Error reading file.",

    photoError: "Error processing photo."

  },

  es: {

    appTitle: "Separador de Colores CMYK",

    appDescription: "Cargue una imagen o use su cámara. El sistema separa la imagen en 4 placas de color. Ajuste el GCR (reemplazo de componente gris) y descargue cada placa.",

    uploadTitle: "Cargar Imagen",

    galleryText: "Galería",

    cameraText: "Cámara",

    demoText: "Demo",

    hintText: "Arrastre una imagen a cualquier área o haga clic en las opciones anteriores",

    gcrLabel: "GCR",

    inksLabel: "Tintas",

    processOption: "Proceso",

    idealOption: "Ideales",

    reprocText: "Reprocesar Imagen",

    previewTitle: "Vista Previa Original",

    placeholderText: "Ninguna imagen cargada. Seleccione una imagen o use su cámara.",

    cyanText: "Cyan",

    magentaText: "Magenta",

    yellowText: "Yellow",

    blackText: "Black (K)",

    processingText: "Procesando...",

    cameraTitle: "Tomar Foto",

    footerText: "Nota: Para pruebas exactas use perfiles ICC y flujo gestionado. Esta es una visualización basada en sRGB con linearización + GCR.",

    success: "¡Éxito!",

    error: "¡Error!",

    galleryError: "Por favor seleccione un archivo de imagen válido.",

    loadSuccess: "¡Imagen cargada con éxito!",

    loadError: "Error al cargar la imagen.",

    camError: "No se pudo acceder a la cámara. Por favor use la galería.",

    photoSuccess: "¡Foto capturada con éxito!",

    processSuccess: "¡Separación CMYK completada!",

    downloadSuccess: "¡Placa descargada!",

    demoSuccess: "Imagen demo cargada.",

    fileError: "Error al leer el archivo.",

    photoError: "Error al procesar la foto."

  }

};

// ====== Configurações e variáveis ======

const s2l = v => (v <= 0.04045 ? v/12.92 : Math.pow((v+0.055)/1.055, 2.4));

const l2s = v => (v <= 0.0031308 ? v*12.92 : 1.055*Math.pow(v,1/2.4)-0.055);

const processInks = {

  c:[0/255,174/255,239/255],

  m:[236/255,0/255,140/255],

  y:[255/255,242/255,0/255],

  k:[0,0,0]

};

const idealInks = { c:[0,1,1], m:[1,0,1], y:[1,1,0], k:[0,0,0] };

// Elementos DOM

const fileInput = document.getElementById('fileInput');

const demoBtn = document.getElementById('demoBtn');

const reprocBtn = document.getElementById('reproc');

const previewImage = document.getElementById('previewImage');

const imagePlaceholder = document.getElementById('imagePlaceholder');

const langButtons = document.querySelectorAll('.lang-btn');

const cCanvas = document.getElementById('cCanvas');

const mCanvas = document.getElementById('mCanvas');

const yCanvas = document.getElementById('yCanvas');

const kCanvas = document.getElementById('kCanvas');

const gcrSlider = document.getElementById('gcr');

const gcrVal = document.getElementById('gcrVal');

const inkPaletteSel = document.getElementById('inkPalette');

// Cards para mostrar estado de processamento

const cards = document.querySelectorAll('.card');

gcrSlider.addEventListener('input', ()=> gcrVal.textContent = Number(gcrSlider.value).toFixed(2));

reprocBtn.addEventListener('click', ()=> currentImage && processImage());

let currentImage = null;

let currentLang = 'pt';

// ====== Funções de tradução ======

function setLanguage(lang) {

  currentLang = lang;

  const texts = translations[lang];

  

  // Atualizar todos os elementos de texto

  document.getElementById('appTitle').textContent = texts.appTitle;

  document.getElementById('appDescription').textContent = texts.appDescription;

  document.getElementById('uploadTitle').textContent = texts.uploadTitle;

  document.getElementById('galleryText').textContent = texts.galleryText;

  document.getElementById('cameraText').textContent = texts.cameraText;

  document.getElementById('demoText').textContent = texts.demoText;

  document.getElementById('hintText').textContent = texts.hintText;

  document.getElementById('gcrLabel').textContent = texts.gcrLabel;

  document.getElementById('inksLabel').textContent = texts.inksLabel;

  document.getElementById('processOption').textContent = texts.processOption;

  document.getElementById('idealOption').textContent = texts.idealOption;

  document.getElementById('reprocText').textContent = texts.reprocText;

  document.getElementById('previewTitle').textContent = texts.previewTitle;

  document.getElementById('placeholderText').textContent = texts.placeholderText;

  document.getElementById('cyanText').textContent = texts.cyanText;

  document.getElementById('magentaText').textContent = texts.magentaText;

  document.getElementById('yellowText').textContent = texts.yellowText;

  document.getElementById('blackText').textContent = texts.blackText;

  document.getElementById('processingText').textContent = texts.processingText;

  document.getElementById('processingText2').textContent = texts.processingText;

  document.getElementById('processingText3').textContent = texts.processingText;

  document.getElementById('processingText4').textContent = texts.processingText;

  document.getElementById('cameraTitle').textContent = texts.cameraTitle;

  document.getElementById('footerText').textContent = texts.footerText;

  

  // Atualizar botões de idioma

  langButtons.forEach(btn => {

    btn.classList.toggle('active', btn.dataset.lang === lang);

  });

}

// Função para mostrar toast

function showToast(message, type = 'info') {

  const toast = document.getElementById('toast');

  const toastIcon = document.getElementById('toast-icon');

  const toastMessage = document.getElementById('toast-message');

  

  // Reset classes

  toast.className = 'toast';

  

  // Set message

  toastMessage.textContent = message;

  

  // Set type

  if (type === 'success') {

    toast.classList.add('success');

    toastIcon.innerHTML = '<path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"></path><polyline points="22 4 12 14.01 9 11.01"></polyline>';

  } else if (type === 'error') {

    toast.classList.add('error');

    toastIcon.innerHTML = '<circle cx="12" cy="12" r="10"></circle><line x1="12" y1="8" x2="12" y2="12"></line><line x1="12" y1="16" x2="12.01" y2="16"></line>';

  }

  

  // Show toast

  toast.classList.add('visible');

  

  // Auto hide

  setTimeout(() => {

    toast.classList.remove('visible');

  }, 3000);

}

/* === Drag & drop === */

const uploader = document.getElementById('uploader');

uploader.addEventListener('dragover', (e)=>{ 

  e.preventDefault(); 

  uploader.style.borderColor = '#3b57ff';

  uploader.style.boxShadow = '0 0 0 2px rgba(59, 87, 255, 0.3)';

});

uploader.addEventListener('dragleave', ()=>{ 

  uploader.style.borderColor = '#1d274b';

  uploader.style.boxShadow = 'none';

});

uploader.addEventListener('drop', (e)=>{ 

  e.preventDefault(); 

  uploader.style.borderColor = '#1d274b';

  uploader.style.boxShadow = 'none';

  const f = e.dataTransfer.files?.[0]; 

  if(f) loadFile(f);

});

/* === File input === */

fileInput.addEventListener('change', (e)=> { 

  const f = e.target.files?.[0]; 

  if(f) loadFile(f);

});

function loadFile(file){

  if(!file.type.startsWith('image/')) { 

    showToast(translations[currentLang].galleryError, 'error');

    return; 

  }

  

  const reader = new FileReader();

  reader.onload = () => {

    const img = new Image();

    img.onload = () => { 

      setImage(img); 

      URL.revokeObjectURL(img.src);

      showToast(translations[currentLang].loadSuccess, 'success');

    };

    img.onerror = () => {

      showToast(translations[currentLang].loadError, 'error');

    };

    img.src = reader.result;

  };

  reader.onerror = () => {

    showToast(translations[currentLang].fileError, 'error');

  };

  reader.readAsDataURL(file);

}

/* === Demo image (svg data uri) === */

demoBtn.addEventListener('click', ()=>{

  const img = new Image();

  img.onload = ()=> {

    setImage(img);

    showToast(translations[currentLang].demoSuccess, 'success');

  };

  img.onerror = () => {

    showToast(translations[currentLang].loadError, 'error');

  };

  img.src = 'data:image/svg+xml;base64,' + btoa(`<?xml version="1.0"?><svg xmlns="http://www.w3.org/2000/svg" width="1200" height="800"><defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#08bdb1"/><stop offset="1" stop-color="#2652ff"/></linearGradient></defs><rect width="100%" height="100%" fill="url(#g)"/><g fill="#fff" font-family="Arial"><text x="64" y="96" font-size="72">CMYK Color Separation</text><text x="64" y="150" font-size="28" opacity="0.9">Ferramenta Profissional • Simulação de Impressão</text><rect x="64" y="180" width="420" height="220" rx="12" fill="#ffffff22"/><text x="80" y="220" font-size="18">Esta é uma imagem de demonstração mostrando o processo de separação de cores CMYK. Carregue sua própria imagem para ver os resultados.</text></g></svg>`);

});

/* === Camera (getUserMedia) === */

const cameraModal = document.getElementById('cameraModal');

const openCameraBtn = document.getElementById('openCamera');

const camVideo = document.getElementById('camVideo');

const snapBtn = document.getElementById('snapBtn');

const cancelCam = document.getElementById('cancelCam');

let camStream = null;

openCameraBtn.addEventListener('click', async ()=>{

  try{

    camStream = await navigator.mediaDevices.getUserMedia({ 

      video: { facingMode: 'environment' }, 

      audio:false 

    });

    camVideo.srcObject = camStream;

    cameraModal.style.display = 'flex';

    cameraModal.setAttribute('aria-hidden','false');

  } catch(err){

    showToast(translations[currentLang].camError, 'error');

    console.error(err);

  }

});

cancelCam.addEventListener('click', ()=> closeCamera());

function closeCamera(){

  cameraModal.style.display = 'none';

  cameraModal.setAttribute('aria-hidden','true');

  if(camStream){

    camStream.getTracks().forEach(t=>t.stop());

    camStream = null;

  }

}

/* Captura foto do vídeo */

snapBtn.addEventListener('click', ()=>{

  if(!camStream) return;

  const videoTrack = camVideo;

  const w = videoTrack.videoWidth, h = videoTrack.videoHeight;

  const t = document.createElement('canvas'); t.width = w; t.height = h;

  const tc = t.getContext('2d'); tc.drawImage(videoTrack, 0, 0, w, h);

  const img = new Image();

  img.onload = ()=> { 

    setImage(img); 

    closeCamera();

    showToast(translations[currentLang].photoSuccess, 'success');

  };

  img.onerror = () => {

    showToast(translations[currentLang].photoError, 'error');

  };

  img.src = t.toDataURL('image/png');

});

/* === Aplicar imagem e processar === */

function setImage(img){

  currentImage = img;

  

  // Mostrar preview

  previewImage.src = img.src;

  previewImage.style.display = 'block';

  imagePlaceholder.style.display = 'none';

  

  processImage();

}

/* Reprocess buttons (download) */

document.querySelectorAll('[data-dl]').forEach(btn => {

  btn.addEventListener('click', ()=> {

    const map = { c:cCanvas, m:mCanvas, y:yCanvas, k:kCanvas };

    const key = btn.getAttribute('data-dl');

    const canvas = map[key];

    const a = document.createElement('a');

    a.href = canvas.toDataURL('image/png');

    a.download = `placa-${key}.png`;

    document.body.appendChild(a);

    a.click();

    document.body.removeChild(a);

    showToast(`${translations[currentLang].downloadSuccess} (${key.toUpperCase()})`, 'success');

  });

});

/* === Core: separação CMYK colorida === */

function processImage(){

  if(!currentImage) return;

  

  // Mostrar estado de processamento

  cards.forEach(card => card.classList.add('processing'));

  

  const inks = (inkPaletteSel.value === 'process') ? processInks : idealInks;

  const gcr = parseFloat(gcrSlider.value);

  // Limitar tamanho para performance

  const maxSide = 900;

  const scale = Math.min(1, maxSide/Math.max(currentImage.width, currentImage.height));

  const w = Math.max(1, Math.round(currentImage.width * scale));

  const h = Math.max(1, Math.round(currentImage.height * scale));

  [cCanvas,mCanvas,yCanvas,kCanvas].forEach(cv => { 

    cv.width = w; 

    cv.height = h; 

    const ctx = cv.getContext('2d'); 

    ctx.fillStyle='#fff'; 

    ctx.fillRect(0,0,w,h); 

  });

  // Draw source into temp for reading pixels

  const temp = document.createElement('canvas'); 

  temp.width = w; 

  temp.height = h;

  const tctx = temp.getContext('2d');

  tctx.drawImage(currentImage, 0, 0, w, h);

  const src = tctx.getImageData(0,0,w,h);

  const cData = tctx.createImageData(w,h);

  const mData = tctx.createImageData(w,h);

  const yData = tctx.createImageData(w,h);

  const kData = tctx.createImageData(w,h);

  // Convert inks to linear once

  const inkCL = inks.c.map(v => s2l(v));

  const inkML = inks.m.map(v => s2l(v));

  const inkYL = inks.y.map(v => s2l(v));

  const inkKL = inks.k.map(v => s2l(v));

  const white = [1,1,1];

  for(let i=0; i < src.data.length; i += 4){

    // sRGB (0..1) converted to linear

    const r = s2l(src.data[i]/255);

    const g = s2l(src.data[i+1]/255);

    const b = s2l(src.data[i+2]/255);

    // basic CMY prime and raw K

    const Cprime = Math.max(0, 1 - r);

    const Mprime = Math.max(0, 1 - g);

    const Yprime = Math.max(0, 1 - b);

    const Kraw = Math.min(Cprime, Mprime, Yprime);

    // GCR: move parte do cinza para K

    const K = Kraw * gcr;

    let Ccov = Math.max(0, Cprime - K);

    let Mcov = Math.max(0, Mprime - K);

    let Ycov = Math.max(0, Yprime - K);

    // Blend linear: paper(white) -> ink at coverage Ccov (linear mixing)

    const cR = l2s( white[0]*(1-Ccov) + inkCL[0]*Ccov );

    const cG = l2s( white[1]*(1-Ccov) + inkCL[1]*Ccov );

    const cB = l2s( white[2]*(1-Ccov) + inkCL[2]*Ccov );

    const mR = l2s( white[0]*(1-Mcov) + inkML[0]*Mcov );

    const mG = l2s( white[1]*(1-Mcov) + inkML[1]*Mcov );

    const mB = l2s( white[2]*(1-Mcov) + inkML[2]*Mcov );

    const yR = l2s( white[0]*(1-Ycov) + inkYL[0]*Ycov );

    const yG = l2s( white[1]*(1-Ycov) + inkYL[1]*Ycov );

    const yB = l2s( white[2]*(1-Ycov) + inkYL[2]*Ycov );

    const kR = l2s( white[0]*(1-K) + inkKL[0]*K );

    const kG = l2s( white[1]*(1-K) + inkKL[1]*K );

    const kB = l2s( white[2]*(1-K) + inkKL[2]*K );

    cData.data[i]   = Math.round(cR*255);

    cData.data[i+1] = Math.round(cG*255);

    cData.data[i+2] = Math.round(cB*255);

    cData.data[i+3] = 255;

    mData.data[i]   = Math.round(mR*255);

    mData.data[i+1] = Math.round(mG*255);

    mData.data[i+2] = Math.round(mB*255);

    mData.data[i+3] = 255;

    yData.data[i]   = Math.round(yR*255);

    yData.data[i+1] = Math.round(yG*255);

    yData.data[i+2] = Math.round(yB*255);

    yData.data[i+3] = 255;

    kData.data[i]   = Math.round(kR*255);

    kData.data[i+1] = Math.round(kG*255);

    kData.data[i+2] = Math.round(kB*255);

    kData.data[i+3] = 255;

  }

  cCanvas.getContext('2d').putImageData(cData,0,0);

  mCanvas.getContext('2d').putImageData(mData,0,0);

  yCanvas.getContext('2d').putImageData(yData,0,0);

  kCanvas.getContext('2d').putImageData(kData,0,0);

  

  // Remover estado de processamento

  setTimeout(() => {

    cards.forEach(card => card.classList.remove('processing'));

    showToast(translations[currentLang].processSuccess, 'success');

  }, 300);

}

/* === Helpers for File API / load === */

function dataURLToImage(dataURL){

  return new Promise((res, rej) => {

    const img = new Image();

    img.onload = ()=> res(img);

    img.onerror = e => rej(e);

    img.src = dataURL;

  });

}

/* === Camera modal close on outside click === */

cameraModal.addEventListener('click', (e)=> {

  if(e.target === cameraModal) closeCamera();

});

/* Optional: Keyboard ESC to close camera modal */

document.addEventListener('keydown', (e)=> { if(e.key === 'Escape' && cameraModal.style.display === 'flex') closeCamera(); });

/* === Event Listeners para mudança de idioma === */

langButtons.forEach(btn => {

  btn.addEventListener('click', () => {

    setLanguage(btn.dataset.lang);

  });

});

/* === Inicialização === */

// Definir o idioma padrão

setLanguage('pt');

</script>

</body>

</html>
