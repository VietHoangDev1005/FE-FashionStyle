# FashionStyle – Mobile App (Flutter)

Android shopping app for big-size fashion. Users can browse products, get size advice from an AI chat that uses their body measurements, pay by QR, and track the shipper live on a map.
Backend API (.NET 9): [BE-FashionStyle](https://github.com/VietHoangDev1005/BE-FashionStyle)

## Tech stack

- **Flutter / Dart** (SDK ^3.10), **Provider** for state management
- **Dio** REST client with JWT + refresh token, `flutter_secure_storage` for tokens
- **SignalR** (`signalr_netcore`) for real-time chat with staff
- **OpenStreetMap** (`flutter_map`, `geolocator`, `geocoding`) for address picking and live delivery tracking
- Google Sign-In, local notifications, `cached_network_image`

## Features

**Customer**
- Register with email OTP, login, Google login, forgot / change password
- Home, categories, search, product detail with size–color variants and size guide
- Body measurements in the profile; AI chat that suggests products and the right size
- Cart, wishlist, vouchers, address book with a map picker
- Checkout with COD or SePay QR payment, order history, live order tracking on a map
- Reviews, refund requests, notifications, chat with staff

**Shipper:** assigned orders, and a delivery screen that sends GPS location for live tracking
**Staff / Admin:** manage products, orders, refunds, vouchers and users; reply to customer chats

## Project structure

```
lib/
  config/     API endpoints, routes, theme
  models/     Data models (product, order, cart, ...)
  services/   API calls (Dio), SignalR chat, location, storage
  providers/  App state (auth, cart, orders, ...)
  screens/    UI by feature: auth, product, cart, checkout, order, chat, shipper, admin, ...
```

## Run locally

Requires Flutter SDK 3.10+ and an Android emulator or device.

```bash
flutter pub get
flutter run
```

By default the app uses the deployed API (`https://be-fashionstyle.onrender.com/api`). The first request can take 30–60 s while the free server wakes up.
To use a local backend, set `useLocalServer = true` in `lib/config/api_config.dart` and set `_localUrl` to `http://10.0.2.2:5118/api` for the emulator, or to your computer's LAN IP for a real phone.

## About

Course project for **PRM393** at FPT University (Mar 2026). I built the whole mobile app.

**Nguyen Viet Hoang** · hoangnv10052004@gmail.com
