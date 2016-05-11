To install a new copy of QDP, the whole GitHub repository has to be downloaded from the following link:

https://github.com/soosgyul/QDP---Quick-Deploy-Package/archive/master.zip

The contents of the zip file have to be extracted and transferred to the webhost server. For detailed information on how to copy files to your server, please refer to the webhost’s documentation.

## 2.1 System requirements

The QDP at this point requires an Apache server v2.2 or newer with PHP version of 5.4.17 or newer. In PHP the JSON parser has to be enabled.

The back-end also requires JavaScript to be enabled in the browser it is viewed on.

## 2.2 Installation process

When the QDP files have been placed onto the server, the domain name of the site or the exact address has to be visited in a web browser. For compatibility issues, the Google Chrome browser is recommended, but any modern browser should work.

www.example.com

or

www.example.com/subfolder

The installation process should be started at this point.

The following information needs to be entered at this point:
* The name of the website
* The username of the first admin account
* The password of the admin account
Any other site related settings can be found in the Global Settings tab, after the installation has finished.

It is possible to store the login details of the admin account on the server on different locations:

The root of the admin folder – Not recommended, because it may be possible for an attacker to get the contents of the login details file.
Only use this option if the admin folder will be removed after deployment and leaving login details on an unknown server is undesirable.
Outside the public_html or www folder – This option is recommended since it provides extra protection, by not exposing the contents of the login details file, keeping it in a not publicly available location.
When the “Save” button has been pressed, the entered details are saved to the server and the installation file is deleted from the server preventing any possible attacker to create new login credentials for himself.

## 2.3 Reinstalling the QDP

If an error has been made during installation that is preventing the access to the back-end, it is possible re-upload the “install.php” file to the root directory of the site, and restarting the installation. This reinstall procedure can be used, if accidentally all users have been deleted, or wrong password has been entered. During reinstall any previously set global settings are reserved.

## 2.4 Accessing the back-end

The back-end of a QDP site enables the administrator to manage the main navigation bar, the content of the site and various site settings.

The back-end can be reached by typing “/admin” after the current domain name. For example:

www.example.com -> www.example.com/admin

At this point a login window appears, where the previously set up username and password should be entered. After a successful login the main interface of the back-end is presented to the user.

If login is unsuccessful a “HTTP Error 401 - Unauthorized: Access is denied due to invalid credentials” error is displayed.
