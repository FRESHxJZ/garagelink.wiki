Purpose: Detail the configuration and usage of various services integrated into the app.

**Authentication**: 
GarageLink uses Firebase Authentication, integrated through FlutterFlow, to manage user registration, login, and authenticated sessions.
The application supports email/password authentication and Google Sign-In. Users can create accounts with their email addresses or sign in using their Google accounts.

The account creation process includes password requirements of at least six characters, one uppercase letter, one number, and one special character. These requirements are part of the application's signup validation.
Firebase Authentication also maintains user sessions so returning users do not have to log in every time they open GarageLink.
Apple Sign-In configuration has also been explored, but its deployment status not available yet.


Cloud Functions.  Overview of Cloud Functions used, their triggers, code, code documentation, and deployment

Database Security. Describe database security rules and how/where they are set.

Metrics/Analytics.  Describe how all metrics are collected, referring to specific services on the backend (e.g. Firebase Analytics).

A/B Testing:
GarageLink uses Firebase A/B Testing and Firebase Remote Config to test different user experiences during onboarding.

A/B Test Name: Profile Setup Skip Option

Remote Config Parameter: show_profile_skip

Purpose: The experiment tests whether allowing users to skip profile setup improves onboarding completion and reduces the number of users who abandon the registration process.

Variant A (Control):
Users must complete their profile before continuing to the main application.
The Skip option is not displayed.

Variant B (Treatment):
Users have the option to skip profile setup.
Users can continue to the main application without completing their profile.
Metrics Used:

Onboarding Completion Rate: Measures how many users successfully reach the home page.
Profile Completion Rate: Measures how many users complete their profiles.
Profile Skip Rate: Measures how many users choose to skip profile setup.
Firebase Analytics Events:
home_reached – Tracks users reaching the home page.
profile_completed – Tracks completed profiles.
profile_skipped – Tracks users who skip profile setup.
Expected Outcome:
The team wants to determine whether allowing users to skip profile setup increases onboarding completion while evaluating its effect on profile completion rates.
Firebase Remote Config controls which version of the onboarding experience users receive. Firebase Analytics collects the events used to evaluate the experiment.


Remote Configuration:
GarageLink uses Firebase Remote Config to manage selected application features without requiring a new application release.
One configured parameter is:
show_profile_skip
Controls the optional profile-skipping behavior during onboarding, according to the configured application logic.
Remote Config allows the team to test new interface features, change feature visibility, and manage experiments remotely.
Changes are made in Firebase Console and must be published, fetched, and activated by the application.


List and describe any other services you used (e.g. Firebase messaging)

