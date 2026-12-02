# Ex03 Time Table
## Date:02/12/2026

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
~~~
<center>
<img src="/static/logo.png" height="100" width="540">
<table border="1">
    <tr>
        <th>Time</th>
        <th>Monday</th>
        <th>Tuesday</th>
        <th>Wednesday</th>
        <th>Thursday</th>
        <th>Friday</th>
        <th>Saturday</th>
    </tr>

    <tr>
        <td>8:00 - 9:30 AM</td>
        <td>Maths</td>
        <td>English</td>
        <td>Maths</td>
        <td>Free</td>
        <td>Free</td>
        <td>Python</td>
    </tr>

    <tr>
        <td>9:45 - 11:14 AM</td>
        <td>FWAD</td>
        <td>English</td>
        <td>Free</td>
        <td>Python</td>
        <td>Free</td>
        <td>CDS</td>
    </tr>

    <tr>
        <td>12:15 - 1:00 PM</td>
        <td>Mentor Meeting</td>
        <td>Mentor Meeting</td>
        <td>Mentor Meeting</td>
        <td>Mentor Meeting</td>
        <td>Mentor Meeting</td>
        <td>Mentor Meeting</td>
    </tr>

    <tr>
        <td>1:15 - 2:45 PM</td>
        <td>Free</td>
        <td>FCC</td>
        <td>Free</td>
        <td>FCC</td>
        <td>Free</td>
        <td>BEEE</td>
    </tr>

    <tr>
        <td>3:00 - 4:30 PM</td>
        <td>EDM</td>
        <td>Free</td>
        <td>Python</td>
        <td>FWAD</td>
        <td>EDM</td>
        <td>FWAD</td>
    </tr>
</table>
</center>
~~~
## OUTPUT
![alt text](<Screenshot 2026-12-02 224148-1.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
