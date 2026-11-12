Purpose: Detail the configuration and usage of various services integrated into the app.

Authentication: 
GarageLink uses Firebase Authentication, integrated through FlutterFlow, to manage user registration, login, and authenticated sessions.
The application supports email/password authentication and Google Sign-In. Users can create accounts with their email addresses or sign in using their Google accounts.
The account creation process includes password requirements of at least six characters, one uppercase letter, one number, and one special character. These requirements are part of the application's signup validation.
Firebase Authentication also maintains user sessions so returning users do not have to log in every time they open GarageLink.
Apple Sign-In configuration has also been explored, but its deployment status not available yet.


Cloud Functions.  Overview of Cloud Functions used, their triggers, code, code documentation, and deployment

Database Security. Describe database security rules and how/where they are set.

Metrics/Analytics.  Describe how all metrics are collected referring to specific services on the backend (e.g. Firebase Analytics).

A/B Testing. Describe any A/B tests you have set up including what is being tested and the metrics used to evaluate.

Remote Configuration. If Remote Configuration is used with your app, then describe the configurations controlled by it and the typical instances in which a component would be updated.

List and describe any other services you used (e.g. Firebase messaging)

