# Ex04 Time Table
# Date:06/12/2026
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
<!DOCTYPE html>
<html>
<head>
    <title>Student Time Table</title>

    <style>

        body{
            background-color:#f0f0f0;
            font-family:"Times New Roman", serif;
        }

        .college-header{
            text-align:center;
            margin-bottom:20px;
        }

        .college-header h1{
            color:#1a3ea1;
            font: size 30px;
            margin:0;
        }

        .auto{
            display:inline-block;
            background:red;
            color:white;
            padding:8px 15px;
            font-weight:bold;
            margin:5px;
        }

        .tnea{
            display:inline-block;
            background:#1a3ea1;
            color:white;
            padding:8px 15px;
            font-weight:bold;
            margin:5px;
        }

        .college-header h3{
            color:#1a3ea1;
            margin-top:8px;
        }

        h2{
            text-align:center;
        }

        table{
            width:75%;
            margin:auto;
            border-collapse:collapse;
            margin-top:20px;
        }

        .timetable th,
        .timetable td{
            border:2px solid black;
            padding:4px;
            font-size: 12px
            text-align:center;
        }

        .timetable th{
            background-color:yellow;
        }

        .timetable td{
            background-color:#22dede;
        }

        .lunch{
            writing-mode:vertical-rl;
            text-orientation:upright;
            font-weight:bold;
            letter-spacing:3px;
        }

        .subject-table{
            width:75%;
            margin:auto;
            border-collapse:collapse;
        }

        .subject-table th,
        .subject-table td{
            border:2px solid black;
            padding:4px;
            font-size:12px;
            background-color:white;
            text-align:left;
        }

        .subject-table th{
            text-align:center;
            font-weight:bold;
        }

    </style>

</head>

<body>

    <div class="college-header">

        <h1>SAVEETHA ENGINEERING COLLEGE</h1>

        <span class="auto">AUTONOMOUS</span>

        <span class="tnea">TNEA CODE 1216</span>

        <h3>Approved by AICTE | Affiliated to Anna University</h3>

    </div>

    <h2>SLOT TIME TABLE - VARNIKA S S (26013378)</h2>

    <table class="timetable">

        <tr>
            <th>Days</th>
            <th>08:00-09:29</th>
            <th>09:45-11:14</th>
            <th>11:15-01:14</th>
            <th>01:15-02:44</th>
            <th>03:00-04:29</th>
        </tr>

        <tr>
            <th>MONDAY</th>
            <td>Fundamentals of Web Application Development</td>
            <td>Python Programming</td>

            <td rowspan="6" class="lunch">
                Lunch Break
            </td>

            <td>Productivity Hour</td>
            <td>Nil</td>
        </tr>

        <tr>
            <th>TUESDAY</th>
            <td>Fundamentals of Web Application Development</td>
            <td>Engineering Mechanics and Product Development</td>
            <td>Calculus and Matrix Algebra</td>
            <td>Nil</td>
        </tr>

        <tr>
            <th>WEDNESDAY</th>
            <td>Calculus and Matrix Algebra</td>
            <td>Productivity Hour</td>
            <td>Productivity Hour</td>
            <td>Computer Architecture</td>
        </tr>

        <tr>
            <th>THURSDAY</th>
            <td>Python Programming</td>
            <td>Engineering Mechanics and Product Development</td>
            <td>Engineering Design and Modelling</td>
            <td>Nil</td>
        </tr>

        <tr>
            <th>FRIDAY</th>
            <td>Engineering Design and Modelling</td>
            <td>Productivity Hour</td>
            <td>Productivity Hour</td>
            <td>Computer Architecture</td>
        </tr>

        <tr>
            <th>SATURDAY</th>
            <td>Python Programming</td>
            <td>Productivity Hour</td>
            <td>Fundamentals of Web Application Development</td>
            <td>Nil</td>
        </tr>

    </table>

    <br><br>

    <table class="subject-table">

        <tr>
            <th>S.No.</th>
            <th>Subject Name</th>
        </tr>

        <tr>
            <td>19AI414</td>
            <td>Fundamentals of Web Application Development</td>
        </tr>

        <tr>
            <td>19CS305</td>
            <td>Digital Electronics</td>
        </tr>

        <tr>
            <td>19AI301</td>
            <td>Computer Architecture</td>
        </tr>

        <tr>
            <td>19MA201</td>
            <td>Calculus and Matrix Algebra</td>
        </tr>

        <tr>
            <td>19AI302</td>
            <td>Engineering Design and Modelling</td>
        </tr>

        <tr>
            <td>19AI303</td>
            <td>Engineering Mechanics and Product Development</td>
        </tr>

        <tr>
            <td>-</td>
            <td>Productivity Hour</td>
        </tr>

    </table>

</body>
</html>

# OUTPUT
![alt text](image.png)

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
