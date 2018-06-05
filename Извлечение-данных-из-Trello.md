 Trello поддерживает webhooks, пожробнее можно прочитать об этом [тут](https://developers.trello.com/v1.0/page/webhooks). 

Подробно всё API описано [здесь](https://trello.readme.io/reference).

В trello используется следующая иерархия:
* организация
  * участники
  * доски
   * задачи

Организация:
* _id_
* _desc_
* _idBoards_
* _displayName_
* _name_ - The programmatic name for the team. For example: trelloinc
* _url_
* _memberships_ - массив объектов участников

Доска:
* _id_
* _name_
* _desc_
* _idOrganization_ - id организации, которой принадлежит доска
* _labelNames_ - все теги доски

Задача (карточка)
* _name_ - имя карточки.
* _desc_ - описание задачи.
* _idChecklists_ - в описании задачи может быть чеклист, его можно парсить как часть описания задачи.
* _closed_ - закрыта ли задача.
* _dateLastActivity_ - дата последних изменений задачи.
* _due_ - дата, к которой нужно выполнить задачу (deadline). Не нашёл возможности указать story point бес использования расширений.
* _idMembers_ - список id участников. Id создателя просто так получить нельзя, это делается хитрыми способами.
* _idBoard_ - id доски, к которой привязана задача.
* _idLabels_ - id тега. Теги хранятся в отдельной сущности Lists.
* _idList_ - id столбца в котором находится задача (например: ToDo, Progress, Code review итд)
* можно получать лог изменений задачи
* связи между задачами существуют в виде вложений (attachments) подобно картинкам.
* дата создания - зашифрована в id карточки.

Участник:
* _id_
* _email_
* _fullName_
* _idBoards_ - список id досок которым пользователь имеет доступ.
* _idOrganizations_
* _username_

Так как trello сам по себе обладает скромным функционалом, но поддерживает большое количество расширений, то необходимо изучить, как они влияют на извлекаемые данные и как в целом с ними работать. 

Пример данных, получаемых в ответ на запрос карточки через API:

Запрос: 
````
https://api.trello.com/1/cards/SDmaAwz9
````
Ответ:
```json
{
  "id": "560bf4dd7139286471dc009c",
  "badges": {
    "votes": 0,
    "viewingMemberVoted": false,
    "subscribed": true,
    "fogbugz": "",
    "checkItems": 0,
    "checkItemsChecked": 0,
    "comments": 0,
    "attachments": 2,
    "description": false,
    "due": null,
    "dueComplete": false
  },
  "checkItemStates": [
    
  ],
  "closed": false,
  "dueComplete": false,
  "dateLastActivity": "2017-06-26T17:39:49.583Z",
  "desc": "",
  "descData": null,
  "due": null,
  "email": null,
  "idBoard": "560bf4298b3dda300c18d09c",
  "idChecklists": [
    
  ],
  "idList": "560bf44ea68b16bd0fc2a9a9",
  "idMembers": [
    "556c8537a1928ba745504dd8"
  ],
  "idMembersVoted": [
    
  ],
  "idShort": 9,
  "idAttachmentCover": "5944a06460ed0bee471ad8e0",
  "manualCoverAttachment": false,
  "labels": [
    {
      "id": "560bf42919ad3a5dc29f33c5",
      "idBoard": "560bf4298b3dda300c18d09c",
      "name": "Visited",
      "color": "green",
      "uses": 15
    }
  ],
  "idLabels": [
    "560bf42919ad3a5dc29f33c5"
  ],
  "name": "Grand Canyon National Park",
  "pos": 16384,
  "shortLink": "nqPiDKmw",
  "shortUrl": "https://trello.com/c/nqPiDKmw",
  "subscribed": true,
  "url": "https://trello.com/c/nqPiDKmw/9-grand-canyon-national-park"
}
```
