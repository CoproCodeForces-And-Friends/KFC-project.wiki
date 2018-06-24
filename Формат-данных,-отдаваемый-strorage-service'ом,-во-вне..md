Задача:
```js
{
   id: uuid,
   name: string,
   description: string,
   creationDate: string,
   changeDate: string,
   tracker: string,
   status: string,
   creatorId: int,
   executorId: int, //id разработчика, который делает задачу
   url: string,
   labels: [
      string,
   ],
   project: {
     id: uuid,
     name: string,
     url: string
   },
   relatedTasks: [
      {
         type: string,
         name: string,
         url: string,
         id: string
      }
   ],
   activity: [
      {
         memberId: string,
         memberName: string,
         type: string,
         date: string,
         oldValue: string,
         newValue: string,
      },
   ]
}
```

Проект:
```js
{
   id: string,
   name: string,
   description: string,
   organizationId: string,
   createDate: string,
   url: string,
   tracker: string
}
```

Организация:
```js
{
   id: string,
   name: string,
   description: string,
   url: string,
   tracker: string,
}
```
Участник:
```js
{
   id:string,
   name:string,
   email:string,
   organizationId: string,
   createDate: string,
   url: string,
   tracker: string,
   status: string //active | inactive
}
```