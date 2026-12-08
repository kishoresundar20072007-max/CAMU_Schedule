# Ex08 CAMU Schedule using Bootstrap
## NAME:SUNDAR K
## Date:08-12-2026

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
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

    <header class="bg-primary text-white text-center py-3">
        <h1 class="h3 mb-0">CAMU Class Schedule</h1>
    </header>

    <div class="container my-4">
        <div class="table-responsive">
            <table class="table table-bordered table-striped table-hover text-center align-middle">
                <thead class="table-dark">
                    <tr>
                        <th>Day</th>
                        <th>9:00 - 10:00</th>
                        <th>10:00 - 11:00</th>
                        <th>11:00 - 12:00</th>
                        <th>1:00 - 2:00</th>
                        <th>2:00 - 3:00</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <th>Monday</th>
                        <td>Maths</td>
                        <td>Physics</td>
                        <td>Python</td>
                        <td>English</td>
                        <td>Lab</td>
                    </tr>
                    <tr>
                        <th>Tuesday</th>
                        <td>Physics</td>
                        <td>Python</td>
                        <td>Maths</td>
                        <td>Lab</td>
                        <td>English</td>
                    </tr>
                    <tr>
                        <th>Wednesday</th>
                        <td>Python</td>
                        <td>Maths</td>
                        <td>English</td>
                        <td>Physics</td>
                        <td>Lab</td>
                    </tr>
                    <tr>
                        <th>Thursday</th>
                        <td>English</td>
                        <td>Lab</td>
                        <td>Physics</td>
                        <td>Maths</td>
                        <td>Python</td>
                    </tr>
                    <tr>
                        <th>Friday</th>
                        <td>Lab</td>
                        <td>English</td>
                        <td>Maths</td>
                        <td>Python</td>
                        <td>Physics</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>

    <footer class="bg-dark text-white text-center py-3 mt-4">
        <p class="mb-0">&copy; 2026 CAMU Schedule. All rights reserved.</p>
    </footer>

</body>
</html>
```

## OUTPUT:
<img width="1912" height="672" alt="Screenshot 2026-12-07 184652" src="https://github.com/user-attachments/assets/7e5a7c9c-1293-4d7d-9e9e-3e2eb18c9095" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
