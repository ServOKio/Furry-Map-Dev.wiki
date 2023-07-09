# Group events and stages
Here we will talk about how the event system works


## Event stages
```json
{
  "id": 1234,
  "type": 3,
  "stage": 0,
  "time": {
    "start": "2023-04-14T10:57:53.476Z",
    "end": "Fri Apr 14 2023 13:57:53 GMT+0300 (Москва, стандартное время)1"
  },
  "meta": {
    "title": "A party for all furry lovers",
    "description": "A big party for all the members of our community ! We are waiting for everyone , even from other cities !",
    "icon": 4328373264134,
    "banner": 891842386423,
    "min_age": 13,
    "money": {
      "fixed": false,
      "amount": 1000
    }
  },
  "location": {
    "title": "Cafe \"Chocolate\"",
    "geo": {
      "lat": 123,
      "lng": 123,
      "radius": 5
    }
  }
}
```
Event types

| Event ID | Title | Description |
|---------|---|---|
| 0 | Default event | This is a standard event                      |
| 1 | Greetings     | Greetings to those who came from another city |
| 2 | Meeting       | Gathering all participants in one place       |
| 3 | Extra         | This type is intended for something unstable (for example, you don't know if this event will happen or not yet) or for a specific age group       |

Event states:

| State ID | Title | Description |
|---------|---|---|
| 0 | Non active event | This is a standard event. It has not happened yet and is not in progress |
| 1 | In process       | At the moment the event is happening and it is possible to change it     |
| 2 | Past event       | The event has already passed           

### Meta
```json
{
    "meta": {
        "min_age": 13,
        "money": {
            "required": true,
            "fixed": false,
            "amount": 1000
        }
    }
}
```

| key            | type | Title               | Description |
|----------------|------|---------------------|-------------|
| min_age        | Int  | Minimum age         | Minimum age to participate in this event |
| money          | Int  | Money is required   | At the moment the event is happening and it is possible to change it     |

about `money`
| key            | type    | Title                          | Description |
|----------------|---------|--------------------------------|-------------|
| required       | boolean | Money is required in the event | Participants should take the money with them or not |
| fixed          | boolean | Is fixed amount of money       | For example, if you go to the cinema and you know that the ticket costs exactly $ 4 and that's how much money the participants should have with them |
| amount         | Int     | Amount of money                | If the price is not exactly known, the minimum estimated amount of money that participants should take with them is indicated |

### Location
```json
{
  "location": {
    "title": "Railway station",
    "geo": {
      "lat": 123,
      "lng": 123,
      "radius": 5
    }
  }
}
```

| key            | type  | Title               | Description |
|----------------|-------|---------------------|-------------|
| lat            | float | x                   | late |
| lng            | float | y                   | late |
| radius         | int   | Event radius        | The radius of the event in which the participants are located. It also helps the system to determine if everyone is in place |

Example:

```json
{
  "statscode": 1,
  "message": "ok",
  "events": [
    {
      "id": 1234,
      "meta": {,
        "name": "A party for all furry lovers",
        "description": "A big party for all the members of our community ! We are waiting for everyone , even from other cities !",
        "icon": 4328373264134,
        "banner": 891842386423,
        "min_age": 13,
        "time": {
          "start": "2023-04-14T10:57:53.476Z",
          "end": "2023-04-14T23:59:53.476Z"
        }
      },
      "stages": [
        {
          "type": 1,
          "stage": 2,
          "time": {
            "start": "2023-04-14T10:52:04.080Z",
            "end": "Fri Apr 14 2023 13:52:04 GMT+0300 (Москва, стандартное время)1"
          },
          "meta": {
            "min_age": 13
          },
          "location": {
            "title": "Railway station",
            "geo": {
              "lat": 123,
              "lng": 123,
              "radius": 5
            }
          },
          "title": "Meeting of participants from other cities",
          "description": "At this stage, we meet the participants of the event from other cities and expect them"
        },
        {
          "type": 2,
          "stage": 2,
          "time": {
            "start": "2023-04-14T10:52:04.080Z",
            "end": "Fri Apr 14 2023 13:52:04 GMT+0300 (Москва, стандартное время)1"
          },
          "meta": {
            "min_age": 13
          },
          "location": {
            "title": "Main fountain of city",
            "geo": {
              "lat": 123,
              "lng": 123,
              "radius": 6
            }
          },
          "title": "Let's go to the center !",
          "description": "Getting to know each other"
        },
        {
          "type": 0,
          "stage": 1,
          "time": {
            "start": "2023-04-14T10:52:04.080Z",
            "end": "Fri Apr 14 2023 13:52:04 GMT+0300 (Москва, стандартное время)1"
          },
          "meta": {
            "min_age": 13
          },
          "location": {
            "title": "City Park / glade",
            "geo": {
              "lat": 123,
              "lng": 123,
              "radius": 6
            }
          },
          "title": "Going to the park",
          "description": "Games, discussion of all sorts of things and a photo shoot"
        },
        {
          "type": 3,
          "stage": 0,
          "time": {
            "start": "2023-04-14T10:52:04.080Z",
            "end": "Fri Apr 14 2023 13:52:04 GMT+0300 (Москва, стандартное время)1"
          },
          "meta": {
            "min_age": 13,
            "money": {
              "fixed": false,
              "amount": 1000
            }
          },
          "location": {
            "title": "Cafe \"Chocolate\"",
            "geo": {
              "lat": 123,
              "lng": 123,
              "radius": 5
            }
          },
          "title": "Going to a cafe",
          "description": "Maybe a trip to a local pizzeria - why not lol"
        },
        {
          "type": 0,
          "stage": 0,
          "time": {
            "start": "2023-04-14T10:52:04.080Z",
            "end": "Fri Apr 14 2023 13:52:04 GMT+0300 (Москва, стандартное время)1"
          },
          "meta": {
            "min_age": 13
          },
          "location": {
            "title": "City center",
            "geo": {
              "lat": 123,
              "lng": 123,
              "radius": 10
            }
          },
          "title": "Event Completion",
          "description": "Saying goodbye to each other, exchanging contacts and sending everyone home to their cities"
        }
      ]
    }
  ]
}
```