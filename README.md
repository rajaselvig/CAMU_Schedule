# Ex08 CAMU Schedule using Bootstrap
## Date:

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
<html>
<head>
    <title>Slot Time Table</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>
      <h3 align="center"><b>SLOT TIME TABLE - RAJA SELVI(26005966)</b></h3>
        <table class="table">
            <tr class="bg-Primary">
                <th>Day/Time</th>
                <th>8-9:30</th>
                <th>9:45-11:15</th>
                <th>11:30-1</th>
                <th>1:15-2:45</th>
                <th>3-4:30</th>
            </tr>
            <tr class="bg-warning">
                <th>MONDAY</th>
                <td>CA</td>
                <td>FREE SLOT</td>
                <td>LUNCH</td>
                <td>FWAD</td>
                <td>PY</td>
            </tr>
            <tr class="bg-danger">
                <th>TUESDAY</th>
                <td>PY</td>
                <td>FWAD</td>
                <td>LUNCH</td>
                <td>DE</td>
                <td>FREE SLOT</td>
            </tr>
            <tr class="bg-success">
                <th>WEDNESDAY</th>
                <td>DE</td>
                <td>FREE SLOT</td>
                <td>LUNCH</td>
                <td>PY</td>
                <td>EDM</td>
            </tr>
            <tr class="bg-primary">
                <th>THURSDAY</th>
                <td>CE</td>
                <td>SNMD</td>
                <td>LUNCH</td>
                <td>EDM</td>
                <td>CA</td>
            </tr>
            <tr class="bg-warning">
                <th >FRIDAY</th>
                <td>CE</td>
                <td>FWAD</td>
                <td>LUNCH</td>
                <td colspan="2">FREE SLOT</td>
            </tr>
             <tr class="bg-danger">
                <th>SATURDAY</th>
                <td colspan="2">FREE SLOT</td>
                <td>LUNCH</td>
                <td>SNMD</td>
                <td>FREE SLOT</td>
            </tr>
        </table>

        <br><br>

        <table class="table">
            <tr class="bg-primary">
                <th>S. No.</th>
                <th>Subject Code</th>
                <th>Subject Name</th>
            </tr>
            <tr class="bg-warning">
                <td align="center">1.</td>
                <td align="center">19AI414</td>
                <td>Fundamentals of Web Application Development (FWAD)</td>
            </tr>
            <tr class="bg-danger">
                <td align="center">2.</td>
                <td align="center">19CS305</td>
                <td>COMPUTER ARCHITECTURE (CA)</td>
            </tr>
            <tr class="bg-success">
                <td align="center">3.</td>
                <td align="center">19AI301</td>
                <td>PYTHON PROGRAMMING (PY)</td>
            </tr>
            <tr class="bg-primary">
                <td align="center">4.</td>
                <td align="center">19MA211</td>
                <td>STATISTICS AND NUMERICAL METHODS (SNMD)</td>
            </tr>
            <tr class="bg-warning">
                <td align="center">5.</td>
                <td align="center">19EN101</td>
                <td>COMMUNICATIVE ENGLISH(CE)</td>
            </tr>
            <tr class="bg-danger">
                <td align="center">6.</td>
                <td align="center">19AI302</td>
                <td>ENGINEERING DESIGN AND MODELLING (EDM)</td>
            </tr>
            <tr class="bg-success">
                <td align="center">7.</td>
                <td align="center">19EE404</td>
                <td>DIGITAL ELECTRONICS</td>
            </tr>
        </table>
    </body>
</html>

## OUTPUT:

<img width="1897" height="890" alt="Screenshot 2026-12-13 144504" src="https://github.com/user-attachments/assets/31d05878-6292-4d60-ac56-72c20aebf4e7" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
