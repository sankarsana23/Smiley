# Ex07 Smiley Drawing using HTML5 Canvas
## Date:26/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```

<html>
<head>
    <title>Smiley Face</title>
</head>

<body bgcolor="lightblue">
    <center>

        <h1>Smiley Face</h1>

        <div style="border: 3px solid black; width: 350px; padding: 20px; background-color: white;">

            <canvas id="myCanvas" width="300" height="250"></canvas>

        </div>

        <h3>SANKARSANA AGM </h3>
        <h3>Reference No: 26014567</h3>

        <script>
            var c = document.getElementById("myCanvas");
            var ctx = c.getContext("2d");

            ctx.beginPath();
            ctx.arc(150, 125, 100, 0, 2 * Math.PI);
            ctx.fillStyle = "yellow";
            ctx.fill();
            ctx.stroke();

            ctx.beginPath();
            ctx.arc(115, 95, 10, 0, 2 * Math.PI);
            ctx.fillStyle = "black";
            ctx.fill();

            ctx.beginPath();
            ctx.arc(185, 95, 10, 0, 2 * Math.PI);
            ctx.fill();

            ctx.beginPath();
            ctx.arc(150, 130, 50, 0, Math.PI);
            ctx.lineWidth = 5;
            ctx.strokeStyle = "black";
            ctx.stroke();

        </script>

    </center>
</body>
</html>
```

## OUTPUT

<img width="2096" height="1184" alt="image" src="https://github.com/user-attachments/assets/b6703098-bdec-4eea-bc86-00d3f08ea768" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
