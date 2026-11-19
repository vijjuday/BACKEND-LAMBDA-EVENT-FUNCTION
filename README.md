## Backend AWS Lambda Event Function **

This project is a serverless backend built using AWS Lambda and Python.

When the Function URL is opened, it returns a list of users in JSON format.



#### \## Function Name

&#x20;    \*\* uday-backend-lambda-event-function

#### \## Tech Stack

&#x20;  Cloud: AWS LambdaLanguage: Python 3.12

&#x20; Region: us-east-1 (N. Virginia)

&#x20; Access: Function URL with Auth Type NONE(Public)



#### \## What This Function Does

&#x20;      This Lambda function does not use any database.

&#x20;      It returns a static list of 8 users with id, name, and email when invoked via Function URL.

&#x20;      

#### \## Lambda Code



&#x20;       import json



&#x20;   def lambda\_handler(event, context):

&#x20;      users = \[

&#x20;       {"id": 1, "name": "T Uday Kumar", "email": "uday@gmail.com"},

&#x20;       {"id": 2, "name": "T Vijaya Laxmi", "email": "vijaya@gmail.com"},

&#x20;       {"id": 3, "name": "T Avika", "email": "avika@gmail.com"},

&#x20;       {"id": 4, "name": "T aman Kumar", "email": "Aman@gmail.com"},

&#x20;       {"id": 5, "name": "T mallikarjun", "email": "arjun@gmail.com"},

&#x20;       {"id": 6, "name": "T Shantha", "email": "Shantha@gmail.com"},

&#x20;       {"id": 7, "name": "Viijaya", "email": "Vijaya@gmail.com"},

&#x20;       {"id": 8, "name": "Uday kumar", "email": "Uday@gmail.com"}

&#x20;   ]

&#x20;   return {

&#x20;       "statusCode": 200,

&#x20;       "headers": {"Content-Type": "application/json"},

&#x20;       "body": json.dumps(users)

&#x20;   }





#### \## How I Created It - Steps

&#x20;    1. Logged into AWS Console

&#x20;    2. Searched for Lambda and clicked Create function

&#x20;    3. Selected Author from scratch

&#x20;    4. Function Name: uday-backend-lambda-event-function

&#x20;    5. Runtime: Python 3.12

&#x20;    6. Pasted the above code in lambda\_function.py

&#x20;    7. Clicked Deploy

&#x20;    8. Went to Configuration > Function URL > Create function URL

&#x20;    9. Auth Type selected as NONE

&#x20;    10. Saved and copied the Function URL



#### \## Function URL (Live API)

&#x20;        javascripthttps://o7tmujar445d2qujesqayk2p240gildq.lambda-url.us-east-1.on.aws/

##### &#x20; \*\* How To Test

&#x20;        Open the Function URL in browser

&#x20;        It will show JSON output like this: json\[

&#x20;        {"id": 1, "name": "Uday Kumar", "email": "uday@gmail.com"},

&#x20;        {"id": 2, "name": "Vijaya Laxmi", "email": "vijaya@gmail.com"}

&#x20;       ]

## \## Permissions

## &#x20; \*\* Resource-based policy allows public access:

&#x20;          Sid: 

&#x20;          FunctionURLAllowPublicAccess

&#x20;          Principal: \*

&#x20;          Action: lambda:InvokeFunction

#### \## Output Screenshot

&#x20;          Add your Lambda Function URL output screenshot here.





\---T Uday Kumar

