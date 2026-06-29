# capstone
# 🚨 LifeBridge AI – Emergency Response & Disaster Assistant

<p align="center">
  <img src="assets/banner.png" alt="LifeBridge AI Banner" width="100%">
</p>

<p align="center">

![HTML](https://img.shields.io/badge/HTML5-orange?style=for-the-badge\&logo=html5)
![CSS](https://img.shields.io/badge/CSS3-blue?style=for-the-badge\&logo=css3)
![JavaScript](https://img.shields.io/badge/JavaScript-yellow?style=for-the-badge\&logo=javascript)
![Leaflet](https://img.shields.io/badge/Leaflet.js-green?style=for-the-badge)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-Map-brightgreen?style=for-the-badge)

</p>

---

# 🌍 Overview

**LifeBridge AI** is an intelligent disaster management and emergency response platform that helps citizens, volunteers, NGOs, hospitals, and government authorities coordinate efficiently during natural disasters and emergencies.

The platform combines **interactive maps**, **AI-powered assistance**, **SOS management**, **community collaboration**, **resource tracking**, and **real-time disaster simulations** into one modern web application.

---

# 🎯 Problem Statement

During disasters:

* Emergency information is scattered.
* Citizens struggle to find nearby shelters.
* Hospitals become overloaded.
* Rescue teams receive delayed information.
* Missing person information is difficult to manage.
* Community resources are not coordinated.

LifeBridge AI solves these challenges through a unified digital emergency response platform.

---

# ✨ Features

## 🚨 Active Crisis Dashboard

* Live emergency statistics
* Alert ticker
* Weather updates
* Disaster severity
* Emergency level indicator
* Grid status
* Internet connectivity

---

## 🗺 Interactive Crisis Map

Built using **Leaflet.js**

Includes

* 🟢 Shelters
* 🔵 Hospitals
* 🔴 Blocked roads
* 🟠 Flood zones
* 🔴 Live SOS markers
* Safe travel routes

Users can click markers to view

* Shelter occupancy
* Available beds
* Food availability
* Emergency contacts
* Wait time

---

## 🚑 SOS Emergency Center

Citizens can submit emergency requests.

Information collected

* Name
* Contact
* GPS Location
* Emergency Type
* Description

Once submitted

* Incident appears on map
* Alert is generated
* Dashboard updates
* AI Assistant responds
* Rescue queue updated

---

## 👨‍👩‍👧 Safe Register

Allows citizens to register themselves as safe.

Features

* Live Safe Register
* Search people
* Shelter information
* Last updated timestamp

---

## 🔍 Missing Persons Bulletin

People can report missing relatives.

Contains

* Photo
* Name
* Age
* Gender
* Last Seen
* Status
* Search Filters

---

## 🤝 Community Volunteer Hub

Citizens can

Offer

* Food
* Water
* Medicine
* Shelter
* Vehicles
* Medical Assistance

Request

* Rescue
* Food
* Water
* Blood
* Medicine

Automatic volunteer matching engine pairs resources with requests.

---

## 🤖 LifeBridge AI Assistant

Interactive chatbot capable of answering

* First Aid
* Emergency Procedures
* Disaster Guidelines
* Shelter Recommendations
* Medical Advice (General)
* Emergency Contacts
* Road Safety

---

## 🎒 Dynamic Survival Checklist

Generate disaster-specific emergency kits.

Supports

* Flood
* Cyclone
* Earthquake
* Fire
* Medical Emergency

Checklist is saved locally.

---

## ⚡ Disaster Simulator

Simulate disasters including

* Flash Flood
* Cyclone
* Earthquake
* Wildfire
* Heatwave

Simulation dynamically updates

* Roads
* Shelters
* Hospitals
* Alerts
* Dashboard
* AI responses

---

## 📡 Offline Mode

Designed for low bandwidth situations.

Features

* Cached shelters
* Text-only interface
* Survival guides
* Emergency contacts
* Reduced graphics
* High contrast mode

---

# 🏗 System Architecture

```
                    +----------------------+
                    |      Citizens        |
                    +----------+-----------+
                               |
                               |
                      User Interaction
                               |
                               v

      +---------------------------------------------+
      |            LifeBridge AI Platform            |
      +---------------------------------------------+

      Dashboard
      Interactive Map
      SOS Center
      Volunteer Hub
      Missing Persons
      AI Assistant
      Supply Checklist
      Disaster Simulator

                |
                |
       -------------------------
       |          |            |
       |          |            |

 Leaflet Map   Local Storage   AI Engine
       |          |            |
       |          |            |
       -------------------------
                |
                |
        Application State
```

---

# 🔄 Application Workflow

```
User Opens Website
        │
        ▼

Dashboard Loads

        │

        ▼

Select Module

 ├── Dashboard
 ├── Crisis Map
 ├── SOS
 ├── Volunteers
 ├── Missing Persons
 ├── Checklist
 └── AI Assistant

        │

        ▼

Perform Action

        │

        ▼

Update Application State

        │

        ▼

Dashboard Refreshes

        │

        ▼

Map Updates

        │

        ▼

Alerts Generated
```

---

# 🚑 SOS Workflow

```
Citizen

     │

     ▼

Submit SOS

     │

     ▼

Emergency Stored

     │

     ▼

Map Marker Created

     │

     ▼

Alert Broadcast

     │

     ▼

Dashboard Updated

     │

     ▼

AI Assistant Responds

     │

     ▼

Volunteer Matching

     │

     ▼

Incident Closed
```

---

# 🤝 Volunteer Workflow

```
Volunteer

      │

      ▼

Offer Resource

      │

      ▼

Resource Database

      │

      ▼

Matching Engine

      │

      ▼

SOS Request

      │

      ▼

Volunteer Assigned

      │

      ▼

Mission Completed
```

---

# 🧠 AI Assistant Workflow

```
User Question

      │

      ▼

Natural Language Processing

      │

      ▼

Intent Detection

      │

      ▼

Knowledge Base

      │

      ▼

Generate Response

      │

      ▼

Display Safety Guidance
```

---

# 🗺 Crisis Map Workflow

```
Initialize Map

      │

      ▼

Load Shelters

Load Hospitals

Load Roads

Load SOS

      │

      ▼

Create Markers

      │

      ▼

User Clicks Marker

      │

      ▼

Popup Opens

      │

      ▼

Display Information
```

---

# 💻 Technology Stack

| Technology    | Purpose          |
| ------------- | ---------------- |
| HTML5         | Structure        |
| CSS3          | Styling          |
| JavaScript    | Logic            |
| Leaflet.js    | Interactive Maps |
| OpenStreetMap | Map Tiles        |
| Font Awesome  | Icons            |
| LocalStorage  | Offline Data     |
| Chart.js      | Dashboard Charts |

---

# 📂 Project Structure

```
LifeBridge-AI/

│
├── index.html
├── style.css
├── app.js
│
├── assets/
│     ├── images/
│     ├── icons/
│     ├── logo/
│
├── data/
│     ├── shelters.json
│     ├── hospitals.json
│     ├── volunteers.json
│     ├── disasters.json
│
└── README.md
```

---

# 🎨 UI Features

* Modern Dark Theme
* Glassmorphism
* Neon Glow Effects
* Responsive Design
* Animated Cards
* Interactive Maps
* Smooth Page Transitions
* Animated Charts
* Typing AI Effect
* Live Alert Ticker

---

# 🚀 Future Enhancements

* Firebase Authentication
* MongoDB Database
* Node.js Backend
* Socket.io Real-Time Communication
* GPS Navigation
* AI Image Damage Detection
* Voice-Based SOS
* Push Notifications
* Progressive Web App (PWA)
* Government API Integration
* Drone Monitoring
* Weather API Integration

---

# 📸 Suggested README Images

Store these images inside:

```
assets/readme/
```

Recommended filenames:

```
banner.png
dashboard.png
crisis-map.png
sos-center.png
ai-chat.png
volunteer-hub.png
missing-persons.png
supply-checklist.png
offline-mode.png
architecture.png
workflow.png
sos-workflow.png
volunteer-workflow.png
simulator.png
```

---

# 📄 License

This project is developed for educational, hackathon, and research purposes.

---

# 👨‍💻 Authors

**LifeBridge AI Team**

* Frontend Development
* UI/UX Design
* JavaScript Logic
* AI Assistant
* Disaster Simulation
* Emergency Response Platform

---

⭐ **If you like this project, don't forget to give it a star!**
