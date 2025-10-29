<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TEAM 9 - IV Monitoring System Design</title>
<style>
    body {
        font-family: Arial, sans-serif;
        margin: 40px;
        background: #f8f9fa;
        color: #333;
    }
    h1, h2, h3 {
        text-align: center;
        color: #004080;
    }
    table {
        width: 100%;
        border-collapse: collapse;
        margin: 20px 0;
        background: white;
    }
    th, td {
        border: 1px solid #999;
        padding: 8px 12px;
        text-align: left;
    }
    th {
        background-color: #004080;
        color: white;
    }
    tr:nth-child(even) {
        background: #f2f2f2;
    }
    .center {
        text-align: center;
    }
    .section {
        background: #e6f0ff;
        padding: 10px;
        border-left: 5px solid #004080;
        margin-top: 40px;
    }
    img {
        display: block;
        margin: 20px auto;
        max-width: 80%;
        border: 2px solid #ccc;
    }
</style>
</head>
<body>

<h1>TEAM NUMBER - 9</h1>

<div class="section"><h2>Activity 1 - Function Analysis</h2></div>

<table>
    <tr>
        <th>Serial No.</th>
        <th>Functions from User Perspective</th>
        <th>Functions from Designer Perspective</th>
    </tr>
    <tr><td>1</td><td>See fluid levels</td><td>Ensure accurate sensing</td></tr>
    <tr><td>2</td><td>Check drip speed</td><td>Calibrate sensors</td></tr>
    <tr><td>3</td><td>Prevent excess fluid</td><td>Implement safety limits</td></tr>
    <tr><td>4</td><td>Warn when almost empty</td><td>Reliable alert system</td></tr>
    <tr><td>5</td><td>Track multiple IVs</td><td>Dashboard for multiple devices</td></tr>
    <tr><td>6</td><td>Ensure safe IV fluids</td><td>RFID/barcode verification</td></tr>
    <tr><td>7</td><td>Alerts on phone</td><td>Push notification system</td></tr>
    <tr><td>8</td><td>Easy reading</td><td>Clear UI design</td></tr>
    <tr><td>9</td><td>Adjust alert thresholds</td><td>User-configurable options</td></tr>
    <tr><td>10</td><td>User-friendly interface</td><td>Safety compliance and certification</td></tr>
    <tr><td>11</td><td>Patient ID integration</td><td>Data logging and storage</td></tr>
    <tr><td>12</td><td>Remote monitoring</td><td>Automatic alert system</td></tr>
    <tr><td>13</td><td>Generate performance reports</td><td>Maintenance and calibration alerts</td></tr>
    <tr><td>14</td><td>Detect clots or kinks</td><td>Algorithm to monitor flow obstruction</td></tr>
    <tr><td>15</td><td>Track nurse actions</td><td>Secure logging system</td></tr>
    <tr><td>16</td><td>Track system issues</td><td>Record faults for debugging</td></tr>
    <tr><td>17</td><td>Bag replacement reminder</td><td>Integration with hospital system (EHR)</td></tr>
    <tr><td>18</td><td>Error message display</td><td>Intuitive display</td></tr>
    <tr><td>19</td><td>Power backup system</td><td>Ergonomic mounting system</td></tr>
</table>

<div class="section"><h2>Activity 2 - Function Tree</h2></div>
<p class="center"><i>(Paste your function tree image below)</i></p>
<img src="function_tree_placeholder.jpg" alt="Function Tree Diagram Placeholder">

<div class="section"><h2>Activity 3 - Morphological Chart</h2></div>

<table>
    <tr>
        <th>Serial No.</th>
        <th>Subfunctions</th>
        <th>Means 1</th>
        <th>Means 2</th>
        <th>Means 3</th>
        <th>Means 4</th>
    </tr>
    <tr><td>1</td><td>Detect IV fluid level</td><td>Ultrasonic sensors</td><td>Infrared (IR) sensor</td><td>Weight sensor</td><td>Capacitive sensor</td></tr>
    <tr><td>2</td><td>Power supply</td><td>Battery powered</td><td>AC</td><td>Solar power</td><td>Rechargeable battery</td></tr>
    <tr><td>3</td><td>Calibration method</td><td>Auto calibration</td><td>Manual setup</td><td>Factory pre-calibrated</td><td>App-assisted calibration</td></tr>
    <tr><td>4</td><td>Software interface</td><td>Android app</td><td>iOS app</td><td>Web dashboard</td><td>Embedded system only</td></tr>
    <tr><td>5</td><td>Alert thresholds</td><td>Fixed value</td><td>Adjustable by user</td><td>AI-based adaptive</td><td>Custom per patient type</td></tr>
    <tr><td>6</td><td>Mounting mechanism</td><td>IV pole clip</td><td>Bedside wall mount</td><td>Integrated with IV stand</td><td>Portable strap mount</td></tr>
    <tr><td>7</td><td>Leakage detection</td><td>Pressure drop detection</td><td>Visual sensor</td><td>Moisture sensor</td><td>Weight variation check</td></tr>
</table>

<div class="section"><h2>Concept Design Table</h2></div>

<table>
    <tr>
        <th>Serial No.</th>
        <th>Subfunctions</th>
        <th>Concept 1</th>
        <th>Concept 2</th>
        <th>Concept 3</th>
        <th>Concept 4</th>
    </tr>
    <tr><td>1</td><td>Detect IV fluid</td><td>Ultrasonic sensor</td><td>Weight sensor</td><td>IR sensor</td><td>Capacitive sensor</td></tr>
    <tr><td>2</td><td>Power supply</td><td>Battery powered</td><td>Solar power</td><td>Capacitive sensor</td><td>AC</td></tr>
    <tr><td>3</td><td>Calibration method</td><td>App-assisted calibration</td><td>Factory pre-calibration</td><td>Auto calibration</td><td>Manual calibration</td></tr>
    <tr><td>4</td><td>Software interface</td><td>Web dashboard</td><td>Android app</td><td>iOS app</td><td>Embedded system</td></tr>
    <tr><td>5</td><td>Alert threshold</td><td>AI-based adaptive</td><td>Adjustable by user</td><td>Fixed value</td><td>Per patient type</td></tr>
    <tr><td>6</td><td>Monitoring mechanism</td><td>Integrated with IV stand</td><td>Bedside wall mount</td><td>Portable strap</td><td>IV pole detection</td></tr>
    <tr><td>7</td><td>Leakage problem</td><td>Moisture sensor</td><td>Visual sensor</td><td>Weight variation check</td><td>Pressure drop detection</td></tr>
</table>

</body>
</html>
