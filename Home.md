# Welcome to the apimonitor wiki!

## 1.0 Overview
This is a mule application that you can deploy both on prem and also on cloud hub to monitor URLs, in a nutshell, what this program does is that it will ping URLs that you pass to it via an inbound payload. If the URL is down this api will send an email notification to the designated recipients. What is cool about this application is that it has baked in object store, to store the state of the last ping result, with this in place the program would have the smarts to send an appropriate number of notifications to the designated recipients and not bombard or spam the recipients with too many notifications (email).

You could extend this program to also send slack notification, twitter, facebook etc.

![Overview Concept](https://github.com/kianting/apimonitor/blob/master/image/Figure10.png)

**Figure 1.0**

Figure 1.0 shows an abstract diagram on what the API monitor expects. Users would submit a json payload consisting of an array of target urls to be pinged by API monitor. In conjunction with the target url users would also need to specify notification interval, the notification interval is useful in that users won't be spammed with notification messages if the ping very frequent e.g. 5 seconds. For instance if the notification interval is set to 1 hour, and users are trying to ping a target url that is down for every minute, and if the target url is down for 2 hours, then users would essentially only receive 2 notification emails (instead of getting one email every minute where the target url is down). Figure 1.0a shows an example of an input payload.
![Input Payload](https://github.com/kianting/apimonitor/blob/master/image/Figure10a.png)

**Figure 1.0a**

If the URL is pingable then API monitor would set isUp to true (green), otherwise it would set isUp to false and send out a notification to the user. The output payload from API monitor would contain enriched data like the timestamp on which the URL is pinged and also the status of the url.

The returned notification timestamp would be the same as previous notification timestamp if the notification interval has not expired. If the notification interval has expired then it would be updated with new timestamp.

The output json payload would also have the latest timestamp on the current ping attempt. Figure 1.0b shows an example of a JSON output payload.

![ouput payload](https://github.com/kianting/apimonitor/blob/master/image/Figure10b.png)

**Figure 1.0b**