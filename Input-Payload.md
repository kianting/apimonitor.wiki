# 1.0 Sample Input Payload
A sample input payload would look like the following. There are raml specifications in the source that would give you more elaboration on what each fields means and how it is used.
`[
{  "name" : "production property api",
   "url": "https://github.com",
   "port": 443,
   "notificaitonInterval" : 
   {
      "hour":0,
      "minutes": 0,
      "seconds": 10
   }
},
{  "name" : "Google website",
   "url": "http://www.google.com",
   "port": 80,
   "notificaitonInterval" : 
   {
      "hour":0,
      "minutes": 0,
      "seconds": 10
   }
}
]`

And a sample output payload would be
`[
    {
        "isUp": true,
        "name": "production property api",
        "notificaitonInterval": {
            "hour": 0,
            "minutes": 0,
            "seconds": 10
        },
        "port": 443,
        "timeStamp": "Tue Aug 22 17:09:07 NZST 2017",
        "url": "https://api.ccc.govt.nz/properties/v1/sales"
    },
    {
        "isUp": true,
        "name": "Google website",
        "notificaitonInterval": {
            "hour": 0,
            "minutes": 0,
            "seconds": 10
        },
        "port": 80,
        "timeStamp": "Tue Aug 22 17:09:11 NZST 2017",
        "url": "http://www.google.com"
    }
]`