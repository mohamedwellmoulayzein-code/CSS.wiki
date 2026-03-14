<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Afderk CV</title>

<style>

body{
font-family: Arial;
background:#f4f4f4;
margin:0;
padding:0;
direction:rtl;
}

header{
background:#0a66c2;
color:white;
padding:20px;
text-align:center;
font-size:28px;
}

.container{
max-width:900px;
margin:auto;
background:white;
padding:20px;
margin-top:20px;
border-radius:10px;
}

input,textarea{
width:100%;
padding:10px;
margin:8px 0;
border:1px solid #ccc;
border-radius:6px;
}

button{
background:#0a66c2;
color:white;
border:none;
padding:12px;
margin-top:10px;
width:100%;
font-size:16px;
border-radius:6px;
cursor:pointer;
}

button:hover{
background:#084a8c;
}

.cv-preview{
margin-top:30px;
padding:20px;
border:1px solid #ddd;
}

.cv-name{
font-size:28px;
font-weight:bold;
}

.section{
margin-top:20px;
}

footer{
text-align:center;
padding:20px;
color:#777;
}

</style>

</head>

<body>

<header>
Afderk CV
<br>
منصة إنشاء السيرة الذاتية
</header>

<div class="container">

<h2>أنشئ سيرتك الذاتية</h2>

<input id="name" placeholder="الاسم الكامل">

<input id="job" placeholder="المسمى الوظيفي">

<input id="city" placeholder="المدينة">

<input id="phone" placeholder="رقم الهاتف">

<input id="email" placeholder="البريد الإلكتروني">

<textarea id="about" placeholder="نبذة عنك"></textarea>

<textarea id="skills" placeholder="المهارات"></textarea>

<textarea id="experience" placeholder="الخبرات"></textarea>

<button onclick="generateCV()">إنشاء السيرة الذاتية</button>

<button onclick="downloadPDF()">تحميل PDF</button>

<div class="cv-preview" id="cv">

<div class="cv-name" id="cvname"></div>
<div id="cvjob"></div>

<div class="section">
<h3>معلومات التواصل</h3>
<div id="cvcontact"></div>
</div>

<div class="section">
<h3>نبذة</h3>
<div id="cvabout"></div>
</div>

<div class="section">
<h3>المهارات</h3>
<div id="cvskills"></div>
</div>

<div class="section">
<h3>الخبرات</h3>
<div id="cvexp"></div>
</div>

</div>

</div>

<footer>
© 2026 Afderk CV
</footer>

<script>

function generateCV(){

document.getElementById("cvname").innerText =
document.getElementById("name").value;

document.getElementById("cvjob").innerText =
document.getElementById("job").value;

document.getElementById("cvcontact").innerText =
"المدينة: " + document.getElementById("city").value +
" | الهاتف: " + document.getElementById("phone").value +
" | البريد: " + document.getElementById("email").value;

document.getElementById("cvabout").innerText =
document.getElementById("about").value;

document.getElementById("cvskills").innerText =
document.getElementById("skills").value;

document.getElementById("cvexp").innerText =
document.getElementById("experience").value;

}

function downloadPDF(){

window.print();

}

</script>

</body>
</html>