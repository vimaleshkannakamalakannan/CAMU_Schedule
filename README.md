# Ex08 CAMU Schedule using Bootstrap
## Date:05\12\2026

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
Publish the website in the   LocalHost.

## PROGRAM :
index.html
```
<!DOCTYPE html>
<html>
<head>
    <title>College Exam Timetable</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          rel="stylesheet">
</head>

<body class="bg-light">

    <!-- Navigation Bar -->
    <nav class="navbar navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">
                College Exam Portal
            </a>
        </div>
    </nav>

    <!-- Main Content -->
    <div class="container mt-4">

        <h2 class="text-center text-primary mb-4">
            Examination Timetable
        </h2>

        <!-- Student Details -->
        <div class="card mb-4">
            <div class="card-header bg-primary text-white">
                Student Information
            </div>

            <div class="card-body">
                <p><b>Name:</b> VIMALESH KANNA MK</p>
                <p><b>Department:</b> Artificial Intelligence and Data Science</p>
                <p><b>Year:</b> II Year</p>
                <p><b>Semester:</b> 3rd Semester</p>
            </div>
        </div>

        <!-- Exam Details -->
        <h4 class="text-center mb-3">April 2027 Examination</h4>

        <!-- Timetable -->
        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover text-center">

                <thead class="table-primary">
                    <tr>
                        <th>S.No</th>
                        <th>Subject Code</th>
                        <th>Subject Name</th>
                        <th>Exam Date</th>
                        <th>Time</th>
                        <th>Room No</th>
                        <th>Status</th>
                    </tr>
                </thead>

                <tbody>

                    <tr>
                        <td>1</td>
                        <td>19AI401</td>
                        <td>Database Management</td>
                        <td>05-04-2027</td>
                        <td>9 AM - 12 PM</td>
                        <td>101</td>
                        <td><span class="badge bg-success">Scheduled</span></td>
                    </tr>

                    <tr>
                        <td>2</td>
                        <td>19AI402</td>
                        <td>Java Programming</td>
                        <td>08-04-2027</td>
                        <td>9 AM - 12 PM</td>
                        <td>102</td>
                        <td><span class="badge bg-success">Scheduled</span></td>
                    </tr>

                    <tr>
                        <td>3</td>
                        <td>19MA401</td>
                        <td>Fundamental of Web Application</td>
                        <td>11-04-2027</td>
                        <td>9 AM - 12 PM</td>
                        <td>103</td>
                        <td><span class="badge bg-success">Scheduled</span></td>
                    </tr>

                    <tr>
                        <td>4</td>
                        <td>19AI403</td>
                        <td>Python Programming</td>
                        <td>14-04-2027</td>
                        <td>9 AM - 12 PM</td>
                        <td>104</td>
                        <td><span class="badge bg-success">Scheduled</span></td>
                    </tr>

                    <tr>
                        <td>5</td>
                        <td>19AI404</td>
                        <td>Computer Networks</td>
                        <td>17-04-2027</td>
                        <td>9 AM - 12 PM</td>
                        <td>105</td>
                        <td><span class="badge bg-success">Scheduled</span></td>
                    </tr>

                </tbody>

            </table>

        </div>

        <!-- Important Instructions -->
        <div class="alert alert-warning mt-4">
            <h5>Important Instructions</h5>
            <ul>
                <li>Students must arrive 30 minutes before the exam.</li>
                <li>Bring your college ID card.</li>
                <li>Mobile phones are not allowed in the examination hall.</li>
                <li>Follow all examination rules.</li>
            </ul>
        </div>

    </div>

    <!-- Footer -->
    <footer class="bg-primary text-white text-center p-3 mt-5">
        Designed by VIMALESH KANNA MK
    </footer>

</body>
</html>
```

## OUTPUT:

![alt text](<Screenshot 2026-12-05 094910.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
