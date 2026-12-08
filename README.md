# EX01 Developing a Simple Webserver

# Date:08-12-2026
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM:
~~~
{% load static %}
<!DOCTYPE html>
<html>
<head>
    <title>My Web Server</title>
    <link rel="stylesheet" href="{% static 'style.css' %}">
</head>
<body>
    <div class="box">
        <h1>Welcome to My Web Server 🚀</h1>
        <p>This is my first web server experiment.</p>
        <button>Click Here</button>
        <div class="ip-box">
            <p>🌐 Your IP: <b>{{ visitor_ip }}</b></p>
            <p>🖥️ Server IP: <b>{{ server_ip }}</b></p>
        </div>
    </div>
</body>
</html>
~~~
# OUTPUT:
<img width="1885" height="1045" alt="Screenshot 2026-12-08 115325" src="https://github.com/user-attachments/assets/c9ea9dd0-362a-4fee-952f-cd576eaf04b5" />

# RESULT:
The program for implementing simple webserver is executed successfully.
