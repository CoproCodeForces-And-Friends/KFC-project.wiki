Этим отличным средством пользуются разработчики мантиса для трекинга ишьюзов в самом мантисе.
Нормального описания апи за 2.7182 минуты я не нашел, кроме скромного примера для поиска по id issue,
без указания id он выводит 404. А еще он на пхп и мне пришлось ставить вонючий докер, ибо я не знаю,
как пользоваться пхп.

#### Требуемые поля

* Даты (создания, окончания): `date_submitted` отвечает за дату создания, 
дату окончания можно посмотреть в истории issue. История, кстати, API не возвращается.
* Создатель задачи: `reporter`.
* Разработчик: `handler`.
* Статус задачи: `status`.
* Описание задачи: `description`.
* Связи с другими задачами: `relationships`, где список с объектами вида `{type: {}, issue: {}}`.


#### Пример ответа для конкретного issue
```json
{
  "id": 1,
  "view_state": {
    "id": 10,
    "name": "public"
  },
  "last_updated": "2017-11-30T06:17:20+08:00",
  "project": {
    "id": 1,
    "name": "kek"
  },
  "category": {
    "id": 1,
    "name": "General"
  },
  "priority": {
    "id": 30,
    "name": "normal"
  },
  "severity": {
    "id": 50,
    "name": "minor"
  },
  "status": {
    "id": 50,
    "name": "assigned"
  },
  "reporter": {
    "id": 1,
    "name": "administrator",
    "email": "root@localhost"
  },
  "summary": "pidec",
  "reproducibility": {
    "id": 70,
    "name": "have not tried"
  },
  "date_submitted": "2017-11-23T09:17:26+08:00",
  "sticky": true,
  "handler": {
    "id": 2,
    "name": "topcoder",
    "real_name": "Jesus",
    "email": "pussymonstah@yandex.ru"
  },
  "projection": {
    "id": 10,
    "name": "none"
  },
  "eta": {
    "id": 10,
    "name": "none"
  },
  "resolution": {
    "id": 10,
    "name": "open"
  },
  "description": "hueana",
  "relationships": [
    {
      "id": 1,
      "type": {
        "id": 2,
        "name": "parent of"
      },
      "issue": {
        "id": 2,
        "status": {
          "id": 80,
          "name": "resolved"
        },
        "resolution": {
          "id": 20,
          "name": "fixed"
        },
        "summary": "Child issue",
        "handler": {
          "id": 2,
          "name": "topcoder",
          "real_name": "Jesus",
          "email": "pussymonstah@yandex.ru"
        }
      }
    }
  ],
  "tags": [
    {
      "id": "1",
      "name": "swag"
    },
    {
      "id": "2",
      "name": "yolo"
    }
  ]
}
```