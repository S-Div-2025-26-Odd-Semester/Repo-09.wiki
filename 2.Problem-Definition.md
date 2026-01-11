<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Team 09 - Health Zone | IV Bag Monitoring System</title>
<style>
  body {
    font-family: "Segoe UI", Arial, sans-serif;
    margin: 30px;
    background-color: #f7f9fc;
    color: #333;
  }
  header {
    text-align: center;
    background-color: #004080;
    color: #fff;
    padding: 20px 10px;
    border-radius: 8px;
    margin-bottom: 25px;
  }
  header h1 {
    margin: 0;
    font-size: 1.8em;
  }
  header h2 {
    margin: 5px 0 0;
    font-weight: 400;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    margin: 25px 0;
    background-color: #fff;
    box-shadow: 0 0 6px rgba(0,0,0,0.1);
  }
  caption {
    caption-side: top;
    font-weight: bold;
    color: #004080;
    font-size: 1.1em;
    margin-bottom: 8px;
  }
  th, td {
    border: 1px solid #ccc;
    padding: 10px 12px;
    text-align: center;
  }
  th {
    background-color: #004080;
    color: #fff;
  }
  tr:nth-child(even) {
    background-color: #f2f6fa;
  }
  .problem-definition {
    background-color: #fff;
    border-left: 5px solid #004080;
    padding: 20px;
    box-shadow: 0 0 6px rgba(0,0,0,0.1);
    margin-top: 40px;
  }
  .problem-definition h3 {
    color: #004080;
    margin-top: 0;
  }
</style>
</head>
<body>

<header>
  <h1>TEAM Number-09</h1>
  <h2>HEALTH ZONE</h2>
</header>

<table>
  <caption>IV Bag Monitoring System – Questions and Answers</caption>
  <tr>
    <th>Sl. No.</th>
    <th>Questions</th>
    <th>Answers</th>
    <th>Objective</th>
    <th>Function</th>
    <th>Constraint</th>
  </tr>

  <tr><td>1</td><td>What is the purpose of IV bag monitoring system?</td><td>To ensure continuous and safe fluid delivery to patients.</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>2</td><td>Which sensor measures weight?</td><td>A load cell sensor is used to measure the weight of the IV bag.</td><td>No</td><td>Yes</td><td>No</td></tr>
  <tr><td>3</td><td>Can it detect counterfeit or expired IV fluids?</td><td>Using barcode/RFID scanning, chemical sensors, or optical analysis.</td><td>No</td><td>Yes</td><td>No</td></tr>
  <tr><td>4</td><td>Which sensor works best for IV fluid detection?</td><td>Ultrasonic sensors.</td><td>No</td><td>Yes</td><td>No</td></tr>
  <tr><td>5</td><td>Which IoT protocol suits best for hospital?</td><td>MQTT (Message Queuing Telemetry Transport).</td><td>No</td><td>Yes</td><td>No</td></tr>
  <tr><td>6</td><td>How will the system detect low IV level?</td><td>By using sensors.</td><td>No</td><td>Yes</td><td>No</td></tr>
  <tr><td>7</td><td>What power source will the device use?</td><td>DC Power supply (10V–12V).</td><td>No</td><td>No</td><td>Yes</td></tr>
  <tr><td>8</td><td>What happens if there’s a false alarm — how can it be verified?</td><td>By cross-checking sensor data with a backup sensor or manual inspection.</td><td>No</td><td>Yes</td><td>No</td></tr>
  <tr><td>9</td><td>What platform will display real-time data?</td><td>On mobile app, web dashboard, or cloud platform.</td><td>No</td><td>Yes</td><td>No</td></tr>
  <tr><td>10</td><td>How fast does the system respond?</td><td>Instantly.</td><td>No</td><td>Yes</td><td>No</td></tr>
  <tr><td>11</td><td>Are the alerts effective and non-disruptive?</td><td>Yes, using visual, audible, and mobile notifications.</td><td>Yes</td><td>No</td><td>No</td></tr>
  <tr><td>12</td><td>How does the microcontroller process and filter sensor noise?</td><td>By smoothing raw sensor signals using digital filtering.</td><td>No</td><td>Yes</td><td>No</td></tr>
  <tr><td>13</td><td>What type of actuator or motor is used to move the bottles?</td><td>Stepper or servo motors, or linear actuators.</td><td>No</td><td>Yes</td><td>No</td></tr>
  <tr><td>14</td><td>What mechanisms prevent accidental spillage during shifting?</td><td>By secure clamps, guided rails, and controlled actuators.</td><td>No</td><td>Yes</td><td>No</td></tr>
  <tr><td>15</td><td>What are the maintenance requirements?</td><td>Regular cleaning, calibration, battery check, testing of sensors and alerts.</td><td>No</td><td>No</td><td>Yes</td></tr>
  <tr><td>16</td><td>What parameters can your system measure other than weight/level?</td><td>Flow rate, drip rate, line pressure, temperature, and detect air bubbles.</td><td>No</td><td>Yes</td><td>No</td></tr>
  <tr><td>17</td><td>What safety features are included to prevent system failure?</td><td>Redundant sensors, buzzers, backup power, fail-safe programming.</td><td>No</td><td>Yes</td><td>No</td></tr>
  <tr><td>18</td><td>What programming language is used for coding?</td><td>C/C++ or Python/Arduino.</td><td>No</td><td>No</td><td>Yes</td></tr>
  <tr><td>19</td><td>Can this system work without internet connection?</td><td>Yes, using local communication like Bluetooth.</td><td>No</td><td>No</td><td>Yes</td></tr>
  <tr><td>20</td><td>How is calibration done?</td><td>Using known weights or fluid levels to set sensor reference.</td><td>No</td><td>Yes</td><td>No</td></tr>
</table>

<div class="problem-definition">
  <h3>Problem Definition</h3>
  <p>
    To design an IoT-based IV monitoring system, we need to focus on visual, audible, and alert mechanisms because the main purpose is to ensure
    continuous and safe fluid delivery to patients.
  </p>
  <p>
    The weight of the IV fluid is measured through a load cell sensor. The system works with sensors, and real-time data will be displayed on a
    mobile app, web dashboard, or cloud storage.
  </p>
  <p>
    Actuators are used in the automatic IV bag shifting mechanism, such as stepper motors, servo motors, or linear actuators. Apart from monitoring
    fluid level, it measures flow rate, drip rate, line pressure, temperature, and detects air bubbles.
  </p>
  <p>
    The system operates on a DC power supply and uses C/C++, Python, or Arduino for programming. Maintenance involves regular cleaning,
    calibration, battery checks, and testing of sensors and alerts.
  </p>
</div>

</body>
</html>
