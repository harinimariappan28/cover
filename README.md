# Ex.06 Book Front Cover Page Design
## Date:

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Your Life Needs To Be Colored By You</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: #e8dce9;
    font-family: Georgia, serif;
    padding: 30px;
}

.book {
    width: 390px;
    min-height: 570px;
    position: relative;
    overflow: hidden;
    padding: 35px 25px;
    text-align: center;
    border: 9px solid #fff5d9;
    outline: 2px dashed #b58b9e;
    outline-offset: -17px;
    background:
      radial-gradient(circle at 15% 15%, #fff2b5 0 5%, transparent 6%),
      radial-gradient(circle at 85% 80%, #f8cbd7 0 8%, transparent 9%),
      linear-gradient(145deg, #f8d8d8, #f6e5bd, #d9e7d0, #e4d6f3);
    box-shadow: 15px 18px 35px #9d829d;
}

.top {
    font-size: 13px;
    letter-spacing: 4px;
    color: #815b70;
    margin-top: 5px;
}

.decor {
    font-size: 27px;
    margin: 15px;
}

h1 {
    font-size: 43px;
    line-height: 1.13;
    color: #79536b;
    text-shadow: 2px 3px #fff4cf;
    margin: 12px 0;
    font-weight: normal;
}

h1 span {
    color: #b56d83;
    font-style: italic;
}

.subtitle {
    color: #806579;
    font-size: 13px;
    letter-spacing: 2px;
    margin-top: 15px;
}

.logo {
    width: 135px;
    height: 135px;
    border-radius: 50%;
    border: 5px solid #fff9e7;
    outline: 2px dashed #a97c91;
    margin: 20px auto;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
    background: #fff0db;
}

.logo img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.upload {
    font-size: 12px;
    color: #806579;
    margin: 8px;
    cursor: pointer;
}

.upload input {
    width: 170px;
    font-size: 10px;
}

.bottom {
    position: absolute;
    bottom: 35px;
    left: 0;
    width: 100%;
    color: #79536b;
    letter-spacing: 3px;
    font-size: 12px;
}

.flower {
    position: absolute;
    font-size: 38px;
}

.f1 { top: 110px; left: 18px; }
.f2 { top: 120px; right: 18px; }
.f3 { bottom: 105px; left: 25px; }
.f4 { bottom: 100px; right: 25px; }

button {
    margin-top: 25px;
    padding: 12px 25px;
    background: #9c718e;
    border: none;
    color: white;
    border-radius: 25px;
    cursor: pointer;
    font-size: 14px;
}

@media print {
    body { background: white; }
    button, .upload { display: none; }
    .book { box-shadow: none; }
}
</style>
</head>

<body>

<div>
<div class="book">

    <div class="top">✦ A LITTLE BOOK OF MAGIC ✦</div>

    <div class="decor">🌷 🦋 ✨</div>

    <h1>
        YOUR LIFE<br>
        NEEDS TO BE<br>
        <span>COLORED</span><br>
        BY YOU
    </h1>

    <div class="subtitle">
        A CANVAS THAT BELONGS TO YOU
    </div>

    <div class="logo">
    <img src="myphoto.png" alt="My Face Logo">
</div>
    <label class="upload">
        Add your face logo:
        <input type="file" accept="image/*"
        onchange="uploadLogo(event)">
    </label>

    <div class="decor">🌼 ⋆｡°✩ 🌸</div>

    <div class="flower f1">🌻</div>
    <div class="flower f2">🦋</div>
    <div class="flower f3">🌷</div>
    <div class="flower f4">🌼</div>

    <div class="bottom">
        ✧ DREAM • CREATE • BLOOM ✧
    </div>

</div>

<center>
<button onclick="window.print()">Print Book Cover ✨</button>
</center>
</div>

<script>
function uploadLogo(event) {
    const file = event.target.files[0];

    if (file) {
        const reader = new FileReader();

        reader.onload = function(e) {
            document.getElementById("faceLogo").src =
                e.target.result;

            document.getElementById("faceLogo").style.display =
                "block";

            document.getElementById("placeholder").style.display =
                "none";
        };

        reader.readAsDataURL(file);
    }
}
</script>

</body>
</html>



## OUTPUT:
<img width="463" height="737" alt="Screenshot 2026-12-07 124925" src="https://github.com/user-attachments/assets/d1162111-383b-4653-b13b-0b0a3efa7187" />


## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
