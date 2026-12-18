## Current screen behavior

Use the [exported pages](https://github.com/FRESHxJZ/garagelink/blob/main/lib/index.dart) and [routes](https://github.com/FRESHxJZ/garagelink/blob/main/lib/flutter_flow/nav/nav.dart) to check the design below against the current build.

| Journey | What the export supports |
| --- | --- |
| Sign in | Login offers email, Google and Apple. An existing session opens Home. The Forgot Password control logs taps. The reset dialog below is a design target. |
| Find a part | Home collects vehicle and part filters and submits a search. Verify comparison and checkout separately before marking the purchase journey complete. |
| Sell a part | Sell creates or edits a listing. Manage Listings lets a seller mark a listing as sold or delete it. |
| Read conversations | Messages and Chat now have exported screens. Messages listens for conversations and Chat reads messages. The original planned label below describes the earlier design. |
| Maintain a profile | Profile Setup and Edit Profile update a user record. Sign-out returns the user to authentication. |

## Original design and wireframes

The following sketches preserve the team's design intent, including proposed dialogs, navigation and experiments. Use the table above for implementation status.

# UX Flow

## Purpose

This page describes how a user moves through **GarageLink**, a local marketplace for buying and selling car parts. It covers what each screen is for, what the user can do on it, and where each action takes them.

It is meant to:

- give the whole team one shared picture of the app's navigation before and during building in FlutterFlow;
- show the main user journeys: **getting in** (log in, sign up, profile setup), **finding parts** (home feed, search and filters), and **selling a part** (Sell page and the feedback prompt);
- mark which screens are **built** and which are **planned**, so it is clear what still needs design work.

### Navigation model

- **Before login**, the user sees the Login screen only. Sign-up and password reset start from there.
- **After login**, a **bottom navigation bar** is always visible with three tabs: **Home**, **Sell**, **Messages**. Tapping a tab switches screens without losing the bottom bar.
- **Profile** is opened from the avatar icon at the top of the Home screen.
- **Sheets and drawers** (filters, feedback survey) slide over the current screen and close back to it.
- A returning user who is still signed in skips Login and lands on Home.

---

## Wireframes

Low-fidelity sketches of each screen. Labels in `[brackets]` are buttons, `( )` are radio options, `___` are text fields, and `▾` is a dropdown.

### 1. Login

The first screen for a signed-out user.

```
┌──────────────────────────────┐
│                              │
│          GarageLink          │
│     Buy & sell car parts     │
│          near you            │
│                              │
│  Email                       │
│  ___________________________ │
│  Password                    │
│  ___________________________ │
│                              │
│  [         Log in          ] │
│                              │
│        Forgot password?      │
│                              │
│  ─────────── or ───────────  │
│                              │
│  Don't have an account?      │
│        [ Create account ]    │
└──────────────────────────────┘
```

- **Log in** → Home (or Profile setup if the profile is still empty).
- Wrong email or password shows one generic error: "Email or password is incorrect."
- **Forgot password?** → Forgot password dialog.
- **Create account** → Create account.

### 2. Create account

```
┌──────────────────────────────┐
│ ←  Create account            │
│                              │
│  Email                       │
│  ___________________________ │
│  Password (min 6 characters) │
│  ___________________________ │
│  Confirm password            │
│  ___________________________ │
│                              │
│  ⚠ Passwords don't match     │  ← inline error
│                              │
│  [      Create account     ] │
│                              │
│  Already have an account?    │
│           [ Log in ]         │
└──────────────────────────────┘
```

- Validates email format, password length (6+), and matching passwords before submitting.
- Email already in use → "An account with this email already exists."
- Success → Profile setup.

### 3. Forgot password (dialog)

```
┌──────────────────────────────┐
│  Reset your password         │
│                              │
│  Email                       │
│  ___________________________ │
│                              │
│  [ Cancel ]   [ Send link ]  │
└──────────────────────────────┘
```

- **Send link** sends a Firebase reset email, shows "Check your inbox", and returns to Login.

### 4. Profile setup

Shown once, right after sign-up.

```
┌──────────────────────────────┐
│  Set up your profile  [Skip] │  ← Skip shown only when
│                              │    show_profile_skip = true
│           ( 📷 )             │
│        Add a photo           │
│                              │
│  Full name *                 │
│  ___________________________ │
│  Phone number *              │
│  ___________________________ │
│                              │
│  Your vehicle (optional)     │
│  Make ______  Model ______   │
│  Year ▾                      │
│                              │
│  [      Save & continue    ] │
└──────────────────────────────┘
```

- **Save & continue** validates required fields, saves to `users/{uid}` in Firestore → Home.
- **Skip** (A/B experiment `show_profile_skip`) → Home with an empty profile; the user can finish it later from Profile.

### 5. Home (Find Your Edge)

The main screen and the default tab.

```
┌──────────────────────────────┐
│ (👤)  Find Your Edge   [⌗][⚙]│  ← avatar → Profile
│                              │    ⌗ = QR, ⚙ = filter drawer
│ 🔍 Search parts…____________ │
│                              │
│ (All Parts)(Engines)(Wheels)→│  ← category pills
│                              │
│ [Category ▾][Price ▾][Cond ▾]│  ← chips row: Version A only
│                              │
│ ┌──────────────────────────┐ │
│ │ Got parts to sell?       │ │  ← Sell banner
│ │        [ Start selling ] │ │
│ └──────────────────────────┘ │
│                              │
│ Featured Parts               │
│ ┌───────────┐ ┌───────────┐  │
│ │  [photo]  │ │  [photo]  │  │
│ │ Brake kit │ │ 17" rims  │  │
│ │ $120 USED │ │ $340 NEW  │  │
│ └───────────┘ └───────────┘  │
│ ┌───────────┐ ┌───────────┐  │
│ │  [photo]  │ │  [photo]  │  │
│ └───────────┘ └───────────┘  │
├──────────────────────────────┤
│    Home     Sell     Msgs    │  ← bottom nav
└──────────────────────────────┘
```

- **A/B test:** Version A shows the chips row (Category, Price, Condition); Version B hides it. The sliders icon and category pills are in both versions. Opening any filter logs `filter_opened`; viewing Home logs `home_viewed`.
- **⚙ (sliders icon)** → Filter drawer.
- **A chip** → Filter chip sheet.
- **Category pill** → narrows the Featured Parts grid in place.
- **A part card** → Part details (planned).
- **Start selling** or **Sell** tab → Sell a part.
- **Avatar** → Profile.

### 6. Filter drawer

Slides in from the left over Home.

```
┌─────────────────────┬────────┐
│ Filters          ✕  │░░░░░░░░│
│                     │░░░░░░░░│
│ Category            │░ Home ░│
│ [ All Parts      ▾] │░(dimmed│
│                     │░░░░░░░░│
│ Max price    $5,000 │░░░░░░░░│
│ ○━━━━━━━━━━━━━━━━●  │░░░░░░░░│
│                     │░░░░░░░░│
│ Condition           │░░░░░░░░│
│ (•) New ( ) Used    │░░░░░░░░│
│ ( ) Refurbished     │░░░░░░░░│
│                     │░░░░░░░░│
│ Make / Model        │░░░░░░░░│
│ ___________________ │░░░░░░░░│
│                     │░░░░░░░░│
│ Radius     25 miles │░░░░░░░░│
│ ○━━━━━━━●━━━━━━━━━  │░░░░░░░░│
│                     │░░░░░░░░│
│ [ Clear ]  [ Apply ]│░░░░░░░░│
└─────────────────────┴────────┘
```

- **Apply** closes the drawer and returns to Home with the filters applied.
- **Clear** resets every field. **✕** or tapping the dimmed area closes without changes.

### 7. Filter chip sheet (Version A only)

Opens from the bottom when a chip on Home is tapped. Shows only the filter for that chip.

```
┌──────────────────────────────┐
│ ░░░░░░░ Home (dimmed) ░░░░░░ │
│ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
├──────────────────────────────┤
│            ─────             │
│  Price                       │
│  Up to $5,000                │
│  ○━━━━━━━━━━━━━━━━━━━━━━━●   │
│                              │
│  [ Clear ]        [ Apply ]  │
└──────────────────────────────┘
```

- For the A/B "painted door" test the sheet only needs to open and log `filter_opened`; filtering results is not required yet.
- **Apply / Clear / swipe down** → back to Home.

### 8. Sell a part

```
┌──────────────────────────────┐
│ ←  Sell a part               │
│                              │
│ ┌─────┐ ┌─────┐ ┌─────┐      │
│ │ ＋  │ │photo│ │photo│      │  ← up to N photos
│ └─────┘ └─────┘ └─────┘      │
│                              │
│ Title *                      │
│ ___________________________  │
│ Category *   [ Engines    ▾] │
│ Price * ($)  ______          │
│ Condition *                  │
│ ( ) New (•) Used ( ) Refurb  │
│ Fits make / model            │
│ ___________________________  │
│ Description                  │
│ ___________________________  │
│ ___________________________  │
│ Pickup radius    10 miles    │
│ ○━━━━●━━━━━━━━━━━━━━━━━━     │
│                              │
│ [         Post part        ] │
├──────────────────────────────┤
│    Home     Sell     Msgs    │
└──────────────────────────────┘
```

- **Post part** validates required fields, uploads photos, saves the listing to Firestore, then opens the Feedback survey.
- Missing fields show inline errors and nothing is posted.

### 9. Feedback survey (NpsSheet)

Bottom sheet shown after posting a part, or from **Give feedback** on Profile.

```
┌──────────────────────────────┐
│ ░░░░░ (previous screen) ░░░░ │
├──────────────────────────────┤
│            ─────             │
│ How likely are you to        │
│ recommend GarageLink to a    │
│ friend?                      │
│                              │
│ (0)(1)(2)(3)(4)(5)           │
│ (6)(7)(8)(9)(10)             │
│ Not likely     Very likely   │
│                              │
│ [ Not now ]      [ Submit ]  │
└──────────────────────────────┘
```

- **Submit** saves the score to `survey_responses`, shows a "Thanks!" snackbar, and closes the sheet.
- **Not now** closes the sheet without saving.
- After posting a part, closing the sheet returns the user to Home.

### 10. Profile / Edit profile

```
┌──────────────────────────────┐
│ ←  Profile                   │
│                              │
│           ( 📷 )             │
│        Change photo          │
│                              │
│  Full name                   │
│  Jordan Lee_________________ │
│  Phone number                │
│  555-0100___________________ │
│  Vehicle                     │
│  Honda  Civic  2014          │
│                              │
│  [        Save changes     ] │
│                              │
│  [ Give feedback ]           │
│  [ Log out ]                 │
└──────────────────────────────┘
```

- **Save changes** updates `users/{uid}` and shows a confirmation.
- **Give feedback** → Feedback survey (trigger `profile_button`).
- **Log out** signs out of Firebase → Login.
- **←** → Home.

### 11. Part details (planned)

```
┌──────────────────────────────┐
│ ←                        ♡   │
│ ┌──────────────────────────┐ │
│ │                          │ │
│ │       [ photo  1/3 ]     │ │
│ │                          │ │
│ └──────────────────────────┘ │
│ Front brake kit              │
│ $120          [ USED ]       │
│ Fits: Honda Civic 2012–2015  │
│ 📍 4 miles away · pickup     │
│                              │
│ Description                  │
│ Lorem ipsum dolor sit amet…  │
│                              │
│ Seller: Alex R.  ★ 4.8       │
│                              │
│ [     Message seller       ] │
└──────────────────────────────┘
```

- **Message seller** → Messages (conversation with that seller).
- **←** → Home.

### 12. Messages (planned)

```
┌──────────────────────────────┐
│  Messages                    │
│                              │
│ (A) Alex R.         2:14 PM  │
│     Still available?         │
│ ──────────────────────────── │
│ (J) Jo M.           Mon      │
│     Can pick up Saturday     │
│                              │
├──────────────────────────────┤
│    Home     Sell     Msgs    │
└──────────────────────────────┘
```

- **A conversation** → Chat screen with that user.

---

## App Screen Flow

The flowchart below shows every screen and the action that moves the user between them. Rounded boxes are screens, stadium shapes are sheets, drawers and dialogs, diamonds are decisions the app makes, and dashed boxes are planned screens.

```mermaid
flowchart TD
    Start([App launch]) --> Signed{Signed in?}
    Signed -- No --> Login(Login)
    Signed -- Yes --> Home

    %% Getting in
    Login -- "Create account" --> SignUp(Create account)
    SignUp -- "Log in" --> Login
    Login -- "Forgot password?" --> Forgot([Forgot password dialog])
    Forgot -- "Send link / Cancel" --> Login
    Login -- "Log in, valid" --> HasProfile{Profile complete?}
    SignUp -- "Create account, valid" --> Setup(Profile setup)
    HasProfile -- No --> Setup
    HasProfile -- Yes --> Home
    Setup -- "Save & continue" --> Home
    Setup -- "Skip (experiment)" --> Home

    %% Main tabs
    Home(Home: Find Your Edge)
    Home -- "Sliders icon" --> Drawer([Filter drawer])
    Drawer -- "Apply / Clear / Close" --> Home
    Home -- "Tap chip (Version A)" --> ChipSheet([Filter chip sheet])
    ChipSheet -- "Apply / Close" --> Home
    Home -- "Tap part card" --> Details(Part details):::planned
    Details -- "Back" --> Home
    Details -- "Message seller" --> Messages
    Home -- "Start selling / Sell tab" --> Sell(Sell a part)
    Home -- "Avatar" --> Profile(Profile / Edit profile)
    Home -- "Messages tab" --> Messages(Messages):::planned

    %% Selling
    Sell -- "Post part, valid" --> Nps([Feedback survey])
    Nps -- "Submit / Not now (after posting)" --> Home

    %% Profile
    Profile -- "Save changes / Back" --> Home
    Profile -- "Give feedback" --> Nps
    Nps -. "Submit / Not now (from Profile)" .-> Profile
    Profile -- "Log out" --> Login

    classDef planned stroke-dasharray: 5 5
```

### Key user journeys

**New user, first visit**
Login → Create account → Profile setup → (Save or Skip) → Home

**Returning user finding a part**
App launch (still signed in) → Home → filter with chips or the filter drawer → Part details → Message seller

**Selling a part**
Home → Sell tab or Start selling → fill in the form → Post part → Feedback survey → Home

**Updating the profile or leaving**
Home → Avatar → Profile → Save changes, Give feedback, or Log out → Login