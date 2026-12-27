# BusKot — Assam Bus Time

BusKot is a simple bus timing app for Assam, made for the local and
private buses people use every day in villages and towns.

The app works in **Assamese and English**. You select your language in
More > Settings, and the whole app shows in that language. A Listen
button speaks the next bus time for people who cannot read, in the
selected language, using the phone's own voice.

## Download

**[Download BusKot.apk](https://github.com/Chinmoyhub/buskot/releases/latest/download/BusKot.apk)**
(Android)

After installing once, the app checks for a new version and shows an
update popup when one is available. You can also check any time in
More > Settings with the "Check for update" button.

## What is inside

- **Bus search** — choose From and To, see the next approved bus, its
  time, bus number and fare, plus all buses for the day
- **Bus stands** — stands across Assam, with search
- **Route list** — routes that have approved buses
- **Fare** — the fare amount for the route and number of passengers
- **Live** — when an approved driver starts a trip, the bus position
  shows here with last-update time and an Open in Maps link. A bus that
  has not updated for a few minutes is marked "Last seen", never shown
  as live
- **Notice and Help** sections
- **Bus registration** — the Register tab at the bottom, next to Fare.
  Bus owners and drivers can register their bus
  with full details: bus number, route, stops with times, departure
  times, fare and running days. They can also add a bus photo, the bus
  condition (good / average / old) and the model year — all optional.
  After approval, passengers see the photo, condition and bus age on
  the bus card. Photo and condition are owner-given info.

## How bus times get into the app

Only checked buses are shown. A bus owner or driver registers the bus in
the app, the details are checked, and only after approval does the bus
appear in search, routes and fare. The owner's phone number is used only
for that check and is never shown publicly.

## Fare and payment

There is no online payment and no booking in the app. Passengers pay
inside the bus. The app only shows the fare amount, and the fare is set
by the bus driver or owner.

## Live GPS for drivers

Only approved buses can go live, and only the linked driver phone can
send the bus position. Linking is automatic in most cases:

- **Auto link:** if the driver registers the bus from their own phone
  and ticks "I will drive this bus", the phone is linked as the driver
  by itself when the Admin approves the bus. No password, no sign-in.
- **Backup code:** if the owner registered from another phone, the
  Admin gives the driver a 6-digit code (valid 1 hour). The driver
  selects the bus in the Live tab, enters the code, and is linked.

After linking, the driver taps Start Trip and passengers can see the
bus. Location is sent only while the trip is on, and stops at End Trip.

## Version

Current version: **2.5**
