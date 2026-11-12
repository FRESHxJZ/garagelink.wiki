**Authentication**: 
GarageLink uses Firebase Authentication, integrated through FlutterFlow, to manage user registration, login, and authenticated sessions.
The application supports email/password authentication and Google Sign-In. Users can create accounts with their email addresses or sign in using their Google accounts.

The account creation process includes password requirements of at least six characters, one uppercase letter, one number, and one special character. These requirements are part of the application's signup validation.
Firebase Authentication also maintains user sessions so returning users do not have to log in every time they open GarageLink.
Apple Sign-In configuration has also been explored, but its deployment status is not available yet.


**Cloud Functions**:
GarageLink uses Firebase Cloud Functions to execute backend operations without requiring a dedicated application server. The project currently has six deployed Cloud Functions.

HTTP-Triggered Functions

1. searchLocalPickupParts
This function is associated with searching for automotive parts available for local pickup. It uses an HTTP request trigger and is deployed as a second-generation Firebase Cloud Function.

2. searchAutomotiveParts
This function is associated with searching for automotive parts. It is triggered by HTTP requests and runs as a second-generation Cloud Function.

3. searchPartImages
This function is associated with retrieving images for automotive parts. It uses an HTTP request trigger and runs as a second-generation Cloud Function.

5. searchAllParts
This function is associated with searching for automotive parts across available sources. It uses an HTTP request trigger and runs as a second-generation Cloud Function.

Authentication-Triggered Function

6. onUserDeleted
This function is triggered by a Firebase Authentication user deletion event. It is deployed as a first-generation Firebase Cloud Function.
Its exact cleanup or account-deletion behavior should be confirmed by reviewing the source code.


**Database Security**. Describe database security rules and how/where they are set. (Not Created Yet).

**Metrics/Analytics**:
GarageLink uses Google Analytics for Firebase to monitor user activity and measure application engagement.

The application has collected events including:
* screen_view: Tracks when users view application screens.
* page_view: Tracks page visits.
* session_start: Records the beginning of user sessions.
* user_engagement: Measures application engagement.
* sign_up: Records account creation.
* home_reached: Tracks users reaching the home page.
* profile_completed: Records completed profiles.
* profile_skipped: Records skipped profile setup.

The team also measures retention rate, daily active users, and community tab engagement.
For the Golden Path search feature, two additional events are planned:
search_performed: Logs when a user submits a search.
search_result_clicked: Logs when a user selects a result.

These events can be used to calculate search click-through rate. For an accurate search-level rate, searches and clicks should be associated using a search identifier.


**A/B Testing**:
GarageLink uses Firebase A/B Testing and Firebase Remote Config to test different onboarding experiences.

A/B Test Name: Profile Setup Skip Option

Remote Config Parameter: show_profile_skip

Purpose: The experiment tests whether letting users skip profile setup improves onboarding completion and reduces the number of users who abandon registration.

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


**Remote Configuration**:
GarageLink uses Firebase Remote Config to manage selected application features without requiring a new application release.
One configured parameter is:
show_profile_skip
Controls the optional profile-skipping behavior during onboarding, according to the configured application logic.
Remote Config allows the team to test new interface features, change feature visibility, and manage experiments remotely.
Changes are made in Firebase Console and must be published, fetched, and activated by the application.
