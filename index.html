<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Integration Calculator & Animation</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f4f7f6;
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        .container {
            background-color: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            max-width: 700px;
            width: 100%;
        }
        h2 { text-align: center; color: #333; margin-top: 0; }
        .input-group {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
            gap: 15px;
            margin-bottom: 20px;
        }
        label { font-weight: bold; font-size: 0.9rem; color: #555; }
        input {
            width: 100%;
            padding: 8px;
            margin-top: 5px;
            border: 1px solid #ccc;
            border-radius: 6px;
            box-sizing: border-box;
        }
        button {
            width: 100%;
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px;
            font-size: 1rem;
            border-radius: 6px;
            cursor: pointer;
            transition: background 0.2s;
        }
        button:hover { background-color: #0056b3; }
        .result {
            margin-top: 20px;
            padding: 15px;
            background-color: #e9ecef;
            border-radius: 6px;
            font-size: 1.1rem;
            text-align: center;
            font-weight: bold;
            color: #212529;
        }
        canvas { margin-top: 20px; max-height: 350px; }
    </style>
</head>
<body>

<div class="container">
    <h2>Interactive Integration Calculator</h2>
    <p style="text-align:center; color:#666; font-size:0.9rem;">Function: <em>f(x) = ax² + bx + c</em></p>
    
    <div class="input-group">
        <div>
            <label>Value a</label>
            <input type="number" id="valA" value="1">
        </div>
        <div>
            <label>Value b</label>
            <input type="number" id="valB" value="-2">
        </div>
        <div>
            <label>Value c</label>
            <input type="number" id="valC" value="4">
        </div>
        <div>
            <label>Lower Boundary (x1)</label>
            <input type="number" id="limitA" value="2">
        </div>
        <div>
            <label>Upper Boundary (x2)</label>
            <input type="number" id="limitB" value="4">
        </div>
    </div>

    <button onclick="calculateAndAnimate()">Calculate & Plot Graph</button>

    <div class="result" id="resultDisplay">
        Area Under Curve: Click Calculate
    </div>

    <canvas id="myChart"></canvas>
</div>

<script>
let myChart = null;

function calculateAndAnimate() {
    const a = parseFloat(document.getElementById('valA').value);
    const b = parseFloat(document.getElementById('valB').value);
    const c = parseFloat(document.getElementById('valC').value);
    const x1 = parseFloat(document.getElementById('limitA').value);
    const x2 = parseFloat(document.getElementById('limitB').value);

    if (x1 >= x2) {
        alert("Lower boundary must be strictly less than the upper boundary!");
        return;
    }

    // Mathematical Integration logic: 
    // Integral of ax^2 + bx + c is (a/3)x^3 + (b/2)x^2 + cx
    const integrate = (x) => (a / 3) * Math.pow(x, 3) + (b / 2) * Math.pow(x, 2) + c * x;
    const finalArea = integrate(x2) - integrate(x1);

    document.getElementById('resultDisplay').innerHTML = `Calculated Area: ${finalArea.toFixed(4)} units²`;

    // Generate graph points
    const labels = [];
    const dataPoints = [];
    const fillColors = [];

    const padding = (x2 - x1) * 0.5; 
    const startX = x1 - padding;
    const endX = x2 + padding;
    const steps = 100;
    const stepSize = (endX - startX) / steps;

    for (let i = 0; i <= steps; i++) {
        let currentX = startX + (i * stepSize);
        let currentY = (a * currentX * currentX) + (b * currentX) + c;
        
        labels.push(currentX.toFixed(2));
        dataPoints.push(currentY);

        // Highlight/shade only the area inside boundaries
        if (currentX >= x1 && currentX <= x2) {
            fillColors.push('rgba(0, 123, 255, 0.3)'); 
        } else {
            fillColors.push('rgba(0, 0, 0, 0)');
        }
    }

    // Chart.js rendering/updating
    if (myChart !== null) {
        myChart.destroy();
    }

    const ctx = document.getElementById('myChart').getContext('2d');
    myChart = new Chart(ctx, {
        type: 'line',
        data: {
            labels: labels,
            datasets: [{
                label: `f(x) = ${a}x² + (${b})x + ${c}`,
                data: dataPoints,
                borderColor: '#007bff',
                borderWidth: 3,
                pointRadius: 0,
                fill: true,
                backgroundColor: fillColors,
                segment: {
                    backgroundColor: ctx => {
                        let xVal = parseFloat(labels[ctx.p0DataIndex]);
                        if (xVal >= x1 && xVal <= x2) return 'rgba(0, 123, 255, 0.25)';
                        return 'transparent';
                    }
                },
                tension: 0.1
            }]
        },
        options: {
            responsive: true,
            plugins: { legend: { display: true } },
            scales: {
                x: { title: { display: true, text: 'X Axis' }, ticks: { maxTicksLimit: 10 } },
                y: { title: { display: true, text: 'Y Axis' } }
            }
        }
    });
}

// Auto-run on start
window.onload = calculateAndAnimate;
</script>

</body>
</html>
