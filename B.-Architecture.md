## Application structure

GarageLink uses FlutterFlow-generated Flutter widgets. Firebase supplies authentication, storage, application data and configuration. Parts search also uses an HTTP endpoint.

![GarageLink architecture diagram](https://github.com/FRESHxJZ/garagelink/raw/main/docs/Images/mermaid-diagram.png)

### Startup and routing

1. [main.dart](https://github.com/FRESHxJZ/garagelink/blob/main/lib/main.dart) initializes Flutter, path-based web routing and Firebase.
2. The app restores persisted FFAppState values and initializes Remote Config before mounting MyApp with a Provider.
3. [GoRouter](https://github.com/FRESHxJZ/garagelink/blob/main/lib/flutter_flow/nav/nav.dart) selects Home for an authenticated session and Login otherwise. Profile setup and profile editing declare authentication requirements. Screen routing and database access are separate controls.

### Data flow

| Action | Client | Backend |
| --- | --- | --- |
| Sign in | Login and the authentication manager | Firebase Authentication |
| Edit a profile | Profile setup and Edit Profile | Firestore users and uploaded media |
| Search for parts | Home and SearchAutomotivePartsCall | JSON POST to testSearchAutomotiveParts |
| Sell a part | Sell and Manage Listings | Firestore partListings and image URLs |
| Read messages | Messages and Chat | Conversation stream and message query |
| Submit feedback | NpsSheet | Firestore survey_responses |

### Maintenance

Start with the [page exports](https://github.com/FRESHxJZ/garagelink/blob/main/lib/index.dart). Trace a widget action to its generated model, API request or Firestore record. After a FlutterFlow export, compare route names, field types and endpoint names before testing on a development project.

[Backend services](https://github.com/FRESHxJZ/garagelink/wiki/Backend-Services) · [Database schema](https://github.com/FRESHxJZ/garagelink/wiki/D.-Database-Schema) · [Search contract](https://github.com/FRESHxJZ/garagelink/wiki/F.-API-Documentation)