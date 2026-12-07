# Ex04 Time Table
# Date:03-12-2026
# AIM:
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

{% load static %}
<!DOCTYPE html>
<html>
<head>
    <title>Saveetha Carlton Maximus A Slot Timetable</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f1f4fa;
        }

        /* College Image */
        .banner img {
            width: 100%;
            height: 220px;
            object-fit: contain;
            display: block;
            background: white;
        }

        /* Header */
        header {
            background: #be111d;
            color: white;
            text-align: center;
            padding: 20px;
        }

        header h1 {
            margin: 0;
        }

        header p {
            margin-bottom: 0;
        }

        h2 {
            color: #c81022;
            text-align: center;
            margin: 25px;
        }

        /* Timetable Container */
        .container {
            width: 95%;
            margin: 20px auto;
            overflow-x: auto;
            background: white;
            padding: 15px;
            border-radius: 8px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: center;
            background: white;
        }

        th {
            background: #b51010;
            color: white;
            padding: 16px;
        }

        td {
            padding: 16px;
            border: 1px solid #ddd;
        }

        tr:nth-child(even) {
            background: #eaf1ff;
        }

        tr:hover {
            background: #d5e4ff;
        }

        .break {
            background: #aa4848;
            color: white;
            font-weight: bold;
        }

    </style>
</head>

<body>

    
    <!-- HEADER -->
    <header>
        <h1>STUDENT SLOT TIMETABLE</h1>
        <br>
        <h3>Carlton Maximus A 212225040052</h3>
        <p>Saveetha Engineering College</p>
    </header>

    <!-- TIMETABLE -->
    <div class="container">

        <h2>Weekly Class Timetable</h2>

        <table>
            <tr>
                <th>Day</th>
                <th>Slot 1</th>
                <th>Slot 2</th>
                <th>Slot 3</th>
                <th>Break</th>
                <th>Slot 4</th>
                <th>Slot 5</th>
            </tr>

            <tr>
                <td>Monday</td>
                <td>Cryptography</td>
                <td>Web</td>
                <td>Mentor Meet</td>
                <td class="break">Break</td>
                <td>Free Class</td>
                <td>Free Class</td>
            </tr>

            <tr>
                <td>Tuesday</td>
                <td>Cryptography</td>
                <td>Web</td>
                <td>Mentor Meet</td>
                <td class="break">Break</td>
                <td>Web</td>
                <td>C Programming</td>
            </tr>

            <tr>
                <td>Wednesday</td>
                <td>Cryptography</td>
                <td>C Programming</td>
                <td>Mentor Meet</td>
                <td class="break">Break</td>
                <td>Free Class</td>
                <td>Free Class</td>
            </tr>

            <tr>
                <td>Thursday</td>
                <td>Free Class</td>
                <td>C Programming</td>
                <td>Mentor Meet</td>
                <td class="break">Break</td>
                <td>Reasoning Ability</td>
                <td>Free Class</td>
            </tr>

            <tr>
                <td>Friday</td>
                <td>Cryptography</td>
                <td>Free Class</td>
                <td>Mentor Meet</td>
                <td class="break">Break</td>
                <td>Free Class</td>
                <td>Free Class</td>
            </tr>

        </table>

    </div>

</body>
</html>

```
# OUTPUT:

<img width="1920" height="1040" alt="image" src="https://github.com/user-attachments/assets/545239ea-3c4a-40bb-ada4-2d80483e1b96" />

# RESULT:
The program for creating slot timetable using basic HTML tags is executed successfully.
