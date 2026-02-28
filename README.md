# Gold-Macro-Radar
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Gold Quant Terminal</title>
<script src="https://s3.tradingview.com/tv.js"></script>
<style>
body {
    background-color: #0d0d0d;
    color: #ffffff;
    font-family: Arial, sans-serif;
}

h1 {
    color: #ff9900;
}

.container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
    padding: 20px;
}

.card {
    background-color: #1a1a1a;
    padding: 15px;
    border-radius: 6px;
}

.score-box {
    font-size: 22px;
    font-weight: bold;
}

.bullish { color: #00ff88; }
.bearish { color: #ff4444; }
.neutral { color: #ffaa00; }

</style>
</head>

<body>

<h1>🟠 GOLD QUANT MACRO TERMINAL</h1>

<div class="container">

<div class="card">
<h2>XAUUSD</h2>
<div id="gold_chart"></div>
</div>

<div class="card">
<h2>DXY</h2>
<div id="dxy_chart"></div>
</div>

<div class="card">
<h2>VIX</h2>
<div id="vix_chart"></div>
</div>

<div class="card">
<h2>US10Y</h2>
<div id="us10y_chart"></div>
</div>

<div class="card">
<h2>Macro Factor Inputs</h2>

Dollar Score (-5 to +5): <input type="number" id="dollar" value="0"><br><br>
Yield Score (-5 to +5): <input type="number" id="yield" value="0"><br><br>
Inflation Score (-5 to +5): <input type="number" id="inflation" value="0"><br><br>
Fed Tone Score (-5 to +5): <input type="number" id="fed" value="0"><br><br>
Geo Risk Score (-5 to +5): <input type="number" id="geo" value="0"><br><br>

<button onclick="calculate()">Calculate Bias</button>

</div>

<div class="card">
<h2>Gold Bias Engine</h2>
<div class="score-box" id="result">Waiting for input...</div>
</div>

</div>

<script>

// TradingView Charts
new TradingView.widget({
    container_id: "gold_chart",
    symbol: "OANDA:XAUUSD",
    interval: "15",
    theme: "dark",
    width: "100%",
    height: 300
});

new TradingView.widget({
    container_id: "dxy_chart",
    symbol: "TVC:DXY",
    interval: "60",
    theme: "dark",
    width: "100%",
    height: 300
});

new TradingView.widget({
    container_id: "vix_chart",
    symbol: "TVC:VIX",
    interval: "60",
    theme: "dark",
    width: "100%",
    height: 300
});

new TradingView.widget({
    container_id: "us10y_chart",
    symbol: "TVC:US10Y",
    interval: "60",
    theme: "dark",
    width: "100%",
    height: 300
});

// Quant Engine
function calculate() {

let dollar = parseInt(document.getElementById("dollar").value) * 0.30;
let yieldScore = parseInt(document.getElementById("yield").value) * 0.25;
let inflation = parseInt(document.getElementById("inflation").value) * 0.15;
let fed = parseInt(document.getElementById("fed").value) * 0.10;
let geo = parseInt(document.getElementById("geo").value) * 0.10;

let total = dollar + yieldScore + inflation + fed + geo;

let result = document.getElementById("result");

if (total > 2) {
    result.innerHTML = "🟢 BULLISH STRUCTURE (" + total.toFixed(2) + ")";
    result.className = "score-box bullish";
}
else if (total < -2) {
    result.innerHTML = "🔴 BEARISH STRUCTURE (" + total.toFixed(2) + ")";
    result.className = "score-box bearish";
}
else {
    result.innerHTML = "🟡 NEUTRAL STRUCTURE (" + total.toFixed(2) + ")";
    result.className = "score-box neutral";
}

}

</script>

</body>
</html>
