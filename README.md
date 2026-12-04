# Ran-
batch sticker scanner 
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Precision Batch Extractor & QR Generator</title>
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    body { font-family: system-ui, sans-serif; padding: 16px; max-width: 800px; margin: auto; background: #f8f9fa; }
    .card { background: #fff; padding: 16px; border-radius: 8px; box-shadow: 0 2px 6px rgba(0,0,0,0.08); margin-bottom: 16px; }
    .row { display: flex; gap: 8px; flex-wrap: wrap; margin: 10px 0; align-items: center; }
    button { padding: 9px 14px; border: none; border-radius: 5px; cursor: pointer; font-weight: 600; background: #0d6efd; color: #fff; }
    button.secondary { background: #6c757d; }
    button.success { background: #198754; }
    select, input[type="text"], textarea { padding: 8px; border: 1px solid #ccc; border-radius: 5px; font-family: monospace; width: 100%; box-sizing: border-box; }
    .canvas-wrap { position: relative; display: inline-block; max-width: 100%; overflow: auto; border: 1px solid #ccc; background: #222; }
    canvas { display: block; max-width: 100%; height: auto; cursor: crosshair; }
    #resultsArea { display: grid; grid-template-columns: repeat(auto-fill, minmax(170px, 1fr)); gap: 14px; margin-top: 16px; }
    .qr-card { background: #fff; border: 1px solid #ddd; border-radius: 8px; padding: 12px; text-align: center; }
    .qr-label { font-family: monospace; font-weight: bold; font-size: 15px; margin-bottom: 8px; word-break: break-all; }
    .qr-box { display: flex; justify-content: center; }
    .hint { font-size: 13px; color: #555; margin: 4px 0; }
  </style>
</head>
<body>

<div class="card">
  <h3>1. फोटो अपलोड करें (Auto-Rotate + Column Crop)</h3>
  <input type="file" id="imageInput" accept="image/*">
  
  <div class="row">
    <button class="secondary" onclick="rotateImage(-90)">↺ 90° बाएँ</button>
    <button class="secondary" onclick="rotateImage(90)">↻ 90° दाएँ</button>
    <button class="secondary" onclick="rotateImage(180)">⇅ 180°</button>
    <button class="secondary" onclick="autoOrient()">Auto-Straighten</button>
    <button class="secondary" onclick="clearSelection()">Crop हटाएँ</button>
  </div>
  <p class="hint">सटीक रिज़ल्ट के लिए माउस/उंगली से केवल <b>Batch</b> कॉलम के ऊपर बॉक्स खींचें (Drag to select column).</p>
  
  <div class="canvas-wrap">
    <canvas id="editorCanvas"></canvas>
  </div>
</div>

<div class="card">
  <h3>2. बैच फॉर्मेट और स्कैन</h3>
  <label>बैच नंबर का प्रकार चुनें:</label>
  <select id="batchType">
    <option value="alpha10">10-अक्षर वाला बैच (जैसे: D091591002, X091474009, WU91500204)</option>
    <option value="num4">4-अंकों वाला बैच (जैसे: 6413, 7980, 8050)</option>
    <option value="both">दोनों (10-अक्षर और 4-अंक)</option>
  </select>

  <div class="row" style="margin-top:12px;">
    <button onclick="scanImage()">फोटो से बैच स्कैन करें</button>
  </div>
  <p id="status" class="hint" style="font-weight:bold; color:#0d6efd;"></p>

  <label style="margin-top:10px; display:block;">3. बैच लिस्ट (क्रम जांचें, एडिट करें या मैन्युअल जोड़ें - प्रति लाइन एक):</label>
  <textarea id="batchList" rows="8" placeholder="यहाँ बैच नंबर एक के नीचे एक दिखेंगे..."></textarea>
  
  <button class="success" style="margin-top:10px; width:100%;" onclick="generateQRs()">सभी बैच के अलग-अलग QR कोड बनाएँ</button>
</div>

<div id="resultsArea"></div>

<script>
const canvas = document.getElementById('editorCanvas');
const ctx = canvas.getContext('2d');
let baseImg = null;
let rotation = 0;
let selection = null;
let isDragging = false;
let startX = 0, startY = 0;

document.getElementById('imageInput').addEventListener('change', (e) => {
  const file = e.target.files[0];
  if (!file) return;
  const img = new Image();
  img.onload = () => {
    baseImg = img;
    rotation = 0;
    selection = null;
    renderCanvas();
    document.getElementById('status').innerText = "फोटो लोड हो गई। सीधा करके Batch कॉलम सेलेक्ट करें።";
  };
  img.src = URL.createObjectURL(file);
});

function rotateImage(deg) {
  if (!baseImg) return;
  rotation = (rotation + deg + 360) % 360;
  selection = null;
  renderCanvas();
}

function clearSelection() {
  selection = null;
  renderCanvas();
}

function getRotatedCanvas() {
  const off = document.createElement('canvas');
  const octx = off.getContext('2d');
  if (rotation === 90 || rotation === 270) {
    off.width = baseImg.height;
    off.height = baseImg.width;
  } else {
    off.width = baseImg.width;
    off.height = baseImg.height;
  }
  octx.translate(off.width / 2, off.height / 2);
  octx.rotate(rotation * Math.PI / 180);
  octx.drawImage(baseImg, -baseImg.width / 2, -baseImg.height / 2);
  return off;
}

function renderCanvas() {
  if (!baseImg) return;
  const rotCanvas = getRotatedCanvas();
  canvas.width = rotCanvas.width;
  canvas.height = rotCanvas.height;
  ctx.drawImage(rotCanvas, 0, 0);

  if (selection && selection.w > 5 && selection.h > 5) {
    ctx.fillStyle = 'rgba(0, 0, 0, 0.45)';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.drawImage(rotCanvas, selection.x, selection.y, selection.w, selection.h, selection.x, selection.y, selection.w, selection.h);
    ctx.strokeStyle = '#00ff00';
    ctx.lineWidth = Math.max(2, canvas.width / 300);
    ctx.strokeRect(selection.x, selection.y, selection.w, selection.h);
  }
}

// Mouse & Touch selection for column cropping
function getCoords(e) {
  const rect = canvas.getBoundingClientRect();
  const clientX = e.touches ? e.touches[0].clientX : e.clientX;
  const clientY = e.touches ? e.touches[0].clientY : e.clientY;
  return {
    x: (clientX - rect.left) * (canvas.width / rect.width),
    y: (clientY - rect.top) * (canvas.height / rect.height)
  };
}

canvas.addEventListener('mousedown', (e) => { if (!baseImg) return; isDragging = true; const p = getCoords(e); startX = p.x; startY = p.y; });
canvas.addEventListener('mousemove', (e) => {
  if (!isDragging) return;
  const p = getCoords(e);
  selection = { x: Math.min(startX, p.x), y: Math.min(startY, p.y), w: Math.abs(p.x - startX), h: Math.abs(p.y - startY) };
  renderCanvas();
});
canvas.addEventListener('mouseup', () => { isDragging = false; });

canvas.addEventListener('touchstart', (e) => { if (!baseImg) return; e.preventDefault(); isDragging = true; const p = getCoords(e); startX = p.x; startY = p.y; });
canvas.addEventListener('touchmove', (e) => {
  if (!isDragging) return;
  e.preventDefault();
  const p = getCoords(e);
  selection = { x: Math.min(startX, p.x), y: Math.min(startY, p.y), w: Math.abs(p.x - startX), h: Math.abs(p.y - startY) };
  renderCanvas();
});
canvas.addEventListener('touchend', () => { isDragging = false; });

async function autoOrient() {
  if (!baseImg) return;
  const status = document.getElementById('status');
  status.innerText = "दिशा की जांच हो रही है...";
  try {
    const rotCanvas = getRotatedCanvas();
    const { data } = await Tesseract.detect(rotCanvas);
    if (data && data.orientation_degrees) {
      rotation = (rotation + (360 - data.orientation_degrees)) % 360;
      selection = null;
      renderCanvas();
      status.innerText = `ऑटो-रोटेट पूर्ण (${data.orientation_degrees}° समायोजित)। अब Batch कॉलम सेलेक्ट करें।`;
    } else {
      status.innerText = "ऑटो-डिटेक्ट उपलब्ध नहीं, कृपया रोटेट बटन का उपयोग करें।";
    }
  } catch (err) {
    status.innerText = "कृपया रोटेट बटन से फोटो सीधा करें।";
  }
}

function preprocessCrop(sourceCanvas) {
  const sx = (selection && selection.w > 10) ? selection.x : 0;
  const sy = (selection && selection.h > 10) ? selection.y : 0;
  const sw = (selection && selection.w > 10) ? selection.w : sourceCanvas.width;
  const sh = (selection && selection.h > 10) ? selection.h : sourceCanvas.height;

  const scale = 2;
  const proc = document.createElement('canvas');
  proc.width = sw * scale;
  proc.height = sh * scale;
  const pctx = proc.getContext('2d');
  pctx.drawImage(sourceCanvas, sx, sy, sw, sh, 0, 0, proc.width, proc.height);

  // Grayscale + High Contrast
  const imgData = pctx.getImageData(0, 0, proc.width, proc.height);
  const d = imgData.data;
  for (let i = 0; i < d.length; i += 4) {
    const gray = 0.299 * d[i] + 0.587 * d[i + 1] + 0.114 * d[i + 2];
    const contrast = ((gray - 128) * 1.5) + 128;
    const val = Math.max(0, Math.min(255, contrast));
    d[i] = d[i + 1] = d[i + 2] = val;
  }
  pctx.putImageData(imgData, 0, 0);
  return proc;
}

async function scanImage() {
  if (!baseImg) { alert("कृपया पहले फोटो अपलोड करें।"); return; }
  const status = document.getElementById('status');
  const batchType = document.getElementById('batchType').value;
  status.innerText = "स्कैनिंग जारी है, कृपया प्रतीक्षा करें...";

  try {
    const rotCanvas = getRotatedCanvas();
    const cleanCanvas = preprocessCrop(rotCanvas);

    const { data: { text } } = await Tesseract.recognize(cleanCanvas, 'eng', {
      tessedit_char_whitelist: 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789\n '
    });

    const lines = text.split(/\r?\n/);
    const extracted = [];

    for (const line of lines) {
      const tokens = line.trim().split(/\s+/);
      for (let tok of tokens) {
        tok = tok.replace(/[^A-Z0-9]/g, '');
        // Pattern 1: 1-2 uppercase letters followed by 8-9 digits (e.g., D091591002, WU91500204)
        const isAlpha10 = /^[A-Z]{1,2}\d{8,9}$/.test(tok) && tok.length === 10;
        // Pattern 2: Exactly 4 digits (e.g., 6413, 7980)
        const isNum4 = /^\d{4}$/.test(tok);

        if (batchType === 'alpha10' && isAlpha10) extracted.push(tok);
        else if (batchType === 'num4' && isNum4) extracted.push(tok);
        else if (batchType === 'both' && (isAlpha10 || isNum4)) extracted.push(tok);
      }
    }

    const uniqueOrdered = [...new Set(extracted)];
    const textarea = document.getElementById('batchList');
    const existing = textarea.value.trim() ? textarea.value.trim().split(/\r?\n/) : [];
    const combined = [...new Set([...existing, ...uniqueOrdered])];

    textarea.value = combined.join('\n');
    status.innerText = `स्कैन पूर्ण: ${uniqueOrdered.length} बैच नंबर मिले। नीचे क्रम जांचकर QR बनाएँ।`;
  } catch (err) {
    status.innerText = "त्रुटि: " + err.message;
  }
}

function generateQRs() {
  const raw = document.getElementById('batchList').value;
  const resultsArea = document.getElementById('resultsArea');
  resultsArea.innerHTML = "";

  const batches = [...new Set(raw.split(/[\r\n,]+/).map(s => s.trim()).filter(Boolean))];
  if (batches.length === 0) {
    alert("कृपया कम से कम एक बैच नंबर दर्ज करें या स्कैन करें।");
    return;
  }

  batches.forEach((batch, idx) => {
    const card = document.createElement('div');
    card.className = 'qr-card';

    const label = document.createElement('div');
    label.className = 'qr-label';
    label.innerText = `${idx + 1}. ${batch}`;

    const qrBox = document.createElement('div');
    qrBox.className = 'qr-box';

    card.appendChild(label);
    card.appendChild(qrBox);
    resultsArea.appendChild(card);

    new QRCode(qrBox, {
      text: batch,
      width: 140,
      height: 140,
      correctLevel: QRCode.CorrectLevel.M
    });
  });
}
</script>
</body>
</html>
