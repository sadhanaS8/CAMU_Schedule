# Ex08 CAMU Schedule using Bootstrap
## Date:
08/12/2026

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
slot1.html
<html>
<head>
    <title>Experiment 4</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>


<h1 align="center">
    SLOT TIME TABLE - SADHANA S (26014356)
</h1>

<table class="table" table-strped>

    <tr class="bg-primary">
        <th>Day/Time</th>
        <th>Monday</th>
        <th>Tuesday</th>
        <th>Wednesday</th>
        <th>Thursday</th>
        <th>Friday</th>
        <th>Saturday</th>
    </tr>

    <tr class="bg-success">
        <td>8:00-10:00</td>
        <td>SOFTWARE ENGINEERING</td>
        <td>PYTHON</td>
        <td>PYTHON</td>
        <td>MATHS</td>
        <td>FREE SLOT</td>
        <td>MATHS</td>
    </tr>

    <tr class="bg-danger">
        <td>10:00-12:00</td>
        <td>FREE SLOT</td>
        <td>FWAD</td>
        <td>FREE SLOT</td>
        <td>SOFTWARE ENGINEERING </td>
        <td>FWAD</td>
        <td>DE</td>
    </tr>

    <tr class="bg-warning" >
        <td>12:00-01:00</td>
        <td colspan="6" align="center">LUNCH BREAK</td>
    </tr>

    <tr class="bg-danger">
        <td>01:00-03:00</td>
        <td>FWAD</td>
        <td>DE</td>
        <td>FREE SLOT</td>
        <td>COMMUNICATIVE ENGLISH</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
    </tr>


    <tr class="bg-success">
        <td >03:00-05:00</td>
        <td>FREE SLOT</td>
        <td>COMMUNICATIVE ENGLISH </td>
        <td>CDS</td>
        <td>FREE SLOT</td>
        <td>FREE SLOT</td>
        <td>PYTHON</td>
    </tr>

</table>

<h2> 




</h2>


<table class="table bg-warning">
    <tr align="center">
        <th>S.No.</th>
        <th>Subject Code</th>
        <th>Subject Name</th>
    </tr>
    <tr align="center">
        <td>1.</td>
        <td>19AI301</td>
        <td>Python Programming (PY)</td>
    </tr>
    <tr align="center">
        <td>2.</td>
        <td>19AI1414</td>
        <td>Fundamentals of Web Application Development (FWAD)</td>
    </tr>
    <tr align="center">
        <td>3.</td>
        <td>19MA201</td>
        <td>Calculus and Matrix Algebra (MAT)</td>
    </tr>
    <tr align="center">
        <td>4.</td>
        <td>19CS305</td>
        <td>Computer Architecture (CA)</td>
    </tr>
    <tr align="center">
        <td>5.</td>
        <td>19EY708</td>
        <td>Career Development Skills (CDS)</td>
    </tr> 
    <tr align="center">
        <td>6.</td>
        <td>19EN101</td>
        <td>COmmunicative English (CME)</td>
    </tr>
    <tr align="center">
        <td>7.</td>
        <td>19AI302</td>
        <td>Engineering Design and Modelling (EDM)1</td>
    </tr>        
</table>

</body>
</html>
```
## OUTPUT:
![alt text](<Screenshot (49).png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
