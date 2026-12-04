# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 04/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
### index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Canvas Studio - Drawing App</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header class="header">
        <div class="brand">
            <span class="logo">✏️</span>
            <div>
                <h1>Canvas Studio</h1>
                <p>Bring your imagination to life</p>
            </div>
        </div>
        <span class="status">● Ready to draw</span>
    </header>
    <main class="container">
        <section class="toolbar">
            <div class="tool-section">
                <h3>Drawing Tools</h3>
                <div class="tools">
                    <button class="tool active" data-tool="freehand">
                        ✍️ <span>Pen</span>
                    </button>
                    <button class="tool" data-tool="line">
                        ╱ <span>Line</span>
                    </button>
                    <button class="tool" data-tool="rectangle">
                        ▭ <span>Rectangle</span>
                    </button>
                    <button class="tool" data-tool="circle">
                        ◯ <span>Circle</span>
                    </button>
                    <button class="tool" data-tool="eraser">
                        🧽 <span>Eraser</span>
                    </button>
                </div>
            </div>
            <div class="tool-section">
                <h3>Drawing Color</h3>
                <div class="color-row">
                    <input type="color" id="colorPicker" value="#6750e8">
                    <span id="colorValue">#6750E8</span>
                </div>
                <div class="presets">
                    <button data-color="#6750e8" style="background:#6750e8"></button>
                    <button data-color="#ff5252" style="background:#ff5252"></button>
                    <button data-color="#2196f3" style="background:#2196f3"></button>
                    <button data-color="#00a86b" style="background:#00a86b"></button>
                    <button data-color="#ff9800" style="background:#ff9800"></button>
                    <button data-color="#111111" style="background:#111111"></button>
                </div>
            </div>
            <div class="tool-section">
                <h3>Brush Size</h3>
                <div class="size-row">
                    <input type="range" id="brushSize"
                           min="1" max="30" value="5">
                    <span id="sizeValue">5 px</span>
                </div>
            </div>
            <div class="tool-section actions">
                <h3>Canvas Actions</h3>
                <button id="undoBtn" class="action-btn">↶ Undo</button>
                <button id="clearBtn" class="action-btn danger">
                    🗑 Clear Canvas
                </button>
                <button id="downloadBtn" class="action-btn primary">
                    ⬇ Download PNG
                </button>
            </div>
        </section>
        <section class="workspace">
            <div class="canvas-heading">
                <div>
                    <h2>Drawing Workspace</h2>
                    <p>Start creating something amazing!</p>
                </div>
                <span class="canvas-label">800 × 500 Canvas</span>
            </div>
            <div class="canvas-container">
                <canvas id="drawingCanvas"></canvas>
            </div>
            <p class="hint">
                💡 Select a tool, choose your color and start drawing.
            </p>
        </section>
    </main>
    <footer>
        <p> using HTML, CSS & JavaScript</p>
    </footer>
    <script src="script.js"></script>
</body>
</html>
```

### style.css
```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
body {
    font-family: Arial, sans-serif;
    background: #f4f5fb;
    color: #25243a;
    min-height: 100vh;
}
.header {
    background: #ffffff;
    padding: 20px 5%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: 0 2px 12px rgba(0,0,0,0.05);
}
.brand {
    display: flex;
    align-items: center;
    gap: 12px;
}
.logo {
    font-size: 35px;
}
.brand h1 {
    font-size: 23px;
    color: #6750e8;
}
.brand p {
    color: #888;
    font-size: 12px;
    margin-top: 4px;
}
.status {
    color: #16a36a;
    font-size: 13px;
}
.container {
    max-width: 1250px;
    margin: 35px auto;
    padding: 0 20px;
    display: grid;
    grid-template-columns: 250px 1fr;
    gap: 25px;
}
.toolbar, .workspace {
    background: white;
    padding: 22px;
    border-radius: 15px;
    box-shadow: 0 5px 25px rgba(0,0,0,0.04);
}
.tool-section {
    margin-bottom: 27px;
}
.tool-section h3 {
    font-size: 14px;
    margin-bottom: 15px;
}
.tools {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 9px;
}
.tool {
    background: #f5f4fc;
    border: 1px solid #eceaf7;
    border-radius: 9px;
    padding: 12px 5px;
    cursor: pointer;
    color: #555;
    font-size: 17px;
    transition: 0.2s;
}
.tool span {
    display: block;
    font-size: 11px;
    margin-top: 6px;
}
.tool:hover, .tool.active {
    background: #6750e8;
    color: white;
    border-color: #6750e8;
}
.color-row, .size-row {
    display: flex;
    align-items: center;
    gap: 12px;
}
#colorPicker {
    width: 45px;
    height: 38px;
    border: none;
    background: none;
    cursor: pointer;
}
#colorValue, #sizeValue {
    font-size: 12px;
    color: #777;
}
.presets {
    display: flex;
    gap: 10px;
    margin-top: 14px;
}
.presets button {
    width: 24px;
    height: 24px;
    border-radius: 50%;
    border: 2px solid white;
    outline: 1px solid #ddd;
    cursor: pointer;
}
.presets button:hover {
    transform: scale(1.15);
}
#brushSize {
    width: 100%;
    accent-color: #6750e8;
    cursor: pointer;
}
.action-btn {
    display: block;
    width: 100%;
    padding: 11px;
    margin-bottom: 10px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
    background: #f1f0f9;
    color: #555;
}
.action-btn:hover {
    opacity: 0.85;
}
.danger {
    background: #fff0f0;
    color: #e54848;
}
.primary {
    background: #6750e8;
    color: white;
}
.workspace {
    min-width: 0;
}
.canvas-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
}
.canvas-heading h2 {
    font-size: 20px;
}
.canvas-heading p {
    font-size: 12px;
    color: #999;
    margin-top: 6px;
}
.canvas-label {
    background: #f2f0ff;
    color: #6750e8;
    padding: 8px 12px;
    border-radius: 20px;
    font-size: 11px;
}
.canvas-container {
    width: 100%;
    border: 2px dashed #d8d4ef;
    border-radius: 10px;
    overflow: hidden;
    background: white;
}
canvas {
    display: block;
    width: 100%;
    height: 500px;
    cursor: crosshair;
    touch-action: none;
}
.hint {
    text-align: center;
    color: #999;
    font-size: 12px;
    margin-top: 17px;
}
footer {
    text-align: center;
    padding: 20px;
    color: #999;
    font-size: 12px;
}
@media (max-width: 800px) {
    .container {
        grid-template-columns: 1fr;
    }
    .toolbar {
        order: 2;
    }
    .workspace {
        order: 1;
    }
}
@media (max-width: 500px) {
    .header {
        padding: 15px;
    }
    .status {
        display: none;
    }
    .canvas-heading {
        align-items: flex-start;
        gap: 10px;
    }
    canvas {
        height: 350px;
    }
}
```

### script.js
```javascript
const canvas = document.getElementById("drawingCanvas");
const ctx = canvas.getContext("2d");
const colorPicker = document.getElementById("colorPicker");
const brushSize = document.getElementById("brushSize");
const colorValue = document.getElementById("colorValue");
const sizeValue = document.getElementById("sizeValue");
let currentTool = "freehand";
let currentColor = "#6750e8";
let currentSize = 5;
let isDrawing = false;
let startX = 0;
let startY = 0;
let snapshot = null;
let history = [];
let shapes = [];
const canvasWidth = 800;
const canvasHeight = 500;
// Set canvas resolution for crisp drawing
function setupCanvas() {
    const rect = canvas.getBoundingClientRect();
    const dpr = window.devicePixelRatio || 1;
    canvas.width = Math.round(rect.width * dpr);
    canvas.height = Math.round(rect.height * dpr);
    ctx.setTransform(
        canvas.width / canvasWidth, 0,
        0, canvas.height / canvasHeight,
        0, 0
    );
    redraw();
}
// Store drawing history
function saveHistory() {
    history.push(JSON.stringify(shapes));
    if (history.length > 50) {
        history.shift();
    }
}
// Draw all stored shapes
function redraw() {
    ctx.clearRect(0, 0, canvasWidth, canvasHeight);
    shapes.forEach(shape => {
        drawShape(shape);
    });
}
// Draw individual shapes
function drawShape(shape) {
    ctx.beginPath();
    ctx.strokeStyle = shape.color;
    ctx.lineWidth = shape.size;
    ctx.lineCap = "round";
    ctx.lineJoin = "round";
    if (shape.tool === "freehand") {
        if (!shape.points || shape.points.length === 0) return;
        ctx.moveTo(shape.points[0].x, shape.points[0].y);
        shape.points.forEach(point => {
            ctx.lineTo(point.x, point.y);
        });
        ctx.stroke();
    }
    else if (shape.tool === "line") {
        ctx.moveTo(shape.x1, shape.y1);
        ctx.lineTo(shape.x2, shape.y2);
        ctx.stroke();
    }
    else if (shape.tool === "rectangle") {
        ctx.strokeRect(
            shape.x1,
            shape.y1,
            shape.x2 - shape.x1,
            shape.y2 - shape.y1
        );
    }
    else if (shape.tool === "circle") {
        const radius = Math.hypot(
            shape.x2 - shape.x1,
            shape.y2 - shape.y1
        );
        ctx.arc(shape.x1, shape.y1, radius, 0, Math.PI * 2);
        ctx.stroke();
    }
    else if (shape.tool === "eraser") {
        if (!shape.points || shape.points.length === 0) return;
        ctx.save();
        ctx.globalCompositeOperation = "destination-out";
        ctx.moveTo(shape.points[0].x, shape.points[0].y);
        shape.points.forEach(point => {
            ctx.lineTo(point.x, point.y);
        });
        ctx.lineWidth = shape.size;
        ctx.stroke();
        ctx.restore();
    }
}
// Get correct mouse/touch position
function getPosition(event) {
    const rect = canvas.getBoundingClientRect();
    return {
        x: ((event.clientX - rect.left) / rect.width) * canvasWidth,
        y: ((event.clientY - rect.top) / rect.height) * canvasHeight
    };
}
// Select drawing tool
document.querySelectorAll(".tool").forEach(button => {
    button.addEventListener("click", () => {
        document.querySelectorAll(".tool").forEach(btn => {
            btn.classList.remove("active");
        });
        button.classList.add("active");
        currentTool = button.dataset.tool;
        canvas.style.cursor =
            currentTool === "eraser" ? "cell" : "crosshair";
    });
});
// Change drawing color
colorPicker.addEventListener("input", () => {
    currentColor = colorPicker.value;
    colorValue.textContent = currentColor.toUpperCase();
});
// Preset colors
document.querySelectorAll(".presets button").forEach(button => {
    button.addEventListener("click", () => {
        currentColor = button.dataset.color;
        colorPicker.value = currentColor;
        colorValue.textContent = currentColor.toUpperCase();
    });
});
// Change brush size
brushSize.addEventListener("input", () => {
    currentSize = Number(brushSize.value);
    sizeValue.textContent = currentSize + " px";
});
// Start drawing
canvas.addEventListener("pointerdown", event => {
    event.preventDefault();
    canvas.setPointerCapture(event.pointerId);
    const pos = getPosition(event);
    isDrawing = true;
    startX = pos.x;
    startY = pos.y;
    saveHistory();
    snapshot = [...shapes];
    if (currentTool === "freehand" ||
        currentTool === "eraser") {
        shapes.push({
            tool: currentTool,
            color: currentColor,
            size: currentSize,
            points: [pos]
        });
    }
});
// While drawing
canvas.addEventListener("pointermove", event => {
    if (!isDrawing) return;
    const pos = getPosition(event);
    if (currentTool === "freehand" ||
        currentTool === "eraser") {
        const lastShape = shapes[shapes.length - 1];
        lastShape.points.push(pos);
        redraw();
        return;
    }
    // Preview geometric shapes
    redraw();
    drawShape({
        tool: currentTool,
        color: currentColor,
        size: currentSize,
        x1: startX,
        y1: startY,
        x2: pos.x,
        y2: pos.y
    });
});
// Finish drawing
function stopDrawing(event) {
    if (!isDrawing) return;
    isDrawing = false;
    if (currentTool !== "freehand" &&
        currentTool !== "eraser") {
        const pos = getPosition(event);
        shapes.push({
            tool: currentTool,
            color: currentColor,
            size: currentSize,
            x1: startX,
            y1: startY,
            x2: pos.x,
            y2: pos.y
        });
    }
    redraw();
}
canvas.addEventListener("pointerup", stopDrawing);
canvas.addEventListener("pointercancel", stopDrawing);
// Undo last drawing
document.getElementById("undoBtn").addEventListener("click", () => {
    if (history.length === 0) return;
    shapes = JSON.parse(history.pop());
    redraw();
});
// Clear canvas
document.getElementById("clearBtn").addEventListener("click", () => {
    if (shapes.length === 0) return;
    saveHistory();
    shapes = [];
    redraw();
});
// Download drawing
document.getElementById("downloadBtn").addEventListener("click", () => {
    const output = document.createElement("canvas");
    output.width = canvasWidth;
    output.height = canvasHeight;
    const outputCtx = output.getContext("2d");
    outputCtx.fillStyle = "#ffffff";
    outputCtx.fillRect(0, 0, canvasWidth, canvasHeight);
    // Render drawing onto white background
    const originalCanvas = document.createElement("canvas");
    originalCanvas.width = canvasWidth;
    originalCanvas.height = canvasHeight;
    const originalCtx = originalCanvas.getContext("2d");
    shapes.forEach(shape => {
        originalCtx.beginPath();
        originalCtx.lineCap = "round";
        originalCtx.lineJoin = "round";
        originalCtx.lineWidth = shape.size;
        originalCtx.strokeStyle = shape.color;
        if (shape.tool === "freehand") {
            if (!shape.points.length) return;
            originalCtx.moveTo(
                shape.points[0].x,
                shape.points[0].y
            );
            shape.points.forEach(p => {
                originalCtx.lineTo(p.x, p.y);
            });
            originalCtx.stroke();
        }
        if (shape.tool === "line") {
            originalCtx.moveTo(shape.x1, shape.y1);
            originalCtx.lineTo(shape.x2, shape.y2);
            originalCtx.stroke();
        }
        if (shape.tool === "rectangle") {
            originalCtx.strokeRect(
                shape.x1, shape.y1,
                shape.x2 - shape.x1,
                shape.y2 - shape.y1
            );
        }
        if (shape.tool === "circle") {
            originalCtx.arc(
                shape.x1,
                shape.y1,
                Math.hypot(
                    shape.x2 - shape.x1,
                    shape.y2 - shape.y1
                ),
                0,
                Math.PI * 2
            );
            originalCtx.stroke();
        }
        if (shape.tool === "eraser") {
            originalCtx.save();
            originalCtx.globalCompositeOperation = "destination-out";
            originalCtx.moveTo(
                shape.points[0].x,
                shape.points[0].y
            );
            shape.points.forEach(p => {
                originalCtx.lineTo(p.x, p.y);
            });
            originalCtx.stroke();
            originalCtx.restore();
        }
    });
    outputCtx.drawImage(originalCanvas, 0, 0);
    const link = document.createElement("a");
    link.download = "my-drawing.png";
    link.href = output.toDataURL("image/png");
    link.click();
});
// Initial setup
setupCanvas();
```


## OUTPUT
<img width="1910" height="1028" alt="image" src="https://github.com/user-attachments/assets/18cb4d68-5ebb-4297-8b46-031b85621fee" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
