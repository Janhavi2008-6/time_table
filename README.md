# Ex04 Time Table
# Date:8/12/2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Slot Time Table - R A JANHAVI (26010800)</title>
</head>
<body>
    <IMG SRC="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-12-08 175757.png"HEIGHT="100"WIDTH="500"BORDER=6>
    <h2>Saveetha Engineering College</h2>
    <h3>SLOT TIME TABLE - R A JANHAVI (26010800)</h3>

    <table border="1">
        <tr BGCOLOR="YELLOW">
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>
        <tr BGCOLOR="CYAN">
            <td BGCOLOR="YELLOW">8-10</td>
            <td>DE</td>
            <td>FREE SLOT</td>
            <td>STATS</td>
            <td>PYTHON</td>
            <td>PYTHON</td>
            <td>STATS</td>
        </tr>
        <tr BGCOLOR="CYAN">
            <td BGCOLOR="YELLOW">10-12</td>
            <td>PYTHON</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>JAPANESE</td>
            <td>FREE SLOT</td>
            <td>DE</td>
        </tr>
        </tr>
        <tr BGCOLOR="CYAN">
            <td BGCOLOR="YELLOW">12-1</td>
            <td COLSPAN=6 ALIGN="CENTER">LUNCH</td>
        </tr>
        <tr BGCOLOR="CYAN">
            <td BGCOLOR="YELLOW">1-3</td>
            <td>JAPANESE</td>
            <td>FWAD</td>
            <td>FREE SLOT</td>
            <td>FWAD</td>
            <td>FREE SLOT</td>
            <td>CDS</td>
        </tr>
        <tr BGCOLOR="CYAN">
            <td BGCOLOR="YELLOW">3-5</td>
            <td>FREE SLOT</td>
            <td>EDM</td>
            <td>FWAD</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>EDM</td>
        </tr>
    </table>

    <h3>Subjects</h3>
    <table border="1">
        <tr>
            <th>S. No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>
        <tr>
            <td>1.</td>
            <td>19AI414</td>
            <td>Fundamentals of Web Application Development (FWAD)</td>
        </tr>
        <tr>
            <td>2.</td>
            <td>19AI302</td>
            <td>Engineering Design and Modelling</td>
        </tr>
        <tr>
            <td>3.</td>
            <td>19EE404</td>
            <td>Digital Electronics</td>
        </tr>
        <tr>
            <td>4.</td>
            <td>19AI301</td>
            <td>Python Programming(PYTHON)</td>
        </tr>
        <tr>
            <td>5.</td>
            <td>19GE624</td>
            <td>Japanese Language N5 Basic</td>
        </tr>
        <tr>
            <td>6.</td>
            <td>19MA211</td>
            <td>Statistics and Numerical Methods</td>
        </tr>
        <tr>
            <td>7.</td>
            <td>19EY708</td>
            <td>Career Development Skills (CD)</td>

    </table>
</body>
</html>
```
# OUTPUT
![alt text](<Screenshot 2026-12-08 180104.png>)

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
