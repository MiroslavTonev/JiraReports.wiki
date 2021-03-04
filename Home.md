# User Guide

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

## To use the api from Post_Request branch use the following request:

This version of the application gives you the option to set the maximum results of the fetched issues and from which index you'd like to start. The fields that have to be updated are startAt and maximumResults. The default values are startAt=0 and maximumResults=50.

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
