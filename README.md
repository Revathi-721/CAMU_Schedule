# Ex08 CAMU Schedule using Bootstrap
## Date:14.12.2026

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
~~~

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>CAMU Schedule</title>

    <!-- Bootstrap 5 CDN -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

    <!-- Navigation Bar -->
    <nav class="navbar navbar-dark bg-primary">
        <div class="container-fluid">
            <a class="navbar-brand fw-bold" href="#">
                CAMU Schedule
            </a>
        </div>
    </nav>

    <!-- Main Heading -->
    <div class="container mt-4">

        <div class="text-center mb-4">
            <h2 class="text-primary fw-bold">CLASS TIMETABLE</h2>
            <h5 class="text-secondary">Department of Computer Science and Engineering</h5>
            <p class="text-muted">Academic Year 2026 - 2027</p>
        </div>

        <!-- Responsive Table -->
        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover text-center align-middle">

                <thead class="table-primary">
                    <tr>
                        <th>Day</th>
                        <th>8:00 - 9:30</th>
                        <th>09:45 - 11:15</th>
                        <th>11:15 - 1:15</th>
                        <th>1:15 - 2:45</th>
                        <th>3:00- 4:30</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <th class="table-secondary">Monday</th>
                        <td>Free</td>
                        <td>CA</td>
                        <td>Lunch</td>
                        <td>Free</td>
                        <td>FWD</td>
                        
                    </tr>

                    <tr>
                        <th class="table-secondary">Tuesday</th>
                        <td>CA</td>
                        <td>Calculus</td>
                        <td>Lunch</td>
                        <td>Cyber</td>
                        <td>Free</td>
                    </tr>

                    <tr>
                        <th class="table-secondary">Wednesday</th>
                        <td>Cyber</td>
                        <td>Free</td>
                        <td>Lunch</td>
                        <td>Free</td>
                        <td>Python</td>
                        </td>
                    </tr>

                    <tr>
                        <th class="table-secondary">Thursday</th>
                        <td>EDM</td>
                        <td>Python</td>
                        <td>Lunch</td>
                        <td>FWD</td>
                        <td>Free</td>
                    </tr>

                    <tr>
                        <th class="table-secondary">Friday</th>
                        <td>EDM</td>
                        <td>Free</td>
                        <td>Lunch</td>
                        <td>Free</td>
                        <td>Calculus</td>
                        </td>
                    </tr>

                    <tr>
                        <th class="table-secondary">Saturday</th>
                        <td>Python</td>
                        <td>CDS</td>
                        <td>FWD</td>
                        <td>Free</td>
                    </tr>
                </tbody>

            </table>
        </div>

    </div>

    <!-- Footer -->
    <footer class="bg-primary text-white text-center p-3 mt-4">
        <p class="mb-0">Designed by Revathi K</p>
        <small>CAMU Schedule | 2026 - 2027</small>
    </footer>

    <!-- Bootstrap JavaScript -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
```
~~~

## OUTPUT:
![alt text](<Screenshot 2026-12-08 141842.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
