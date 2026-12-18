## Firebase integrations

### Authentication and profiles

The [login widget](https://github.com/FRESHxJZ/garagelink/blob/main/lib/login/login_widget.dart) offers email registration, email login, Google and Apple sign-in. Provider availability depends on the platform and Firebase configuration. Test each provider on its intended device. The Forgot Password button logs analytics events in this export. A reset email still needs a working reset action.

Profile setup and editing update the signed-in user's Firestore record. Image uploads use Firebase Storage. When changing upload behavior, test both the file upload and the subsequent profile or listing update.

### Firestore

The [generated models](https://github.com/FRESHxJZ/garagelink/tree/main/lib/backend/schema) define users, part listings, conversations, messages and survey responses. Messages listens for conversations. Chat fetches messages with a one-time query. Verify refresh behavior before assuming new messages appear automatically.

### Cloud Functions

The [authentication deletion trigger](https://github.com/FRESHxJZ/garagelink/blob/main/firebase/functions/index.js) deletes the corresponding user document. It does not cascade through all related listings, messages or stored files. Review associated data separately when testing account removal.

The Home screen sends a JSON search request. The custom callable action uses a different function name. See the [API guide](https://github.com/FRESHxJZ/garagelink/wiki/F.-API-Documentation) before changing either path.

### Analytics and Remote Config

The app initializes Remote Config on startup. The team’s profile experiment uses the name show_profile_skip. Check the active value and whether the widget reads it before interpreting an experiment. An analytics tap event only records an interaction. Verify the resulting database change or navigation separately.

### Development checks

Use a development project to test signed-out users, owners and unrelated accounts. Verify that only intended participants can read a conversation and only the owner can edit a listing. Compare deployed access rules with the [repository configuration](https://github.com/FRESHxJZ/garagelink/tree/main/firebase) before release.