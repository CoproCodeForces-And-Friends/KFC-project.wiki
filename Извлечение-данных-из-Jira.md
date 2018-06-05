Описание апишки: https://docs.atlassian.com/jira/REST/server/#api/2/issue-getIssue

Описание WebHook'a : https://developer.atlassian.com/jiradev/jira-apis/webhooks

Пример вызова: https://jira.atlassian.com/rest/api/latest/issue/JRA-9, и вот сама задача, инфу о которой получаем в этом запросе https://jira.atlassian.com/browse/JRASERVER-9

Пример результата:
```json
{
    "expand": "renderedFields,names,schema,operations,editmeta,changelog,versionedRepresentations",
    "id": "10002",
    "self": "http://www.example.com/jira/rest/api/2/issue/10002",
    "key": "EX-1",
    "fields": {
        "watcher": {
            "self": "http://www.example.com/jira/rest/api/2/issue/EX-1/watchers",
            "isWatching": false,
            "watchCount": 1,
            "watchers": [
                {
                    "self": "http://www.example.com/jira/rest/api/2/user?username=fred",
                    "name": "fred",
                    "displayName": "Fred F. User",
                    "active": false
                }
            ]
        },
        "attachment": [
            {
                "self": "http://www.example.com/jira/rest/api/2.0/attachments/10000",
                "filename": "picture.jpg",
                "author": {
                    "self": "http://www.example.com/jira/rest/api/2/user?username=fred",
                    "name": "fred",
                    "avatarUrls": {
                        "48x48": "http://www.example.com/jira/secure/useravatar?size=large&ownerId=fred",
                        "24x24": "http://www.example.com/jira/secure/useravatar?size=small&ownerId=fred",
                        "16x16": "http://www.example.com/jira/secure/useravatar?size=xsmall&ownerId=fred",
                        "32x32": "http://www.example.com/jira/secure/useravatar?size=medium&ownerId=fred"
                    },
                    "displayName": "Fred F. User",
                    "active": false
                },
                "created": "2017-11-16T10:45:57.666+0000",
                "size": 23123,
                "mimeType": "image/jpeg",
                "content": "http://www.example.com/jira/attachments/10000",
                "thumbnail": "http://www.example.com/jira/secure/thumbnail/10000"
            }
        ],
        "sub-tasks": [
            {
                "id": "10000",
                "type": {
                    "id": "10000",
                    "name": "",
                    "inward": "Parent",
                    "outward": "Sub-task"
                },
                "outwardIssue": {
                    "id": "10003",
                    "key": "EX-2",
                    "self": "http://www.example.com/jira/rest/api/2/issue/EX-2",
                    "fields": {
                        "status": {
                            "iconUrl": "http://www.example.com/jira//images/icons/statuses/open.png",
                            "name": "Open"
                        }
                    }
                }
            }
        ],
        "description": "example bug report",
        "project": {
            "self": "http://www.example.com/jira/rest/api/2/project/EX",
            "id": "10000",
            "key": "EX",
            "name": "Example",
            "avatarUrls": {
                "48x48": "http://www.example.com/jira/secure/projectavatar?size=large&pid=10000",
                "24x24": "http://www.example.com/jira/secure/projectavatar?size=small&pid=10000",
                "16x16": "http://www.example.com/jira/secure/projectavatar?size=xsmall&pid=10000",
                "32x32": "http://www.example.com/jira/secure/projectavatar?size=medium&pid=10000"
            },
            "projectCategory": {
                "self": "http://www.example.com/jira/rest/api/2/projectCategory/10000",
                "id": "10000",
                "name": "FIRST",
                "description": "First Project Category"
            }
        },
        "comment": [
            {
                "self": "http://www.example.com/jira/rest/api/2/issue/10010/comment/10000",
                "id": "10000",
                "author": {
                    "self": "http://www.example.com/jira/rest/api/2/user?username=fred",
                    "name": "fred",
                    "displayName": "Fred F. User",
                    "active": false
                },
                "body": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Pellentesque eget venenatis elit. Duis eu justo eget augue iaculis fermentum. Sed semper quam laoreet nisi egestas at posuere augue semper.",
                "updateAuthor": {
                    "self": "http://www.example.com/jira/rest/api/2/user?username=fred",
                    "name": "fred",
                    "displayName": "Fred F. User",
                    "active": false
                },
                "created": "2017-11-16T10:45:57.289+0000",
                "updated": "2017-11-16T10:45:57.289+0000",
                "visibility": {
                    "type": "role",
                    "value": "Administrators"
                }
            }
        ],
        "issuelinks": [
            {
                "id": "10001",
                "type": {
                    "id": "10000",
                    "name": "Dependent",
                    "inward": "depends on",
                    "outward": "is depended by"
                },
                "outwardIssue": {
                    "id": "10004L",
                    "key": "PRJ-2",
                    "self": "http://www.example.com/jira/rest/api/2/issue/PRJ-2",
                    "fields": {
                        "status": {
                            "iconUrl": "http://www.example.com/jira//images/icons/statuses/open.png",
                            "name": "Open"
                        }
                    }
                }
            },
            {
                "id": "10002",
                "type": {
                    "id": "10000",
                    "name": "Dependent",
                    "inward": "depends on",
                    "outward": "is depended by"
                },
                "inwardIssue": {
                    "id": "10004",
                    "key": "PRJ-3",
                    "self": "http://www.example.com/jira/rest/api/2/issue/PRJ-3",
                    "fields": {
                        "status": {
                            "iconUrl": "http://www.example.com/jira//images/icons/statuses/open.png",
                            "name": "Open"
                        }
                    }
                }
            }
        ],
        "worklog": [
            {
                "self": "http://www.example.com/jira/rest/api/2/issue/10010/worklog/10000",
                "author": {
                    "self": "http://www.example.com/jira/rest/api/2/user?username=fred",
                    "name": "fred",
                    "displayName": "Fred F. User",
                    "active": false
                },
                "updateAuthor": {
                    "self": "http://www.example.com/jira/rest/api/2/user?username=fred",
                    "name": "fred",
                    "displayName": "Fred F. User",
                    "active": false
                },
                "comment": "I did some work here.",
                "updated": "2017-11-16T10:45:57.676+0000",
                "visibility": {
                    "type": "group",
                    "value": "jira-developers"
                },
                "started": "2017-11-16T10:45:57.676+0000",
                "timeSpent": "3h 20m",
                "timeSpentSeconds": 12000,
                "id": "100028",
                "issueId": "10002"
            }
        ],
        "updated": 1,
        "timetracking": {
            "originalEstimate": "10m",
            "remainingEstimate": "3m",
            "timeSpent": "6m",
            "originalEstimateSeconds": 600,
            "remainingEstimateSeconds": 200,
            "timeSpentSeconds": 400
        }
    },
    "names": {
        "watcher": "watcher",
        "attachment": "attachment",
        "sub-tasks": "sub-tasks",
        "description": "description",
        "project": "project",
        "comment": "comment",
        "issuelinks": "issuelinks",
        "worklog": "worklog",
        "updated": "updated",
        "timetracking": "timetracking"
    },
    "schema": {}
}
``` 
В основе json'a, который получается через Api jira лежит следующий формат
```
{  
   "expand":"renderedFields,names,schema,operations,editmeta,changelog,versionedRepresentations",
   "id":"10148",
   "self":"https://jira.atlassian.com/rest/api/latest/issue/10148",
   "key":"JRASERVER-9",
   "fields":{ 
   }
}
```
Где нас интересует следующее
* _key_ - Номер задачи, например JRASERVER-9
* _fields_ - огромный набор различных полей.
Из всего набора полей в _fields_ нужными для нашей задачи являются поля
* _created_ - дата создания
* _updated_ - дата изменения
* _resolutiondate_ - дата решения задачи
* _description_ - описание задачи
* создатель задачи
```
"creator":{  
         "self":"https://jira.atlassian.com/rest/api/2/user?username=mike%40atlassian.com",
         "name":"mike@atlassian.com",
         "key":"mike@atlassian.com",
         "emailAddress":"mike at atlassian dot com",
         "avatarUrls":{  
         },
         "displayName":"Mike Cannon-Brookes",
         "active":true,
         "timeZone":"Australia/Sydney"
      }
```
* Исполнителель, может быть Null
```
      "assignee":{  
         "self":"https://jira.atlassian.com/rest/api/2/user?username=mike%40atlassian.com",
         "name":"mike@atlassian.com",
         "key":"mike@atlassian.com",
         "emailAddress":"mike at atlassian dot com",
         "avatarUrls":{  
         },
         "displayName":"Mike Cannon-Brookes",
         "active":true,
         "timeZone":"Australia/Sydney"
      }
```
* Статус задачи
```
      "status":{  
         "self":"https://jira.atlassian.com/rest/api/2/status/6",
         "description":"The issue is considered finished, the resolution is correct. Issues which are not closed can be reopened.",
         "iconUrl":"https://jira.atlassian.com/images/icons/statuses/closed.png",
         "name":"Closed",
         "id":"6",
         "statusCategory":{  
            "self":"https://jira.atlassian.com/rest/api/2/statuscategory/3",
            "id":3,
            "key":"done",
            "colorName":"green",
            "name":"Done"
         }
```
* Связь с другими запросами
```
"issuelinks":[  
         {  
            "id":"50308",
            "self":"https://jira.atlassian.com/rest/api/2/issueLink/50308",
            "type":{  
               "id":"10020",
               "name":"Blocker",
               "inward":"is blocked by",
               "outward":"blocks",
               "self":"https://jira.atlassian.com/rest/api/2/issueLinkType/10020"
            },
            "outwardIssue":{  
               "id":"126823",
               "key":"JSWSERVER-2855",
               "self":"https://jira.atlassian.com/rest/api/2/issue/126823",
               "fields":{  
                  "summary":"GreenHopper Hourly Burndown Gadget - Update Every 15 Minutes or as Scheduled",
                  "status":{  
                     "self":"https://jira.atlassian.com/rest/api/2/status/6",
                     "description":"The issue is considered finished, the resolution is correct. Issues which are not closed can be reopened.",
                     "iconUrl":"https://jira.atlassian.com/images/icons/statuses/closed.png",
                     "name":"Closed",
                     "id":"6",
                     "statusCategory":{  
                        "self":"https://jira.atlassian.com/rest/api/2/statuscategory/3",
                        "id":3,
                        "key":"done",
                        "colorName":"green",
                        "name":"Done"
                     }
                  },
                  "issuetype":{  
                     "self":"https://jira.atlassian.com/rest/api/2/issuetype/10000",
                     "id":"10000",
                     "description":"",
                     "iconUrl":"https://jira.atlassian.com/secure/viewavatar?size=xsmall&avatarId=51505&avatarType=issuetype",
                     "name":"Suggestion",
                     "subtask":false,
                     "avatarId":51505
                  }
               }
            }
         }
...
```

Чтобы вывести историю таска, нужно в параметрах к запросу указать параметр expand=changelog, пример:
https://jira.atlassian.com/rest/api/latest/issue/JRA-9?expand=changelog
В результате к Fields Добавляется следующий набор полей
```
"changelog":{  
      "startAt":0,
      "maxResults":111,
      "total":111,
      "histories":[  
         {  
            "id":"10614",
            "author":{  
               "self":"https://jira.atlassian.com/rest/api/2/user?username=mike%40atlassian.com",
               "name":"mike@atlassian.com",
               "key":"mike@atlassian.com",
               "emailAddress":"mike at atlassian dot com",
               "avatarUrls":{  
                  "48x48":"https://avatar-cdn.atlassian.com/b1a3871fb560dc486b6636467e9802fe?d=mm&s=48",
                  "24x24":"https://avatar-cdn.atlassian.com/b1a3871fb560dc486b6636467e9802fe?d=mm&s=24",
                  "16x16":"https://avatar-cdn.atlassian.com/b1a3871fb560dc486b6636467e9802fe?d=mm&s=16",
                  "32x32":"https://avatar-cdn.atlassian.com/b1a3871fb560dc486b6636467e9802fe?d=mm&s=32"
               },
               "displayName":"Mike Cannon-Brookes",
               "active":true,
               "timeZone":"Australia/Sydney"
            },
            "created":"2002-02-08T05:08:00.000+0000",
            "items":[  
               {  
                  "field":"Project",
                  "fieldtype":"jira",
                  "from":null,
                  "fromString":" ",
                  "to":null,
                  "toString":"JIRA"
               }
            ]
         }
     }
```
