                                LOST&FOUND

The Lost and Found Website is a web-based platform developed to help users report, search, and recover lost or found items easily and efficiently. It provides a centralized system where users can submit details about items they have lost or found, making the recovery process faster and more organized.

The website allows users to create posts by entering important information such as the item name, description, category, location where it was lost or found, date, contact details, and an optional image. These posts are then displayed on the website so that other users can browse through them and identify matching items.

The system is designed with two main sections: user side and admin side. On the user side, individuals can register/login, post lost or found items, and view available listings. On the admin side, the administrator can manage users, verify posts, remove inappropriate content, and maintain the overall functionality of the website.

This project is useful for schools, colleges, universities, offices, and public communities, where items are often misplaced. By digitizing the traditional lost-and-found process, the website reduces confusion, saves time, and increases the chances of returning belongings to their rightful owners.

The Lost and Found Website is developed using HTML, CSS, PHP, MySQL, and XAMPP, making it a practical and user-friendly solution for managing lost and found records online.

                          Prerequisites
MYSQL
XAMPP
PHP
                         Installation Steps

Installation Steps to Run the Lost and Found Website on XAMPP

To run the Lost and Found Website on a local system using XAMPP, follow the steps below:

1. Install XAMPP
  During installation, make sure Apache and MySQL are selected.
2. Start XAMPP Services
Open the XAMPP Control Panel.
Click Start for:
Apache
MySQL
Ensure both services are running successfully (green status).

3. Copy Project Folder to htdocs
Locate your Lost and Found Website project folder.
Copy the project folder into the XAMPP htdocs directory.

Example path:

C:\xampp\htdocs\Lost_found

Here, Lost_found is the project folder name.

4. Create the Database

Open your browser and go to:
http://localhost/phpmyadmin
Click New in phpMyAdmin.
Create a database with the name:
lost_found

5. Import the SQL File
Select the lost_found database in phpMyAdmin.
Click on the Import tab.
Choose the project’s SQL file (for example: lost_found.sql).
Click Go to import all required tables.

This will create tables such as users, lost_items, found_items, admin, etc. (depending on your project structure).

6. Configure Database Connection
Open the project’s database configuration file, usually:
config.php

or

config/config.php
Update the database connection settings:
<?php
$conn = mysqli_connect("localhost", "root", "", "lost_found");

if (!$conn) {
    die("Database connection failed: " . mysqli_connect_error());
}
?>
Default XAMPP MySQL settings:
Host: localhost
Username: root
Password: (leave blank by default)
Database Name: lost_found
7. Run the Project in Browser
Open your browser.
Enter the project URL:
http://localhost/Lost_found/

Replace Lost_found with your actual project folder name if different.

                           Video Integration
https://youtu.be/Q2WG6ogQIOg
