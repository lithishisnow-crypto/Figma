# Ex09 Event Registration Web Application
# Date:
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
home page

<!DOCTYPE html>
<html>
<head>
    <title>TECHNOVATE 2026</title>

    <style>
        body {
            background-color: #17152E;
            color: white;
            font-family: Arial;
            text-align: center;
            margin: 0;
        }

        nav {
            background-color: #24213F;
            padding: 20px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
        }

        .main {
            padding: 50px;
        }

        h1 {
            font-size: 55px;
        }

        .year {
            color: #A78BFA;
        }

        button {
            background-color: #6C4CF1;
            color: white;
            padding: 15px 30px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            cursor: pointer;
        }

        button:hover {
            background-color: #8B72F5;
        }

        .events {
            display: flex;
            justify-content: center;
            gap: 20px;
            padding: 20px;
        }

        .card {
            background-color: #24213F;
            padding: 25px;
            width: 250px;
            border-radius: 10px;
        }
    </style>
</head>

<body>

    <nav>
        <b>TECHNOVATE 2026</b>

        <a href="index.html">HOME</a>
        <a href="#about">ABOUT</a>
        <a href="#events">EVENTS</a>
        <a href="#schedule">SCHEDULE</a>
        <a href="registration.html">REGISTER</a>
    </nav>

    <div class="main" id="about">

        <h1>TECHNOVATE <span class="year">2026</span></h1>

        <h3>THE FUTURE STARTS HERE</h3>

        <p>
            Join us for an exciting technology festival featuring
            innovation, coding, robotics and creativity.
        </p>

        <h3>20 DECEMBER 2026 | 9:00 AM ONWARDS</h3>

        <p>Saveetha Engineering College, Chennai</p>

        <br>

        <button onclick="window.location.href='registration.html'">
            REGISTER NOW
        </button>

    </div>

    <h2 id="events">EXPLORE OUR EVENTS</h2>

    <div class="events">

        <div class="card">
            <h3>CODING</h3>
            <p>Programming challenges and competitions.</p>
        </div>

        <div class="card">
            <h3>ROBOTICS</h3>
            <p>Explore robotics and automation.</p>
        </div>

        <div class="card">
            <h3>INNOVATION</h3>
            <p>Discover creative technology ideas.</p>
        </div>

    </div>

</body>
</html>

registration


<!DOCTYPE html>
<html>
<head>
    <title>TECHNOVATE 2026 - Registration</title>

    <style>
        body {
            background-color: #17152E;
            color: white;
            font-family: Arial;
            text-align: center;
            margin: 0;
        }

        nav {
            background-color: #24213F;
            padding: 20px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
        }

        .container {
            background-color: #24213F;
            width: 450px;
            margin: 40px auto;
            padding: 30px;
            border-radius: 10px;
        }

        input, select {
            width: 90%;
            padding: 12px;
            margin: 10px;
            border: none;
            border-radius: 5px;
            box-sizing: border-box;
        }

        button {
            background-color: #6C4CF1;
            color: white;
            padding: 14px 25px;
            border: none;
            border-radius: 5px;
            font-size: 16px;
            cursor: pointer;
        }

        button:hover {
            background-color: #8B72F5;
        }
    </style>
</head>

<body>

    <nav>
        <b>TECHNOVATE 2026</b>
        <a href="index.html">HOME</a>
        <a href="index.html#events">EVENTS</a>
    </nav>

    <div class="container">

        <h1>EVENT REGISTRATION</h1>

        <p>Register for TECHNOVATE 2026</p>

        <form action="confirmation.html" method="get">

            <input type="text" name="name"
                   placeholder="Full Name" required>

            <input type="email" name="email"
                   placeholder="Email Address" required>

            <input type="tel" name="phone"
                   placeholder="Phone Number" required>

            <input type="text" name="college"
                   placeholder="College Name" required>

            <input type="text" name="department"
                   placeholder="Department" required>

            <select name="year" required>
                <option value="">Select Year of Study</option>
                <option>First Year</option>
                <option>Second Year</option>
                <option>Third Year</option>
                <option>Fourth Year</option>
            </select>

            <select name="event" required>
                <option value="">Select Event</option>
                <option>Coding</option>
                <option>Robotics</option>
                <option>Innovation</option>
            </select>

            <br><br>

            <button type="submit">SUBMIT REGISTRATION</button>

        </form>

    </div>

    <p>© 2026 TECHNOVATE | Saveetha Engineering College</p>

</body>
</html>
confirmation

<!DOCTYPE html>
<html>
<head>
    <title>Registration Successful</title>

    <style>
        body {
            background-color: #17152E;
            color: white;
            font-family: Arial;
            text-align: center;
            margin: 0;
        }

        nav {
            background-color: #24213F;
            padding: 20px;
        }

        .container {
            background-color: #24213F;
            width: 500px;
            margin: 100px auto;
            padding: 40px;
            border-radius: 10px;
        }

        h1 {
            color: #A78BFA;
        }

        button {
            background-color: #6C4CF1;
            color: white;
            padding: 15px 30px;
            border: none;
            border-radius: 5px;
            font-size: 16px;
            cursor: pointer;
        }
    </style>
</head>

<body>

    <nav>
        <b>TECHNOVATE 2026</b>
    </nav>

    <div class="container">

        <h1>✓</h1>

        <h2>REGISTRATION SUCCESSFUL!</h2>

        <p>Thank you for registering for TECHNOVATE 2026.</p>

        <p>We look forward to seeing you!</p>

        <h3>20 DECEMBER 2026</h3>

        <p>Saveetha Engineering College, Chennai</p>

        <br>

        <a href="index.html">
            <button>BACK TO HOME</button>
        </a>

    </div>

    <p>© 2026 TECHNOVATE</p>

</body>
</html>

# OUTPUT:
<img width="1916" height="856" alt="Screenshot 2026-12-06 191034" src="https://github.com/user-attachments/assets/79ff0cf6-b133-4f13-94c9-7f0e03aa1146" />
<img width="1911" height="1072" alt="Screenshot 2026-12-06 191101" src="https://github.com/user-attachments/assets/c5c5813a-b67e-482c-bb6a-4269ee129d12" />
<img width="1917" height="973" alt="Screenshot 2026-12-06 191208" src="https://github.com/user-attachments/assets/266973ca-f731-4869-afa7-8474cc88df5f" />

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
