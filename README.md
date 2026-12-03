# 🩸 PulseLink — Real-Time Blood Bank, Emergency & Donor Network


**PulseLink** is a location-aware emergency response web application that connects patients in critical need with nearby compatible blood donors, blood banks, hospitals, and police stations in real time. Built with Haversine geospatial matching, an RBC blood compatibility engine, and live OpenStreetMap (Overpass API) facility lookups, PulseLink streamlines 24/7 SOS dispatch from a single browser interface.

🔗 **Live App:** [https://charanthej0406.github.io/Pulselink/](https://charanthej0406.github.io/Pulselink/)

---

## ✨ Key Features

### 📍 Precision Geolocation & Live Tracking
- **GPS Auto-Detection & Live Tracking:** Automatically detects device coordinates with an optional real-time tracking toggle.
- **Manual Coordinate Override:** Enter custom Latitude (`-90` to `90`) and Longitude (`-180` to `180`) values to test or dispatch in any region.
- **One-Tap Google Maps Integration:** Instant deep links to view your active location and nearby blood banks, hospitals, and police stations.

### 🚨 24/7 Emergency Blood Dispatch
- **RBC Compatibility Engine:** Automatically calculates medically compatible donor blood groups for any recipient (`A+`, `A-`, `B+`, `B-`, `AB+`, `AB-`, `O+`, `O-`).
- **Configurable Dispatch Parameters:** Specify patient/caller name, units required, urgency level (`Critical Trauma`, `Urgent`, `Standard`), search radius (`2 km`, `5 km`, `12 km`, `25 km`), and emergency contact number.
- **Auto-Formatted Emergency SMS Dispatch:** Generates a ready-to-send SOS message targeting nearby recipients with one-click **Copy SMS** and **Open in Mobile SMS** (`sms:`) support.
- **Live Emergency Dashboard:** Displays real-time counts of compatible blood units within radius, eligible nearby donors, the nearest 24/7 trauma hospital, and the nearest police station.

### 🗺️ Live Nearby Emergency Network
- **Overpass API Lookup:** Scans and lists real-world nearby facilities using OpenStreetMap data.
- **Haversine Distance Sorting:** Ranks every facility and donor by exact geodesic distance from the active location.
- **Category Filtering & Directions:** Filter between `All`, `Blood Banks`, `Hospitals`, `Police Stations`, and `Matching Donors`, with one-tap Google Maps directions.

### 📥 Donor Ping Inbox & Registration
- **Interactive Donor Switching:** Switch between 10 pre-loaded donors or newly registered custom donors to simulate real-time alert reception.
- **Radius & Compatibility Filtering:** Incoming emergency pings appear only for donors who match the recipient's RBC compatibility and fall within the active search radius.
- **90-Day Medical Cooldown Safeguard:** Accepting/completing a donation automatically triggers a 90-day medical recovery cooldown to protect donor health.
- **Live Donor Registration:** Add new donors (Name, Blood Group, Distance, Phone, Neighborhood/Area) directly into the active network.

### 🏥 Blood Bank Live Inventory Control
- **Real-Time Stock Sync:** Adjust blood unit counts across 5 blood banks with instant synchronization to the Emergency Dispatch dashboard and summary cards.
- **Visual Stock Health Status:** Color-coded inventory thresholds for **Healthy (`3+`)**, **Low (`1–2`)**, and **Critical (`0`)** unit levels.
- **One-Click Reset:** Restore default blood bank inventory, reset donor states, and re-scan nearby facilities at any time.

---

## 🛠️ Tech Stack & Core Algorithms

| Component | Technology / Method |
| :--- | :--- |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript |
| **Geospatial Math** | Haversine Formula (exact great-circle distance calculation) |
| **Mapping & Facility Data** | OpenStreetMap Overpass API, Browser Geolocation API, Google Maps Deep Links |
| **Medical Logic** | RBC Blood Group Compatibility Matrix & 90-Day Recovery Cooldown Enforcement |
| **Communication** | Auto-formatted Mobile SMS Dispatch (`sms:` URI & Clipboard API) |
| **Hosting** | GitHub Pages |

---

## 🚀 Getting Started

### Option 1: Use the Live Web App
Open [https://charanthej0406.github.io/Pulselink/](https://charanthej0406.github.io/Pulselink/) in any modern desktop or mobile browser and allow location access (or enter manual coordinates).

### Option 2: Run Locally
```bash
# Clone the repository
git clone [https://github.com/charanthej0406/Pulselink.git](https://github.com/charanthej0406/Pulselink.git)

# Navigate into the project directory
cd Pulselink

# Open index.html directly in your browser or serve locally
npx serve .
```

> **Note:** Browser Geolocation requires a secure context (`https://` or `localhost`). Running via a local server or GitHub Pages is recommended for GPS auto-detection.

---

## 📸 Screenshots
<img width="960" height="600" alt="Screenshot 2026-12-03 105219" src="https://github.com/user-attachments/assets/d8340732-2bec-4506-8a2e-3f8cd87b2fda" />

## 🧭 Workflow Overview

1. **Locate:** PulseLink detects your GPS coordinates (or accepts manual Lat/Lng) and queries the Overpass API for nearby emergency facilities.
2. **Dispatch:** Enter patient details, blood group, urgency, and search radius, then trigger an SOS alert to ping eligible donors and generate an emergency SMS.
3. **Respond:** Switch to the **Donor Ping Inbox** to view incoming compatible alerts and fulfill donations (activating the 90-day cooldown).
4. **Monitor:** Manage unit availability in **Blood Bank Live Inventory Control** and watch stock changes sync across the network in real time.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
