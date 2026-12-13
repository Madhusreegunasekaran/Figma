# Ex09 Event Registration Web Application
## Date: 8.12.2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
page1.html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><img class="images" src="img/images-3-1.png" />
<img class="sec-logo" src="img/sec-logo-01as-2048x412-1.png" />
<img class="rectangle" src="img/rectangle-2.svg" />
<div class="text-wrapper" >Register</div>
<div class="div" ></div>
<div class="text-wrapper-2" >LOGIN</div>
<div class="text-wrapper-3" >CULTURAL EVENTS</div></div>
</body>
</html>
globals.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");

* {
    -webkit-font-smoothing: antialiased;
    box-sizing: border-box;
}

html,
body {
    margin: 0px;
    min-height: 100%;
}

/* A blue color as a generic focus style */
button:focus-visible {
    outline: 2px solid #4a90e2 !important;
    outline: -webkit-focus-ring-color auto 5px !important;
}

a {
    text-decoration: none;
}

/* Font styles */

@font-face {
    font-family: "Inter-Regular";
    src: local("Inter-Regular");
}

@font-face {
    font-family: "Kaushan Script-Regular";
    src: local("Kaushan Script-Regular");
}
style.css
.android-medium {
    background-color: #ffffff;
    width: 100%;
    min-width: 700px;
    min-height: 840px;
    position: relative;
}

.android-medium .images {
    position: absolute;
    top: 140px;
    left: 0;
    width: 700px;
    height: 700px;
    aspect-ratio: 1;
    object-fit: cover;
}

.android-medium .sec-logo {
    position: absolute;
    top: 0;
    left: 0;
    width: 700px;
    height: 140px;
    aspect-ratio: 4.97;
    object-fit: cover;
}

.android-medium .rectangle {
    position: absolute;
    top: 712px;
    left: 189px;
    width: 248px;
    height: 56px;
}

.android-medium .text-wrapper {
    position: absolute;
    top: 718px;
    left: 249px;
    width: 188px;
    font-family: "Inter-Regular", Helvetica;
    font-weight: 400;
    color: #000000;
    font-size: 36px;
    letter-spacing: 0;
    line-height: normal;
}

.android-medium .div {
    position: absolute;
    top: 633px;
    left: 217px;
    width: 177px;
    height: 45px;
}

.android-medium .text-wrapper-2 {
    position: absolute;
    top: 634px;
    left: 240px;
    font-family: "Inter-Regular", Helvetica;
    font-weight: 400;
    color: #ffffff;
    font-size: 36px;
    letter-spacing: 0;
    line-height: normal;
}

.android-medium .text-wrapper-3 {
    position: absolute;
    top: 165px;
    left: 35px;
    font-family: "Kaushan Script-Regular", Helvetica;
    font-weight: 400;
    color: #ffffff;
    font-size: 48px;
    text-align: right;
    letter-spacing: 0;
    line-height: normal;
}
page2.html

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1"/>
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css">
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="android-medium">
        <img class="image" src="img/image-2-1.png" />

        <div class="text-wrapper">DJ</div>
        <div class="div">Fashion Show</div>
        <div class="text-wrapper-2">Solo Dance</div>
        <div class="text-wrapper-3">Dancing competition</div>
        <div class="text-wrapper-4">Singing competition</div>
        <div class="text-wrapper-5">CULTURAL EVENTS</div>
        <div class="text-wrapper-6">Group Dance</div>
    </div>

</body>
</html>
globals.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");

* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}

html,
body {
  margin: 0px;
  min-height: 100%;
}

/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}

a {
  text-decoration: none;
}

/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}

/* @FONTWARNING[{"type": "restricted", "family": "Kaushan Script-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Kaushan Script-Regular";
  src: local("Kaushan Script-Regular");
}
style.css
.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 700px;
  height: 839px;
  aspect-ratio: 1.6;
  object-fit: cover;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 493px;
  left: 43px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .div {
  position: absolute;
  top: 454px;
  left: 44px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #f4ecec;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-2 {
  position: absolute;
  top: 366px;
  left: 44px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-3 {
  position: absolute;
  top: 327px;
  left: 44px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-4 {
  position: absolute;
  top: 288px;
  left: 44px;
  width: 488px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-5 {
  position: absolute;
  top: 34px;
  left: 179px;
  width: 477px;
  font-family: "Kaushan Script-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-6 {
  position: absolute;
  top: 405px;
  left: 44px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}
page3.html
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="android-medium">
      <img class="image" src="img/image-1-1.png" />
      <div class="text-wrapper">Registration form</div>
      <div class="rectangle"></div>
      <div class="div">Full Name</div>
      <div class="rectangle-2"></div>
      <div class="text-wrapper-2">Gender</div>
      <div class="rectangle-3"></div>
      <div class="rectangle-4"></div>
      <div class="text-wrapper-3">Age</div>
      <div class="rectangle-5"></div>
      <div class="text-wrapper-4">Mobile number</div>
      <div class="rectangle-6"></div>
      <div class="text-wrapper-5">Email ID</div>
      <div class="rectangle-7"></div>
      <div class="text-wrapper-6">Event to register</div>
      <img class="img" src="img/rectangle-8.svg" />
      <div class="text-wrapper-7">Register</div>
      <div class="text-wrapper-8">Register Number</div>
    </div>
  </body>
</html>
globals.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");

* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}

html,
body {
  margin: 0px;
  min-height: 100%;
}

/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}

a {
  text-decoration: none;
}

/* @FONTWARNING[{"type": "restricted", "family": "Kaushan Script-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Kaushan Script-Regular";
  src: local("Kaushan Script-Regular");
}

/* @FONTWARNING[{"type": "restricted", "family": "Junge-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Junge-Regular";
  src: local("Junge-Regular");
}

/* @FONTWARNING[{"type": "restricted", "family": "Karma-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Karma-Regular";
  src: local("Karma-Regular");
}
style.css
.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 700px;
  height: 840px;
  aspect-ratio: 1.78;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 45px;
  left: 63px;
  font-family: "Kaushan Script-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  text-align: right;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle {
  position: absolute;
  top: 180px;
  left: 51px;
  width: 293px;
  height: 48px;
  background-color: #d9d9d9;
}

.android-medium .div {
  position: absolute;
  top: 182px;
  left: 34px;
  width: 199px;
  font-family: "Junge-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  text-align: right;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-2 {
  position: absolute;
  top: 254px;
  left: 51px;
  width: 182px;
  height: 41px;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper-2 {
  position: absolute;
  top: 254px;
  left: 55px;
  font-family: "Junge-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  text-align: right;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-3 {
  position: absolute;
  top: 324px;
  left: 51px;
  width: 276px;
  height: 46px;
  background-color: #d9d9d9;
}

.android-medium .rectangle-4 {
  position: absolute;
  top: 394px;
  left: 51px;
  width: 128px;
  height: 40px;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper-3 {
  position: absolute;
  top: 398px;
  left: 54px;
  font-family: "Junge-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  text-align: right;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-5 {
  position: absolute;
  top: 582px;
  left: 64px;
  width: 305px;
  height: 45px;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper-4 {
  position: absolute;
  top: 588px;
  left: 76px;
  font-family: "Junge-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  text-align: right;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-6 {
  position: absolute;
  top: 651px;
  left: 64px;
  width: 154px;
  height: 43px;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper-5 {
  position: absolute;
  top: 647px;
  left: 69px;
  font-family: "Karma-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  text-align: right;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-7 {
  position: absolute;
  top: 709px;
  left: 64px;
  width: 406px;
  height: 46px;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper-6 {
  position: absolute;
  top: 709px;
  left: 68px;
  font-family: "Karma-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  text-align: right;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .img {
  position: absolute;
  top: 124px;
  left: 470px;
  width: 183px;
  height: 56px;
}

.android-medium .text-wrapper-7 {
  position: absolute;
  top: 124px;
  left: 503px;
  font-family: "Kaushan Script-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  text-align: right;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-8 {
  position: absolute;
  top: 329px;
  left: 55px;
  font-family: "Junge-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  text-align: right;
  letter-spacing: 0;
  line-height: normal;
}


## OUTPUT:
```
<img width="630" height="758" alt="Screenshot 2026-12-12 224902" src="https://github.com/user-attachments/assets/37b3df61-f84c-496f-9472-65c091be2136" />
<img width="630" height="757" alt="Screenshot 2026-12-12 224943" src="https://github.com/user-attachments/assets/5fbe04a8-ca02-445a-a97c-eee69aa90223" />
<img width="675" height="802" alt="Screenshot 2026-12-12 225028" src="https://github.com/user-attachments/assets/d2d7f95a-505f-4c97-a457-053002949dd1" />

```






## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
