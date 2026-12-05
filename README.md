# Ex08 CAMU Schedule using Bootstrap
## Date: 05-12-2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
<head>
    <title>TIME TABLE</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>
    <center>
        <h1>TIME TABLE - AAKASH M (26001770)</h1>
        <table class="table">
            <tr class="bg-primary">
                <th>DAY / TIME</th>
                <th>08:00 - 09:29</th>
                <th>09:45 - 11:14</th>
                <th>12:00 - 12:59</th>
                <th>01:15 - 02:44</th>
                <th>03:00 - 04:29</th>
            </tr>
            <tr class="bg-success">
                <th>MONDAY</th>
                <td>FREE</td>
                <td>MENTOR MEET</td>
                <td>FREE</td>
                <td>FREE</td>
                <td>DE</td>
            </tr>
            <tr class="bg-danger">
                <th>TUESDAY</th>
                <td>FREE</td>
                <td>CALCULUS</td>
                <td>MENTOR MEET</td>
                <td>CALCULUS</td>
                <td>PYTHON</td>
            </tr>
            <tr class="bg-info">
                <th>WEDNESDAY</th>
                <td>FREE</td>
                <td>MENTOR MEET</td>
                <td>FREE</td>
                <td>FREE</td>
                <td>B.EEE</td>
            </tr>
            <tr class="bg-warning">
                <th>THURSDAY</th>
                <td>ENGLISH</td>
                <td>PYTHON</td>
                <td>MENTOR MEET</td>
                <td>FREE</td>
                <td>DE</td>
            </tr>
             <tr class="bg-success">
                <th>FRIDAY</th>
                <td>ENGLISH</td>
                <td>FREE</td>
                <td>MENTOR MEET</td>
                <td>FWAD</td>
                <td>EDM</td>
            </tr>
               <tr class="bg-danger">
                <th>SATURDAY</th>
                <td>PYTHON</td>
                <td>FWAD</td>
                <td>MENTOR MEET</td>
                <td>FWAD</td>
                <td>EDM</td>
            </tr>
        </table>
        <br>
        <br>
        <table class="table">
            <tr class="bg-primary">
                <th>S.NO</th>
                <th>SUBJECT CODE</th>
                <th>SUBJECT NAME</th>
            </tr>
            <tr class="bg-success">
                <th>1</th>
                <td>19AI414</td>
                <td>Fundamentals of Web Application Development (FWAD)</td>
            </tr>
            <tr class="bg-danger">
                <th>2</th>
                <td>19AI302</td>
                <td>Engineering Design and Modelling (EDM)</td>
            </tr>
            <tr class="bg-failure">
                <th>3</th>
                <td>19AI301</td>
                <td>Python Programming (PYTHON)</td>
            </tr>
            <tr class="bg-warning">
                <th>4</th>
                <td>19MA201</td>
                <td>Calculus and Matrix Algebra (CALCULUS)</td>
            </tr>
            <tr class="bg-info">
                <th>5</th>
                <td>SH1101-19EN101</td>
                <td>Communicative English (ENGLISH)</td>
            </tr>
            <tr class="bg-success">
                <th>6</th>
                <td>19EE305</td>
                <td>Basic Electrical, Electronics and Measurement Engineering (B.EEE)</td>
            </tr>
            <tr class="bg-danger">
                <th>7</th>
                <td>19EE404</td>
                <td>Digital Electronics (D.E)</td>
            </tr>
        </table>
    </center>
</body>
</html>
```

## OUTPUT:

Page Side : 

![alt text](image.png)

Server side : 

![alt text](image-1.png)
## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
