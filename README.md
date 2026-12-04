# Ex08 CAMU Schedule using Bootstrap
## Date:4-12-2026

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

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>
        </div>
    </nav>

    <!-- Main Content -->
    <div class="container mt-4">

        <h2 class="text-center mb-4">Class Timetable</h2>

        <!-- Responsive Table -->
        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover text-center">

                <thead class="table-dark">
                    <tr>
                        <th>Day</th>
                        <th>9:00 - 10:00</th>
                        <th>10:00 - 11:00</th>
                        <th>11:15 - 12:15</th>
                        <th>1:00 - 2:00</th>
                        <th>2:00 - 3:00</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <th>Monday</th>
                        <td>Python</td>
                        <td>Mathematics</td>
                        <td>English</td>
                        <td>Web Technology</td>
                        <td>Library</td>
                    </tr>

                    <tr>
                        <th>Tuesday</th>
                        <td>Physics</td>
                        <td>Python</td>
                        <td>Mathematics</td>
                        <td>Computer Science</td>
                        <td>English</td>
                    </tr>

                    <tr>
                        <th>Wednesday</th>
                        <td>Web Technology</td>
                        <td>English</td>
                        <td>Python</td>
                        <td>Mathematics</td>
                        <td>Library</td>
                    </tr>

                    <tr>
                        <th>Thursday</th>
                        <td>Mathematics</td>
                        <td>Physics</td>
                        <td>English</td>
                        <td>Python</td>
                        <td>Computer Science</td>
                    </tr>

                    <tr>
                        <th>Friday</th>
                        <td>Python</td>
                        <td>Web Technology</td>
                        <td>Mathematics</td>
                        <td>English</td>
                        <td>Computer Science</td>
                    </tr>
                </tbody>

            </table>

        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center p-3 mt-4">
        <p class="mb-0">Created by SANTHANADEVI S</p>
    </footer>

</body>
</html>


## OUTPUT:
<img width="1920" height="1080" alt="output" src="https://github.com/user-attachments/assets/3f0c81d8-c5a6-4117-905e-44fb8946d969" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
