# CityPulse Driver App

**Smart Parking & Traffic Management for Drivers (Flutter, Android & iOS)**

---

## Overview

**CityPulse Driver App** is a Flutter mobile app that helps drivers in the city find, book, and manage parking. A driver can see nearby parking lots with live slot availability on a map, book a slot for a chosen time, check in when they arrive, extend or cancel a booking, pay, and manage their profile and signed-in devices.

Download the latest Android build from the [Releases page](https://github.com/rahad-dll/499/releases/latest).

---

## App Screenshots

| Create Account | Sign In | Map Home | Search Suggestions |
| :---: | :---: | :---: | :---: |
| ![Create Account](docs/images/create-account.jpg) | ![Sign In](docs/images/sign-in.jpg) | ![Map Home](docs/images/map-home.jpg) | ![Search Suggestions](docs/images/search-suggestions.jpg) |

| Search Results on Map | Book Sheet | Booking Confirmed | My Bookings |
| :---: | :---: | :---: | :---: |
| ![Search Results on Map](docs/images/search-results-map.jpg) | ![Book Sheet](docs/images/book-sheet.jpg) | ![Booking Confirmed](docs/images/booking-confirmed.jpg) | ![My Bookings](docs/images/my-bookings.jpg) |

| Booking Details | Profile |
| :---: | :---: |
| ![Booking Details](docs/images/booking-details.jpg) | ![Profile](docs/images/profile.jpg) |

---

## How the App Works

### 1. Sign Up, Sign In & Sessions
- **Create Account:** Sign up with your full name, email, Bangladeshi mobile number, and optional date of birth, national ID, and driving licence. Every driver account is a driver account; the app is driver-only.
- **Sign In:** Use your email and password. The app loads your profile from the server and refreshes the session automatically in the background.
- **Session Safety:** If you sign out on another device, or your session is revoked, the app sends you back to Sign In with a message.

### 2. Finding Parking (Map Home)
- **Live Map:** The map shows parking lots as price pins. Each pin shows the hourly rate and free slots, and the best pick is highlighted.
- **Search:** Search for a parking lot by name, or search a place such as a university or road. Recent searches are saved for quick access.
- **Filters & Sort:** Sort by Nearest, pick a radius (1, 2, 5, or 10 km), show only **Free now** lots, or narrow down by features such as CCTV, guard, and EV charging. **Search this area** searches the part of the map you are looking at.
- **Map Layers:** Switch between default, satellite, hybrid, and terrain views. A one-tap satellite toggle also works while you navigate.

### 3. Lot Details & Navigation
- **Lot Sheet:** Tap a pin to see the hourly rate, live slots (free, booked, occupied), amenities, and occupancy.
- **Actions:** Save a lot, open Street View, copy the location, navigate, or go straight to **Book Now**.
- **Turn-by-Turn Guidance:** Navigation shows the next turn, the remaining distance, and the ETA. It speaks the directions aloud and recalculates the route automatically if you leave it.
- **Arrival:** When you reach the lot, an arrival card appears.

### 4. Booking a Slot
- **Choose Duration & Time:** Pick a duration from 1 to 8 hours and a start time. The default is now, and you can change it.
- **Choose a Slot:** Pick **Auto** to let the app choose the best free slot, or pick a specific slot such as A01. The app shows how many slots are free for that time.
- **Vehicle Plate:** Enter your vehicle plate number (optional).
- **Confirm:** Check the rate and total in ৳ (BDT), tap **Confirm Booking**, and a "Booking Confirmed!" card appears with the hours booked and the distance to the lot.
- **Active Booking Banner:** While a booking is running, a banner on the map shows the lot and the check-in deadline.

### 5. Check-In, Extend, Check-Out & Cancel
- **Check In:** When you arrive, check in from Booking Details. The app verifies your GPS location against the lot.
- **Extend:** Add more hours to a running booking. If the extra time needs payment, the balance is shown.
- **Check Out:** End your booking. Staying longer than booked is recorded as overstay and charged.
- **Cancel:** Cancel a booking that has not started. The refund is handled by the server.
- **No-Show:** A booking that is never checked in is marked as no-show by the server.

### 6. Payments
- **Pay Now or Later:** Pay from Booking Details with **Pay now**, or choose a method: **bKash**, **Nagad**, **Card**, or **Cash at the parking**.
- **Cash at the Parking:** Pay when you leave. The booking stays pending until the cash is collected.
- **Demo Gateway:** Online payments use a test gateway in this version. No real money is taken.
- **Payment History:** See every payment you have made.

### 7. My Bookings
- **Filters:** View bookings as All, Upcoming, Completed, or Cancelled.
- **Booking Cards:** Each card shows the lot, date, time, duration, and status (Pending, Confirmed, Active, Completed, Cancelled, or No-show).
- **Booking Details:** Open a booking to see its timeline (created, scheduled, and end time), slot, vehicle plate, payment status, and the actions available for its status.
- **Delete from List:** Remove an old booking from your list. The record stays on the server.

### 8. Profile & Account Settings
- **Personal Information:** See your name, email, phone, role, and driver details (driving licence, licence type, vehicle classes).
- **Edit Profile:** Update your personal information.
- **Change Password:** Change your password with your current password.
- **Active Devices:** See every device signed in to your account and sign out the ones you do not recognise.
- **Dark Mode:** Switch between light and dark theme in Settings.
- **Logout:** Clears your session and your recent searches on this phone.

### 9. Reliability
- **Auto Refresh:** The app refreshes your session in the background. Failed requests are retried for safe read operations.
- **Clear Messages:** If the internet is down or the server is slow, the app shows a clear message instead of a blank screen.

---

## Tech Stack

- **Platform:** Flutter (Dart), Android and iOS
- **UI:** Material Design, Google Fonts, custom light and dark themes
- **State & Storage:** Provider, SharedPreferences
- **Maps & Location:** Google Maps SDK, Geolocator, Google Places (New), Google Routes API, with Photon and OSRM as free fallbacks
- **Voice Guidance:** flutter_tts, wakelock_plus (keeps the screen on while navigating)
- **Backend:** NestJS REST API with Swagger docs, hosted on Render

---

## Known Limits

- **Online payment** shows "Payments are not configured" until the server has its payment secret set.
- **Extra balance** after an extension or overstay cannot be paid in the app yet.
- **Not yet available:** phone OTP sign-in, account deletion, QR code scanning from the camera, and background navigation.

---

## Developer

- **Project:** CityPulse, CSE499B capstone project, North South University
- **Role:** Driver mobile app (Flutter)
