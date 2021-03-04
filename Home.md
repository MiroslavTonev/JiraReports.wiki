# User Guide

## Get the issues by using default maximum count of the results:

HTTP:POST http://localhost:8080/getIssuesDefaultCount


Headers:
Accept:application/json

Body:
{
    "fileType":"json",
    "fileName":"jiraResult",
    "fileDestination":"/home/Miroslav/Downloads/"
}

**Update the values in the body according to your requirements.**

fileType accepts json or xml. This fields are enum and can accept only those values!

## Get the issues by setting up how many results you want:

This version of the application gives you the option to set the maximum results of the fetched issues and from which index you'd like to start. The fields that have to be updated are startAt and maximumResults. The default values are startAt=0 and maximumResults=50.

HTTP:POST http://localhost:8080/getIssues

Headers:
Accept:application/json

Body:
{
    "fileType": "json",
    "fileName": "jiraResult",
    "fileDestination": "/home/Miroslav/Downloads/",
    "startAt": 0,
    "maxResults": 100
}

**Update the values in the body according to your requirements.**

fileType accepts json or xml. This fields are enum and can accept only those values!


## Test the default behavior of Jira Rest Api
To test the Jira Rest Api response without using the current application use the following request

HTTP:GET https://jira.atlassian.com/rest/api/2/search?jql=issuetype%20IN%20(Bug,%20Documentation,%20Enhancement)%20AND%20UPDATED%20%3E%20startOfWeek()