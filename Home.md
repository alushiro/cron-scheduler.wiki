Welcome to the cron-scheduler wiki!
endpoint: endpoint 
cronExpresion: In cron format, use [crontab guru](https://crontab.guru/)
description: just a comment
flagActive: true/false 
`{
  "cron": [
    {
      "endpoint": "http://localhost:3000/status",
      "cronExpression": "*/1 * * * *",
      "description": "first Job",
      "flagActive" : true
    },
    {
      "endpoint": "http://localhost:3000/status",
      "cronExpression": "*/2 * * * *",
      "description": "2nd Job",
      "flagActive" : true
    },
    {
      "endpoint": "http://localhost:3000/status",
      "cronExpression": "*/2 * * * *",
      "description": "3rd Job",
      "flagActive" : false
    }
  ]
}`