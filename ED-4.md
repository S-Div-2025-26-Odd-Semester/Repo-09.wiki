<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Product Architecture Activities</title>
<style>
  body {
    font-family: Arial, sans-serif;
    margin: 30px;
    background-color: #f9f9f9;
  }
  h2 {
    text-align: center;
    color: #333;
  }
  table {
    width: 90%;
    border-collapse: collapse;
    margin: 20px auto;
    background-color: #fff;
  }
  th, td {
    border: 1px solid #666;
    padding: 10px;
    text-align: center;
  }
  th {
    background-color: #e0e0e0;
  }
  caption {
    caption-side: top;
    font-weight: bold;
    font-size: 1.1em;
    margin-bottom: 8px;
  }
</style>
</head>
<body>

<h2>Product Architecture Activities</h2>

<h3>Activity 2 (2.1 & 2.2) - 20 mins</h3>
<p><strong>Activity 2.1:</strong> Functional Clustering</p>
<p><strong>Activity 2.2:</strong> Subsystem List</p>

<table>
  <caption>Subsystem List</caption>
  <tr>
    <th>SL. No.</th>
    <th>Subsystem</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Sensing Unit</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Processing Unit</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Communication and Alert</td>
  </tr>
</table>

<h3>Activity 3 - 15 mins</h3>
<p><strong>Activity 3:</strong> Interaction Details</p>

<!-- Subsystem 1 Interaction -->
<table>
  <caption>Subsystem 1 Interaction with Others</caption>
  <tr>
    <th></th>
    <th>Subsystem 1</th>
    <th>Subsystem 2</th>
    <th>Subsystem 3</th>
  </tr>
  <tr>
    <td>Spatial</td>
    <td>-</td>
    <td>No</td>
    <td>No</td>
  </tr>
  <tr>
    <td>Data</td>
    <td>-</td>
    <td>Yes</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>Material</td>
    <td>-</td>
    <td>No</td>
    <td>No</td>
  </tr>
</table>

<!-- Subsystem 2 Interaction -->
<table>
  <caption>Subsystem 2 Interaction with Others</caption>
  <tr>
    <th></th>
    <th>Subsystem 2</th>
    <th>Subsystem 1</th>
    <th>Subsystem 3</th>
  </tr>
  <tr>
    <td>Spatial</td>
    <td>-</td>
    <td>No</td>
    <td>No</td>
  </tr>
  <tr>
    <td>Data</td>
    <td>-</td>
    <td>Yes</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>Material</td>
    <td>-</td>
    <td>No</td>
    <td>No</td>
  </tr>
</table>

<!-- Subsystem 3 Interaction -->
<table>
  <caption>Subsystem 3 Interaction with Others</caption>
  <tr>
    <th></th>
    <th>Subsystem 3</th>
    <th>Subsystem 1</th>
    <th>Subsystem 2</th>
  </tr>
  <tr>
    <td>Spatial</td>
    <td>-</td>
    <td>No</td>
    <td>No</td>
  </tr>
  <tr>
    <td>Data</td>
    <td>-</td>
    <td>Yes</td>
    <td>Yes</td>
  </tr>
  <tr>
    <td>Material</td>
    <td>-</td>
    <td>No</td>
    <td>No</td>
  </tr>
</table>

</body>
</html>
