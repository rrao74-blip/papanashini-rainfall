
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Papanashini Rainfall Monitoring</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #eef4f8;
  color: #173047;
}
header {
  background: linear-gradient(135deg,#073b59,#087f8c);
  color: white;
  padding: 30px 15px;
  text-align: center;
}
h1 { font-size: 25px; margin: 0; }
h2 { font-size: 19px; }
main { max-width: 1100px; margin: auto; padding: 15px; }
.card {
  background: white;
  border-radius: 12px;
  padding: 18px;
  margin-bottom: 15px;
  box-shadow: 0 3px 12px #0000000d;
}
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(140px,1fr));
  gap: 12px;
}
.metric { font-size: 28px; font-weight: bold; color: #087f8c; }
.scroll { overflow-x: auto; }
table {
  width: 100%;
  border-collapse: collapse;
  font-size: 13px;
  white-space: nowrap;
}
th { background: #073b59; color: white; }
th,td { padding: 12px 8px; text-align: center; border-bottom: 1px solid #ddd; }
td:first-child { text-align: left; }
tr:nth-child(even) { background: #f5f9fc; }
button {
  background: #087f8c;
  color: white;
  padding: 12px 18px;
  border: 0;
  border-radius: 7px;
  cursor: pointer;
  margin: 4px;
}
.whatsapp { background: #168447; }
.warning { color: #a45c00; background: #fff3d4; }
.alert { color: #a90000; background: #ffe4e4; }
.normal { color: #167342; }
footer { text-align: center; padding: 20px; font-size: 12px; }
small { line-height: 1.6; }
</style>
</head>
<body>

<header>
<h1>PAPANASHINI RIVER CATCHMENT</h1>
<p>Rainfall Monitoring Dashboard</p>
<p>Kurkalu Dam | Kaup Water Supply | Udupi District</p>
</header>

<main>

<div class="card">
<strong id="updated">Loading rainfall forecast...</strong>
<p id="status">Connecting to weather data service.</p>
<button onclick="loadData()">Refresh Forecast</button>
<button class="whatsapp" onclick="share()">Share on WhatsApp</button>
</div>

<div class="grid">
<div class="card">
<small>Today's Forecast Maximum</small>
<div class="metric" id="today">--</div>
</div>
<div class="card">
<small>Next 7 Days Maximum Total</small>
<div class="metric" id="weekly">--</div>
</div>
<div class="card">
<small>Rainfall Alert</small>
<div class="metric" id="risk">--</div>
</div>
</div>

<div class="card">
<h2>Location-wise Rainfall Forecast</h2>
<div class="scroll">
<table>
<thead>
<tr>
<th>Location</th>
<th>Today (mm)</th>
<th>Rain Chance</th>
<th>3 Days (mm)</th>
<th>7 Days (mm)</th>
<th>Alert</th>
</tr>
</thead>
<tbody id="locations"></tbody>
</table>
</div>
</div>

<div class="card">
<h2>7-Day Regional Rainfall Forecast</h2>
<div class="scroll">
<table>
<thead>
<tr>
<th>Date</th>
<th>Rainfall (mm)</th>
<th>Probability</th>
</tr>
</thead>
<tbody id="forecast"></tbody>
</table>
</div>
</div>

<div class="card">
<h2>Kurkalu Dam – Water Supply Assessment</h2>
<p id="assessment">Awaiting forecast data.</p>
<p>Observed rainfall: Not available.</p>
<p>Actual dam water level: Not available.</p>
<p>Actual inflow: Not available.</p>
</div>

<div class="card">
<h2>Rainfall Alert Criteria</h2>
<p class="normal">Below screening threshold: Less than 10 mm/day and less than 25 mm over 3 days.</p>
<p class="warning">Rainfall watch: 10 mm or more in one day, or 25 mm or more over 3 days.</p>
<p>These are provisional monitoring thresholds, not official flood warnings.</p>
</div>

<div class="card">
<h2>Weather Data Sources</h2>
<p><a href="https://mausam.imd.gov.in/">India Meteorological Department</a></p>
<p><a href="https://ksndmc.org/">KSNDMC Karnataka</a></p>
<p><a href="https://open-meteo.com/">Open-Meteo Forecast API</a></p>
<small>
This dashboard uses regional model forecasts from
an approximate Udupi-area reference point.
Individual village coordinates and catchment boundaries
require verification. Regional proxy forecasts are
not measured village rainfall.
</small>
</div>

</main>

<footer>
Papanashini Catchment Rainfall Monitoring<br>
Kurkalu Dam – Kaup Water Supply Scheme<br>
Independent monitoring dashboard
</footer>

<script>

const villages = [
"Kurkalu Dam",
"Manipura",
"Dindottu",
"Belle",
"Attinje Belle",
"Padubelle",
"Moodubelle",
"Ankudru",
"Mattar",
"Kabyadi"
];

// Approximate regional reference point.
// Replace with verified village coordinates
// before using location-specific forecasts.
const latitude = 13.30;
const longitude = 74.82;

let shareText = "";

async function loadData() {

document.getElementById("status").textContent =
"Fetching latest forecast...";

try {

const url =
"https://api.open-meteo.com/v1/forecast" +
"?latitude=" + latitude +
"&longitude=" + longitude +
"&daily=precipitation_sum,precipitation_probability_max" +
"&timezone=Asia%2FKolkata&forecast_days=7";

const response = await fetch(url);

if (!response.ok) throw new Error("Weather API unavailable");

const data = await response.json();
const daily = data.daily;
const rain = daily.precipitation_sum;
const probability = daily.precipitation_probability_max;

if (!rain || rain.length < 7 ||
rain.some(v => v === null || !Number.isFinite(v))) {
throw new Error("Incomplete forecast");
}

const total3 = rain.slice(0,3).reduce((a,b)=>a+b,0);
const total7 = rain.reduce((a,b)=>a+b,0);

const watch = Math.max(...rain.slice(0,3)) >= 10 || total3 >= 25;

document.getElementById("today").textContent =
rain[0].toFixed(1) + " mm";

document.getElementById("weekly").textContent =
total7.toFixed(1) + " mm";

document.getElementById("risk").textContent =
watch ? "Watch" : "Low";

document.getElementById("locations").innerHTML =
villages.map(name => `
<tr>
<td>${name} *</td>
<td>${rain[0].toFixed(1)}</td>
<td>${probability[0] ?? "N/A"}${probability[0] == null ? "" : "%"}</td>
<td>${total3.toFixed(1)}</td>
<td>${total7.toFixed(1)}</td>
<td class="${watch ? "warning" : "normal"}">
${watch ? "Watch" : "Low"}
</td>
</tr>`).join("");

document.getElementById("forecast").innerHTML =
daily.time.map((date,i)=>`
<tr>
<td>${date}</td>
<td>${rain[i].toFixed(1)}</td>
<td>${probability[i] ?? "N/A"}${probability[i] == null ? "" : "%"}</td>
</tr>`).join("");

document.getElementById("assessment").textContent =
watch
? "Rainfall screening threshold exceeded. Monitor upstream rainfall, river flow and dam levels. Actual inflow cannot be predicted from this forecast alone."
: "Regional rainfall is below the screening threshold for the next three days. Continue monitoring dam storage and water demand.";

document.getElementById("updated").textContent =
"Last retrieved: " +
new Date().toLocaleString("en-IN",{
timeZone:"Asia/Kolkata"
});

document.getElementById("status").textContent =
"* All villages currently display the same regional proxy forecast, not individual station data.";

shareText =
"PAPANASHINI RAINFALL UPDATE\n" +
"Kurkalu Dam - Kaup WSS\n\n" +
"Regional forecast\n" +
"Today: " + rain[0] + " mm\n" +
"Next 3 days: " + total3.toFixed(1) + " mm\n" +
"Next 7 days: " + total7.toFixed(1) + " mm\n" +
"Alert: " + (watch ? "Rainfall Watch" : "Below threshold") +
"\nSource: Open-Meteo\n" +
"Forecast only, not observed rainfall.\n\n" +
window.location.href;

} catch(error) {

document.getElementById("status").textContent =
"Forecast unavailable. Please try again later.";

document.getElementById("today").textContent = "--";
document.getElementById("weekly").textContent = "--";
document.getElementById("risk").textContent = "--";
document.getElementById("locations").innerHTML = "";
document.getElementById("forecast").innerHTML = "";
document.getElementById("assessment").textContent =
"Forecast unavailable. No assessment possible.";
shareText = "";

}

}

function share() {
window.open(
"https://wa.me/?text=" +
encodeURIComponent(shareText || window.location.href),
"_blank"
);
}

loadData();

// Refresh every 30 minutes while the page is open.
setInterval(loadData, 1800000);

</script>
</body>
</html>
