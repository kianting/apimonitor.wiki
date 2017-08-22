# Welcome to the apimonitor wiki!

## 1.0 Overview
This is a mule application that you can deploy both on prem and also on cloud hub to monitor URLs, in a nutshell, what this program does is that it will ping URLs that you pass to it via an inbound payload. If the URL is down this api will send an email notification to the designated recipients. What is cool about this application is that it has baked in object store, to store the state of the last ping result, with this in place the program would have the smarts to send an appropriate number of notifications to the designated recipients and not bombard or spam the recipients with too many notifications (email).

You could extend this program to also send slack notification, twitter, facebook etc.


