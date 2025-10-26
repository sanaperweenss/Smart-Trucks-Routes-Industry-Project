# 🚛 Smart Truck Routing Android App

A navigation solution designed specifically for truck drivers to plan efficient, cost-effective, and optimized delivery routes. Built during Summer Internship 2025 at **Tata Motors Ltd., Jamshedpur**.

[![GitHub](https://img.shields.io/badge/GitHub-Repository-blue)](https://github.com/tangent248/truck_routes)

## 🎯 Overview

The **Smart Truck Routing Android App** revolutionizes logistics and transportation by offering an intelligent navigation solution tailored for truck drivers. Unlike general navigation apps, this project focuses on commercial vehicle requirements by offering route suggestions based on road type, toll presence, traffic data, and truck load.

### Key Highlights

- 🚀 **Three Route Options**: Fastest (traffic-aware), Shortest (distance-based), and Toll-Free
- 💰 **Fuel Cost Estimator**: Calculates estimated cost based on truck load and distance
- 🗺️ **Real-Time Navigation**: Live truck tracking with interactive map interface
- 🔐 **Secure Authentication**: Firebase-powered login and registration
- 📱 **Modern UI**: Built with Jetpack Compose for smooth, responsive experience

## ✨ Features

- ✅ **User Authentication** - Secure login/registration via Firebase Authentication
- ✅ **Smart Route Planning** - Three optimized route types with distance and time estimates
- ✅ **Fuel Cost Calculator** - Estimates logistics expenses using formula: ₹8000/ton per 1000 km
- ✅ **Live Map View** - Real-time navigation with moving truck icon
- ✅ **Route Summary** - Bottom sheet displaying route details, distance, time, and cost
- ✅ **Traffic-Aware Routing** - Fetches real-time road conditions via Google Routes API v2
- ✅ **Modern UI/UX** - Clean, intuitive interface built with Jetpack Compose

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **Kotlin** | Primary programming language |
| **Jetpack Compose** | Modern UI toolkit for declarative UI |
| **Firebase Authentication** | Secure user management |
| **Google Maps SDK** | Interactive map display |
| **Google Maps Routes API v2** | Real-time route fetching |
| **Retrofit + Coroutines** | Network handling and async operations |
| **FusedLocationProviderClient** | Accurate device location tracking |
| **Material Design** | Modern Android design principles |
| **Android Studio** | IDE for development and debugging |
| **Gradle** | Build automation and dependency management |

## 💻 System Requirements

### For Development

- **OS**: Windows 10/11, macOS, or Linux
- **Android Studio**: Latest stable version with Jetpack Compose support
- **JDK**: Java Development Kit 17 or above
- **Kotlin Plugin**: Enabled in Android Studio
- **Firebase Project**: Set up via [firebase.google.com](https://firebase.google.com)
- **Google Maps API Key**: Activated via Google Cloud Console

### For Users

- **Android Device**: Running Android 7.0 (API 24) or above
- **RAM**: Minimum 2 GB (4 GB recommended)
- **Processor**: ARM-based processor (Octa-core preferred)
- **Internet**: Required for real-time routes and maps
- **GPS**: Needed for location tracking
- **Permissions**: Location access enabled

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/tangent248/truck_routes.git
cd truck_routes
```

### Configure Firebase

1. Create a Firebase project at [firebase.google.com](https://firebase.google.com)
2. Download `google-services.json`
3. Place it in `app/` directory
4. Enable Authentication in Firebase Console

### Configure Google Maps API

1. Get API key from [Google Cloud Console](https://console.cloud.google.com)
2. Enable **Maps SDK for Android** and **Routes API v2**
3. Add API key to `local.properties` or `AndroidManifest.xml`

### Build and Run

```bash
./gradlew build
```

Open project in Android Studio and run on emulator or physical device.

## 🔧 How It Works

### Route Calculation

The app uses **Google Maps Routes API v2** to fetch three distinct route types:

1. **Fastest Route**: Uses `TRAFFIC_AWARE_OPTIMAL` parameter for quickest route based on live traffic
2. **Shortest Route**: Prioritizes minimum distance while avoiding toll roads
3. **Toll-Free Route**: Avoids toll roads and truck-restricted areas for safe commercial travel

### Fuel Cost Formula

```
Estimated Cost = Load (tons) × ₹8000 × (Distance ÷ 1000)
```

**Example**: 2 tons load, 500 km distance
```
Cost = 2 × ₹8000 × (500 ÷ 1000) = ₹8000
```

## 📁 Project Structure

```
truck_routes/
├── .idea/                          # IDE configuration
├── app/
│   └── src/
│       ├── androidTest/            # Instrumented tests
│       ├── main/
│       │   └── java/com/group_7/truck_routes/
│       │       ├── screens/        # UI screens (Home.kt, Maps.kt)
│       │       ├── ui/theme/       # Theme definitions
│       │       ├── viewModel/      # Logic (MainActivity.kt, Routes.kt)
│       │       └── res/            # Resources & AndroidManifest.xml
│       └── test/                   # Unit tests
├── gradle/                         # Gradle wrapper
├── build.gradle.kts               # Project build script
├── settings.gradle.kts            # Gradle settings
└── README.md                      # This file
```

## 👥 Team

**Team Members:**
- Sana Perween
- Abhishek Kumar
- Kashish Kumari
- Rasmeet
- Samule
- Chris Lakra

**Submitted to:**  
Tata Motors Ltd., Jamshedpur  
Summer Internship 2025

## 🙏 Acknowledgements

We express sincere gratitude to **Tata Motors Ltd., Jamshedpur** for providing this internship opportunity and practical exposure to real-world software development. Special thanks to our mentors, college faculty, and team members for their continuous support and collaboration.

## 🔮 Future Scope

### Planned Enhancements

- 🎤 **Voice Navigation**: Turn-by-turn voice guidance for hands-free driving
- 📴 **Offline Maps**: Support for areas with poor network connectivity
- ⛽ **Toll & Fuel Stations**: Display toll booths and fuel stations along routes
- 📍 **Multi-Stop Routes**: Add multiple waypoints in a single trip
- 📊 **Driver Profile & History**: Store past routes and trip analytics
- 🔔 **Push Notifications**: Alerts for traffic, accidents, and weather conditions

## 📚 References

- [Google Maps Routes API v2 Documentation](https://developers.google.com/maps/documentation/routes)
- [Firebase Authentication Documentation](https://firebase.google.com/docs/auth)
- [Jetpack Compose Official Documentation](https://developer.android.com/jetpack/compose/documentation)
- [Kotlin Programming Language](https://kotlinlang.org/docs/home.html)
- [Material Design for Android](https://m3.material.io)

## 📄 License

This project was developed as part of an internship at Tata Motors Ltd. All rights reserved.

---

**Made with ❤️ by Team CORE7**  
*Empowering truck drivers with smart routing solutions*
