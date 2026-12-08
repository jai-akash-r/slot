# Ex04 Time Table
## Date:08-12-2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
'''
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Slot Timetable</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; }
        table { margin: auto; border-collapse: collapse; width: 90%; }
        th, td { border: 1px solid black; padding: 10px; text-align: center; }
        th { background-color: #4a6fa5; color: white; }
        .break { background-color: #eeeeee; }
    </style>
</head>
<body>
    <h2>Slot Timetable</h2>
    <p>Name: Gopinath N &nbsp;|&nbsp; Roll No: 26007691</p>

    <table>
        <tr>
            <th>Day / Time</th>
            <th>9:00 - 10:00</th>
            <th>10:00 - 11:00</th>
            <th>11:00 - 11:15</th>
            <th>11:15 - 12:15</th>
            <th>12:15 - 1:15</th>
            <th>1:15 - 2:00</th>
            <th>2:00 - 3:00</th>
            <th>3:00 - 4:00</th>
        </tr>
        <tr>
            <th>Monday</th>
            <td>Maths</td><td>Python</td><td class="break">Break</td><td>DBMS</td>
            <td>Networks</td><td class="break">Lunch</td><td>Web Tech</td><td>Lab</td>
        </tr>
        <tr>
            <th>Tuesday</th>
            <td>DBMS</td><td>Maths</td><td class="break">Break</td><td>Python</td>
            <td>Web Tech</td><td class="break">Lunch</td><td>Networks</td><td>Lab</td>
        </tr>
        <tr>
            <th>Wednesday</th>
            <td>Networks</td><td>Web Tech</td><td class="break">Break</td><td>Maths</td>
            <td>DBMS</td><td class="break">Lunch</td><td>Python</td><td>Library</td>
        </tr>
        <tr>
            <th>Thursday</th>
            <td>Python</td><td>DBMS</td><td class="break">Break</td><td>Web Tech</td>
            <td>Maths</td><td class="break">Lunch</td><td>Lab</td><td>Lab</td>
        </tr>
        <tr>
            <th>Friday</th>
            <td>Web Tech</td><td>Networks</td><td class="break">Break</td><td>Python</td>
            <td>DBMS</td><td class="break">Lunch</td><td>Maths</td><td>Sports</td>
        </tr>
    </table>
</body>
</html>
'''

## OUTPUT
<img width="1026" height="376" alt="image" src="https://github.com/user-attachments/assets/62ef406f-1926-4dce-bf10-7496e77a3c26" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
