Pt. I: Set up a server build on your AWS EC2 Instance.

Create & configure an AWS EC2 Windows instance.
In EC2 instances, create a new instance. Be sure to keep the PEM key.
Set inbound/outbound security rules like so:
Allocate an Elastic IP and associate it with the instance.

Build your game.
Configure the Network Manager in your project as appropriate:
If using HTTPS secure connection, tick the “Client Uses Wss” and “SSL Enabled” boxes.
Else, leave both boxes unticked.
Build your game using the Windows platform. Be sure to tick the “Server Build” box.
Compress & upload your game to your Google Drive.

Running your build on the Remote Desktop Client.
Connect to the RDP client (you will need to upload your PEM key to see the password).
Add TCP and UDP rules to the virtual machine
Enable javascript, downloads, etc. in the browser settings.
Go to Google Drive and download the server build. Unzip the build and run the game executable.


Pt. II: Set up WebGL client on hosted website.
WebGL Setup
Create your WebGL build on Unity.
Create a bucket in AWS S3
Uncheck “block all public access”
Enable bucket versioning
Upload all your WebGL files in that bucket
This should include the Build files themselves, index.html, and TemplateData files
Select all files and change permissions to “read only” for everyone (public access)
Copy the object URL of the index. html file

Website Setup
Get a website domain (through Squarespace or any other site)
Create a website through Squarespace using a blank template
Create a blank section with a single empty textbox on the main page
Click the plus sign of the textbox and select “code”
Upload this code block into the code section:
<iframe src="paste index.html URL here" 
  overflow:hidden; 
width="100%" 
height="650px"
title="VRMap" 
scrolling="no" 
overflow="hidden"
overflow-y="hidden"
allowfullscreen="true";>

Browser not compatible.

</iframe>
Modify the width and height as you wish.
The webGL build of your game should start loading in the box




Pt. III: Add an SSL certificate to the server build folder.

At this point you can join the server through localhost on the site and connect to the server with an insecure connection, but to use HTTPS you’ll need to add an SSL certificate into your server build folder.

Create a domain for your server in AWS, this may take a day
Once your domain has been approved, configure its DNS settings so that the domain is pointing to the elastic IP of your EC2 instance.
Follow this guide exactly using this same domain: https://github.com/MirrorNetworking/SimpleWebTransport/blob/master/HowToCreateSSLCert.md

Notes: 
To install openssl on the windows instance first download and install chocolatey.
Next, add openssl to your path by going to settings.
