# Ex09 Event Registration Web Application
## Date: 10.10.2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
```
page 1
index.html

<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="android-compact"><img class="generated" src="img/generated-image1-1.png" /></div>
  </body>
</html>

global.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}

style.css


.android-compact {
  background-color: #340899;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  display: flex;
}

.android-compact .generated {
  margin-top: 64px;
  width: 412px;
  height: 790px;
  aspect-ratio: 0.52;
  object-fit: cover;
}
```
```
page 2


index.html

<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="android-compact">
      <img class="star" src="img/star-1.svg" />
      <img class="img" src="img/star-5.svg" />
      <img class="star-2" src="img/star-4.svg" />
      <img class="star-3" src="img/star-3.svg" />
      <img class="star-4" src="img/star-2.svg" />
      <div class="text-wrapper">Volly Ball</div>
      <div class="div">Cricket</div>
      <div class="text-wrapper-2">Chess</div>
      <div class="text-wrapper-3">200MTS</div>
      <div class="text-wrapper-4">400MTS</div>@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}


style.css

.android-compact {
  background-color: #f96125;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .star {
  top: 69px;
  position: absolute;
  left: 39px;
  width: 35px;
  height: 40px;
}

.android-compact .img {
  top: 285px;
  position: absolute;
  left: 39px;
  width: 35px;
  height: 40px;
}

.android-compact .star-2 {
  top: 364px;
  position: absolute;
  left: 39px;
  width: 35px;
  height: 40px;
}

.android-compact .star-3 {
  top: 206px;
  position: absolute;
  left: 39px;
  width: 35px;
  height: 40px;
}

.android-compact .star-4 {
  top: 140px;
  position: absolute;
  left: 39px;
  width: 35px;
  height: 40px;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 41px;
  left: 112px;
  width: 217px;
  font-family: "Inknut Antiqua-Regular", Helvetica;
  font-weight: 400;
  color: #1b1919;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .div {
  position: absolute;
  top: 109px;
  left: 112px;
  width: 201px;
  font-family: "Inknut Antiqua-Regular", Helvetica;
  font-weight: 400;
  color: #0e0c0c;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 184px;
  left: 112px;
  width: 182px;
  font-family: "Inknut Antiqua-Regular", Helvetica;
  font-weight: 400;
  color: #0e0c0c;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 260px;
  left: 112px;
  width: 268px;
  font-family: "Inknut Antiqua-Regular", Helvetica;
  font-weight: 400;
  color: #0e0c0c;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-4 {
  position: absolute;
  top: 337px;
  left: 112px;
  width: 272px;
  font-family: "Inknut Antiqua-Regular", Helvetica;
  font-weight: 400;
  color: #1b1919;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

    </div>
  </body>
</html>

global.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}

```

## OUTPUT:
<img width="1296" height="799" alt="Screenshot 2025-10-10 112601" src="https://github.com/user-attachments/assets/d5b39748-fcc7-4054-ba3c-5ff48b55d90f" />


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
