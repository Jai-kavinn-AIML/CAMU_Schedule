# Ex08 CAMU Schedule using Bootstrap
## Date:08/12/2026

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
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>CAMU Schedule</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

  <!-- Navigation bar -->
  <nav class="navbar navbar-dark bg-primary">
    <div class="container">
      <span class="navbar-brand mb-0 h1">CAMU Schedule</span>
    </div>
  </nav>

  <!-- Main content -->
  <div class="container my-4">
    <h2 class="text-center mb-4">Class Timetable</h2>

    <div class="table-responsive">
      <table class="table table-bordered table-striped table-hover text-center align-middle">
        <thead class="table-dark">
          <tr>
            <th>Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>8:00 - 9:30</td>
            <td>Web Application</td>
            <td>Computer Architecture</td>
            <td>Digital Electronics</td>
            <td>Web Application</td>
            <td>Free</td>
            <td>Python</td>
          </tr>
          <tr>
            <td>9:45 - 11:15</td>
            <td>Computer Architecture</td>
            <td>Python</td>
            <td>Free</td>
            <td>Python</td>
            <td>Free</td>
            <td>BEEE</td>
          </tr>
          <tr class="table-warning">
            <td>11:15 - 1:15</td>
            <td colspan="6">Lunch Break</td>
          </tr>
          <tr>
            <td>1:15 - 2:45</td>
            <td>Free</td>
            <td>Digital Electronics</td>
            <td>Free</td>
            <td>Design And Modelling</td>
            <td>Free</td>
            <td>Career Development</td>
          </tr>
          <tr>
            <td>3:00 - 4:30</td>
            <td>Free</td>
            <td>Web application</td>
            <td>Design And Modelling</td>
            <td>Free</td>
            <td>Free</td>
            <td>Free</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>

  <!-- Footer with name -->
  <footer class="bg-dark text-white text-center py-3 mt-4">
    <p class="mb-0">Designed by Jai Kavinn J S</p>
  </footer>

</body>
</html>
```
## OUTPUT:
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/fa0c9fe9-7945-4321-be17-61e0a7ab286a" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
