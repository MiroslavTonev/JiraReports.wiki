# User Guide

## To use the api from Post_Request branch use the following request:

HTTP:POST

Headers:
Accept:application/json

Body:
{
    "fileType": "json",
    "fileName": "jiraResult",
    "fileDestination": "/home/Miroslav/Downloads/",
    "startAt": 0,
    "maxResults": 300
}

**Update the values in the body according to your requirements.**

fileType accepts json or xml. This field is enum and can accept only those values!

## To use the api from Get# _Request branch use the following request:

HTTP:POST

Headers:
Accept:application/json

Body:
{
    "fileType":"json",
    "fileName":"jiraResult",
    "fileDestination":"/home/Miroslav/Downloads/"
}

**Update the values in the body according to your requirements.**

fileType accepts json or xml. This field is enum and can accept only those values!
