<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Students Records</title>

<div class="logos" style="text-align:center; margin-bottom:20px;">
    <img src="c:\Users\kieth\OneDrive\Documents\GradeSystemProject\22b116b1-6391-40cc-a7f2-1c8ee0c23402.jpg" alt="Passi City College Logo" style="width:85px; margin-right:20px;">


    <img src="c:\Users\kieth\OneDrive\Documents\GradeSystemProject\e1980f48-822b-4e06-b8e1-0c0930572d71.jpg" alt="SOICT Logo" style="width:90px;">
</div>

<style>

body{
font-family: Arial, sans-serif;
background:#ffffff;
text-align:center;
}

h1{
font-weight:bold;
}

h2{
color:#760202;
letter-spacing:2px;
}

.container{
background:#b81919;
padding:30px;
border-radius:15px;
width:85%;
margin:auto;
color:white;
}

input{
padding:10px;
border-radius:6px;
border:none;
margin:5px;
width:150px;
}

button{
padding:10px 20px;
background:black;
color:white;
border:none;
border-radius:5px;
cursor:pointer;
}

table{
width:100%;
margin-top:25px;
border-collapse:collapse;
background:white;
color:black;
}

th{
background:#961313;
color:white;
padding:12px;
}

td{
padding:12px;
border:1px solid #fcfcfc;
}

.action-btn{
background:none;
border:none;
cursor:pointer;
color:black;
margin:5px;
}

</style>
</head>

<body>

<h1>STUDENTS RECORDS</h1>
<h2>SCHOOL OF INFORMATION AND COMMUNICATION TECHNOLOGY</h2>

<div class="container">

<input type="text" id="name" placeholder="Student Name">
<input type="number" id="ias" placeholder="IAS 302">
<input type="number" id="sa" placeholder="SA 301">
<input type="number" id="elec3" placeholder="IT ELECTIVE 3">
<input type="number" id="elec4" placeholder="IT ELECTIVE 4">
<input type="number" id="cap" placeholder="SIA 302">

<button onclick="addStudent()">Submit</button>

<table id="studentTable">

<thead>
<tr>
<th>Student Name</th>
<th>IAS 302</th>
<th>SA 301</th>
<th>IT ELEC 3</th>
<th>IT ELEC 4</th>
<th>SIA 302</th>
<th>Average</th>
<th>Actions</th>
</tr>
</thead>

<tbody></tbody>

</table>

</div>

<script>

function addStudent(){

let name=document.getElementById("name").value
let ias=parseFloat(document.getElementById("ias").value)
let sa=parseFloat(document.getElementById("sa").value)
let elec3=parseFloat(document.getElementById("elec3").value)
let elec4=parseFloat(document.getElementById("elec4").value)
let cap=parseFloat(document.getElementById("cap").value)

let average=((ias+sa+elec3+elec4+cap)/5).toFixed(2)

let table=document.getElementById("studentTable").getElementsByTagName("tbody")[0]

let row=table.insertRow()

row.insertCell(0).innerHTML=name
row.insertCell(1).innerHTML=ias
row.insertCell(2).innerHTML=sa
row.insertCell(3).innerHTML=elec3
row.insertCell(4).innerHTML=elec4
row.insertCell(5).innerHTML=cap
row.insertCell(6).innerHTML=average

row.insertCell(7).innerHTML=
`<button class="action-btn" onclick="editRow(this)">Edit</button>
<button class="action-btn" onclick="deleteRow(this)">Delete</button>`

clearInputs()

}

function deleteRow(btn){
let row=btn.parentNode.parentNode
row.remove()
}

function editRow(btn){

let row=btn.parentNode.parentNode

document.getElementById("name").value=row.cells[0].innerHTML
document.getElementById("ias").value=row.cells[1].innerHTML
document.getElementById("sa").value=row.cells[2].innerHTML
document.getElementById("elec3").value=row.cells[3].innerHTML
document.getElementById("elec4").value=row.cells[4].innerHTML
document.getElementById("cap").value=row.cells[5].innerHTML

row.remove()

}

function clearInputs(){

document.getElementById("name").value=""
document.getElementById("ias").value=""
document.getElementById("sa").value=""
document.getElementById("elec3").value=""
document.getElementById("elec4").value=""
document.getElementById("cap").value=""

}

</script>

</body>
</html>
