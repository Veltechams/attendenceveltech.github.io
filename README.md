<!DOCTYPE html>
<html>
<head>
  <title>Attendance Calculator with Absents and Overall Percentage</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 30px;
    }
    label, input {
      display: block;
      margin: 10px 0 5px;
      font-size: 16px;
    }
    input {
      padding: 8px;
      width: 220px;
    }
    #result {
      margin-top: 20px;
      font-weight: bold;
      font-size: 18px;
      color: #333;
    }
    button {
      padding: 10px 20px;
      font-size: 16px;
      margin-top: 15px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <h1>Attendance Calculator</h1>

  <label for="totalSessions">Total Sessions Planned:</label>
  <input type="number" id="totalSessions" min="0" placeholder="Enter total sessions planned">

  <label for="conductedSessions">Total Classes Conducted:</label>
  <input type="number" id="conductedSessions" min="0" placeholder="Enter classes conducted so far">

  <label for="presentClasses">Total Classes Attended:</label>
  <input type="number" id="presentClasses" min="0" placeholder="Enter classes attended">

  <button onclick="calculateAttendance()">Calculate</button>

  <div id="result"></div>

  <script>
    function calculateAttendance() {
      const totalPlanned = parseInt(document.getElementById('totalSessions').value);
      const conducted = parseInt(document.getElementById('conductedSessions').value);
      const attended = parseInt(document.getElementById('presentClasses').value);
      const resultDiv = document.getElementById('result');

      if (
        isNaN(totalPlanned) || isNaN(conducted) || isNaN(attended) ||
        totalPlanned <= 0 || conducted < 0 || attended < 0 ||
        conducted > totalPlanned || attended > conducted
      ) {
        resultDiv.innerHTML = "Please enter valid numbers:<br>" +
                              "- Total sessions planned > 0<br>" +
                              "- Conducted classes ≤ Total sessions planned<br>" +
                              "- Attended classes ≤ Conducted classes";
        return;
      }

      const notConducted = totalPlanned - conducted;              // Classes not conducted yet
      const absentClasses = conducted - attended;                  // Classes missed among conducted
      const attendancePercentConducted = ((attended / conducted) * 100).toFixed(2); // Attendance on conducted classes
      const attendancePercentOverall = ((attended / totalPlanned) * 100).toFixed(2); // Overall attendance on total planned

      resultDiv.innerHTML = `
        Total Sessions Planned: ${totalPlanned} <br>
        Classes Conducted: ${conducted} <br>
        Classes Not Conducted Yet: ${notConducted} <br>
        Classes Attended: ${attended} <br>
        Classes Absent (within Conducted): ${absentClasses} <br><br>
        Attendance Percentage (Based on Conducted Classes): ${attendancePercentConducted}% <br>
        Overall Attendance Percentage (Based on Planned Classes): ${attendancePercentOverall}%
      `;
    }
  </script>
</body>
</html>
