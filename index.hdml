<!DOCTYPE html>
<html>
<head>
    <title>Smart Attendance System</title>
    <style>
        body {
            font-family: Arial;
            background: #f4f4f4;
            text-align: center;
        }
        table {
            margin: auto;
            border-collapse: collapse;
            width: 80%;
            background: white;
        }
        th, td {
            border: 1px solid black;
            padding: 10px;
        }
        th {
            background: #333;
            color: white;
        }
        input {
            padding: 5px;
            margin: 5px;
        }
        button {
            padding: 8px 15px;
            background: green;
            color: white;
            border: none;
        }
    </style>
</head>

<body>

<h2>Smart Attendance with Leave Prediction</h2>

<input type="text" id="name" placeholder="Student Name">
<input type="text" id="roll" placeholder="Roll Number">
<input type="number" id="attendance" placeholder="Attendance %">
<button onclick="addStudent()">Add</button>

<br><br>

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Roll Number</th>
            <th>Attendance %</th>
            <th>Leave Prediction</th>
        </tr>
    </thead>
    <tbody id="tableBody"></tbody>
</table>

<script>
function predictLeave(attendance) {
    if (attendance >= 85) return "Safe (Can take leave)";
    else if (attendance >= 75) return "Moderate (Careful)";
    else return "Risk (Don't take leave)";
}

function addStudent() {
    let name = document.getElementById("name").value;
    let roll = document.getElementById("roll").value;
    let attendance = document.getElementById("attendance").value;

    if (!name || !roll || !attendance) {
        alert("Please fill all fields");
        return;
    }

    let prediction = predictLeave(attendance);

    let row = `<tr>
        <td>${name}</td>
        <td>${roll}</td>
        <td>${attendance}%</td>
        <td>${prediction}</td>
    </tr>`;

    document.getElementById("tableBody").innerHTML += row;

    // Clear inputs
    document.getElementById("name").value = "";
    document.getElementById("roll").value = "";
    document.getElementById("attendance").value = "";
}
</script>

</body>
</html>
