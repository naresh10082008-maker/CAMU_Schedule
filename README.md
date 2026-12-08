# Ex08 CAMU Schedule using Bootstrap
## Date: 08-12-2026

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
<!DOCTYPE html>
<html>
<head>
    <title>TIME TABLE</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>
    <center>
        <h1>TIME TABLE - NARESH S (26009381)</h1>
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
                <td>WEB</td>
                <td>FREE</td>
                <td>MENTOR MEET</td>
                <td>FREE</td>
                <td>COMPUTER ARCHITECTURE</td>
            </tr>
            <tr class="bg-danger">
                <th>TUESDAY</th>
                <td>CDS</td>
                <td>GERMAN</td>
                <td>MENTOR MEET</td>
                <td>CYBER LAW</td>
                <td>WEB</td>
            </tr>
            <tr class="bg-info">
                <th>WEDNESDAY</th>
                <td>CYBER LAW</td>
                <td>FREE</td>
                <td>MENTOR MEET</td>
                <td>FREE</td>
                <td>PYTHON</td>
            </tr>
            <tr class="bg-warning">
                <th>THURSDAY</th>
                <td>WEB</td>
                <td>GERMAN</td>
                <td>MENTOR MEET</td>
                <td>ENGLISH</td>
                <td>COMPUTER ARCHITECTURE</td>
            </tr>
            <tr class="bg-success">
                <th>FRIDAY</th>
                <td>WEB</td>
                <td>FREE</td>
                <td>MENTOR MEET</td>
                <td>FREE</td>
                <td>PYTHON</td>
            </tr>
            <tr class="bg-danger">
                <th>SATURDAY</th>
                <td>PYTHON</td>
                <td>FREE</td>
                <td>FREE</td>
                <td>German</td>
                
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
            <tr class="bg-warning">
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
        <footer>
            <p>&copy; 2026 NARESH S. All rights reserved.</p>
        </footer>
    </center>
</body>
</html>
```

## OUTPUT:

Page Side : 

<img width="1915" height="960" alt="Screenshot 2026-12-08 232324" src="https://github.com/user-attachments/assets/5706481a-e15b-4a18-975c-574fc77fa63e" />


Server side : 

<img width="1912" height="1005" alt="Screenshot 2026-12-08 232343" src="https://github.com/user-attachments/assets/971d1359-10f6-4f73-a029-e61fd5d57878" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
