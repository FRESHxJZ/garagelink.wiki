**Purpose:** This page shows how our Firestore database is set up for GarageLink. It goes over each collection, whats stored in it, and how they connect

**Database Diagram:** Everything connects back to the users collection using the users uid

```mermaid
erDiagram
    users ||--o{ partListings : "sellerId"
    users ||--o{ survey_responses : "user"
    users ||--o| usernames : "uid"
    users ||--o| partSearchRateLimits : "uid"

    users {
        String email
        String display_name
        ImagePath photo_url
        String uid
        DateTime created_time
        String phone_number
        String username
        String car
    }

    partListings {
        String partName
        String partDescription
        Double price
        Integer year
        String make
        String model
        String category
        String subcategory
        List_String imageUrls
        String sellerId
        DateTime createdAt
        String condition
        String status
    }

    survey_responses {
        DocReference user
        String type
        Integer score
        String category
        String comment
        DateTime created_at
        String trigger
    }

    usernames {
        String uid
    }

    partSearchRateLimits {
        Number count
        Number windowStart
    }
```

**Collections and Documents:**

* **users** - One document for each user. It gets made when someone signs up and name, username, photo, and car get filled in on the Profile Setup page. The document ID is the users uid
* **partListings** - One document for each part someone posts on the sell page. It has part info, the car it fits, photos, and the sellers uid
* **survey_responses** - One document for each survey answer a user sends in
* **usernames** - One document for each username. The document ID is the username and it stores the uid of the user who has it
* **partSearchRateLimits** - Used by our search Cloud Functions so a user can only do 8 searches a minute. The document ID is the users uid

**Fields and Data Types:**

users
| Field | Type | What it is |
|---|---|---|
| email | String | email signed up with |
| display_name | String | full name |
| photo_url | Image Path | profile picture |
| uid | String | users ID from Firebase Auth |
| created_time | DateTime | when account was made |
| phone_number | String | phone number |
| username | String | username |
| car | String | car they drive |

partListings
| Field | Type | What it is |
|---|---|---|
| partName | String | name of part |
| partDescription | String | description |
| price | Double | price |
| year | Integer | car year |
| make | String | car make |
| model | String | car model |
| category | String | part category (brakes) |
| subcategory | String | more specific category (brake pads) |
| imageUrls | List < String > | part photos |
| sellerId | String | uid of seller |
| createdAt | DateTime | when it was posted |
| condition | String | new, used, or refurbished |
| status | String | set to active when posted |

survey_responses
| Field | Type | What it is |
|---|---|---|
| user | Doc Reference (users) | who answered |
| type | String | type of survey |
| score | Integer | score they gave |
| category | String | what answer is about |
| comment | String | their comment |
| created_at | DateTime | when it was sent |
| trigger | String | what made survey show up |

usernames
| Field | Type | What it is |
|---|---|---|
| uid | String | uid of user with that username |

partSearchRateLimits
| Field | Type | What it is |
|---|---|---|
| count | Number | searches done in current minute |
| windowStart | Number | when current minute started |

Relationships:
* One user can have many partListings (linked by sellerId)
* One user can have many survey_responses (linked by the user reference)
* Each user has one usernames doc and one partSearchRateLimits doc (linked by uid)

**JSON Schema:**

```json
{
  "users": {
    "email": "string",
    "display_name": "string",
    "photo_url": "string",
    "uid": "string",
    "created_time": "datetime",
    "phone_number": "string",
    "username": "string",
    "car": "string"
  },
  "partListings": {
    "partName": "string",
    "partDescription": "string",
    "price": "double",
    "year": "integer",
    "make": "string",
    "model": "string",
    "category": "string",
    "subcategory": "string",
    "imageUrls": "list<string>",
    "sellerId": "string",
    "createdAt": "datetime",
    "condition": "string",
    "status": "string"
  },
  "survey_responses": {
    "user": "reference",
    "type": "string",
    "score": "integer",
    "category": "string",
    "comment": "string",
    "created_at": "datetime",
    "trigger": "string"
  },
  "usernames": {
    "uid": "string"
  },
  "partSearchRateLimits": {
    "count": "number",
    "windowStart": "number"
  }
}
```
