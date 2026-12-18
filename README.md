# CityPulse Driver App

The driver app of CityPulse, a smart parking and traffic management platform. A driver finds a nearby parking lot on the map, books a slot, checks in when they arrive, extends or cancels if needed, pays, and manages their profile and devices.

Download the latest Android build from the [Releases page](https://github.com/rahad-dll/499/releases/latest).

## Screenshots

| Create account | Sign in | Map home |
|---|---|---|
| ![Create account](screenshots/01-create-account.jpg) | ![Sign in](screenshots/02-sign-in.jpg) | ![Map home](screenshots/03-map-home.jpg) |

| Search suggestions | Search results | Book sheet |
|---|---|---|
| ![Search suggestions](screenshots/04-search-suggestions.jpg) | ![Search results](screenshots/05-search-results-map.jpg) | ![Book sheet](screenshots/06-book-sheet.jpg) |

| Booking confirmed | My bookings | Booking details | Profile |
|---|---|---|---|
| ![Booking confirmed](screenshots/07-booking-confirmed.jpg) | ![My bookings](screenshots/08-my-bookings.jpg) | ![Booking details](screenshots/09-booking-details.jpg) | ![Profile](screenshots/10-profile.jpg) |

## How it works

### 1. Account

- **Sign up** creates a driver account with name, email, phone (Bangladeshi mobile number), optional date of birth, national ID, and driving licence. The password needs at least 8 characters with an uppercase letter and a digit.
- **Sign in** with email and password. The app loads the profile from the server and keeps the session. The access token is refreshed automatically. Refresh tokens are rotated by the backend, so the app refreshes only once at a time.
- **Sessions expire** if the login is revoked on another device or the password changes. The app then sends you to the sign-in screen with a message.

### 2. Finding parking (Home tab)

1. The map opens on your location. Each parking lot is a pin that shows its hourly price and free slots. The best pick is highlighted.
2. Type in the search bar. Parking lots are searched instantly on the device. Place names (for example "North South University") come from Google Places, with Photon as a free fallback. Recent searches are saved.
3. Use the filter chips: **Nearest**, the radius (**1, 2, 5 or 10 km**), **Free now**, **Saved**, and features such as CCTV, guard, and EV charging. Use **Search this area** to search where the map is looking.
4. Tap a pin to open the lot sheet. It shows the rate, available slots, live slot status (free, booked, occupied), amenities, and buttons for **Save**, **Street View**, **Copy location**, **Navigate** and **Book Now**.
5. The **layers** button switches the map between default, satellite, hybrid and terrain. Satellite can be turned on with one tap, including during navigation.

### 3. Navigating to the lot

- **Navigate** shows the route with Google Routes (traffic-aware). If Google is unavailable, OSRM is used.
- In navigation mode, the app shows the next turn, the remaining distance and ETA, and speaks the directions.
- If you leave the route, the app recalculates it automatically.
- When you arrive, an arrival card appears.

### 4. Booking a slot

1. Tap **Book Now** on a lot.
2. Choose the **duration** (1, 2, 3, 4, 6 or 8 hours).
3. Choose the **time**. The default is now and can be changed.
4. Optionally enter the **vehicle plate**.
5. Choose a **slot**: *Auto* picks the best free slot, or pick a specific one such as A01. The app shows how many slots are free for that time.
6. Check the rate and total in ৳ (BDT), then tap **Confirm Booking**. A "Booking Confirmed!" card appears.

The booking then appears in the **Bookings** tab and on the map as a banner ("Started · check in before …") until it is finished.

### 5. Check-in, extend, and check-out

- **Check in** from the booking details screen when you arrive. The app checks your GPS location against the lot. If the slot has a QR code, the backend asks for it too (the in-app camera scanner is not built yet).
- **Extend** adds more hours to a booking that is still running. If the extension has to be paid, a balance is shown.
- **Check out** ends the booking. If you stay longer than booked, the extra time (overstay) is charged.
- **Cancel** a booking that has not started. The refund is applied by the backend.
- A booking that is never checked in is marked **no-show** by the backend.

### 6. Payment

- Pay from the booking details screen with **Pay ৳… now**, or choose a method in the **Pay for booking** sheet: **bKash**, **Nagad**, **Card**, or **Cash at the parking** (pay when you leave, the booking stays pending until it is collected).
- The online methods use a test gateway in this version. No real money is taken.
- **Payment history** lists every payment.

### 7. My Bookings (Bookings tab)

- Filter by **All**, **Upcoming**, **Completed** or **Cancelled**.
- Each booking card shows the lot, date, time, duration, and status (**Pending**, **Confirmed**, **Active**, **Completed**, **Cancelled**, **No-show**).
- Open a booking for details: the timeline (created, scheduled, ends at), slot, vehicle plate, payment, and the actions available for that status.
- Old bookings can be deleted from your list. This is a soft delete, so the record stays on the server.

### 8. Profile (Profile tab)

- See your name, email, phone, role, and driver details.
- **Edit profile** changes your personal information.
- **Change password** requires your current password.
- **Active devices** lists the sessions signed in with your account. You can revoke another device. Revoking the current phone signs the app out.
- **Dark mode** and other settings are in the Settings screen.
- **Logout** clears your session, recent searches, and deleted-booking state on this phone.

## Setup for developers

```bash
cd applications/mobile
flutter pub get
flutter analyze
flutter run
```

To run without Google billing (free search and routing only):

```bash
flutter run --dart-define=USE_GOOGLE_SERVICES=false
```

The app talks to `https://four99-b6wg.onrender.com`. API docs are at `/docs` on that server.

Google Places and Routes must be enabled in Google Cloud for the Google features. The Maps key must be restricted by API.

## Project layout

```
applications/mobile/
├── lib/
│   ├── main.dart             # start-up, error handling, session check
│   ├── config/               # feature flags and keys
│   ├── models/               # booking, slot, lot, payment, user, session
│   ├── services/             # API, auth, bookings, payments, maps, navigation, voice
│   ├── screens/              # auth, dashboard (map, bookings, profile, ...)
│   ├── widgets/              # map filters, layers, lot sheet, payment sheet, banners
│   ├── theme/                # colours, theme, map style
│   └── utils/                # formatting, geo maths, markers
├── screenshots/              # images used in this README
└── pubspec.yaml
```

## Known limits

- **Online payment** shows "Payments are not configured" until the backend has `PAYMENT_WEBHOOK_SECRET` set.
- **Extra balance** after an extension or overstay cannot be paid yet in the app (the backend returns 409).
- **Not yet available:** phone OTP sign-in, account deletion, QR scanning from the camera (planned), background navigation.
- **Tokens** are stored in regular local storage. Secure storage is planned.
