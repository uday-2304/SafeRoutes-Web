# 🛡️ SafeRoute — Pedestrian Safety & Navigation Intelligence

> **Real people. Safer routes. Brighter cities.**  
> *Because the fastest route isn't always the safest.*

**Live Demo:** [SafeRoute Web App](https://main.d2bhfkj7lhkdjd.amplifyapp.com/)

---

## 📖 Overview

**SafeRoute** is a safety-aware pedestrian navigation prototype designed to add real-world street context that traditional maps miss [0.1.1]. While standard GPS apps optimize purely for speed—often directing walkers down poorly lit shortcuts—SafeRoute balances travel time with physical street conditions, live community hazard reports, and rapid emergency response tools [0.1.1].

*(Note: Built as a prototype for hackathon demonstration [0.1.1].)*

---

## ✨ Key Features

* **🛣️ Safety-Aware Route Comparison:** Side-by-side comparison between the **Direct/Faster Route** and the **Safer Route** (e.g., prioritizing broad commercial avenues with open storefronts over unlit alleys) [0.1.1].
* **🧠 Multi-Layer Safety Intelligence:** Evaluates routes across four core physical and environmental dimensions [0.1.1]:
  * **Street Illumination:** Operational streetlamps and lit storefront light cones [0.1.1].
  * **Pedestrian Activity:** Foot traffic density and well-populated waypoints [0.1.1].
  * **Safety Infrastructure:** Presence of safe transit corridors [0.1.1].
  * **Community Hazards:** Active warnings and reported street deficits [0.1.1].
* **📡 Community Signals & Hazard Reporting:** Real-time crowd-sourced reporting (e.g., streetlamp outages or low-illumination corridors) that dynamically triggers route avoidance for nearby walkers [0.1.1].
* **🚨 Interactive Emergency SOS:** One-tap SOS trigger featuring [0.1.1]:
  * A **5-second cancelable grace window** (with instant override) to prevent false alarms [0.1.1].
  * Automatic **GPS coordinate packaging** and route context [0.1.1].
  * Instant **alert broadcast** to designated emergency contacts [0.1.1].
* **👤 User & Contact Management:** Dedicated views for an **Interactive Map**, **Community Feed**, **Incident Reporting**, **Emergency Contacts**, and **User Profile** [0.1.1].

---

## 🧭 User Flow

1. **Journey & Route Choice:** Enter a destination to compare travel time vs. street-level safety waypoints [0.1.1].
2. **Safety Layer Inspection:** Review street illumination, foot traffic, and active hazard flags along the path [0.1.1].
3. **Community Radar:** View localized 500m radius pedestrian alerts or submit a new incident report [0.1.1].
4. **Emergency Readiness:** Access the persistent SOS simulation and trusted contact broadcast system at any point during transit [0.1.1].

---

## 🚀 Getting Started (Local Development)

*(Update this section with your specific framework commands and environment variables)*

```bash
# 1. Clone the repository
git clone https://github.com
cd saferoute

# 2. Install dependencies
npm install

# 3. Configure environment variables
cp .env.example .env
# Add your Maps / GIS API keys inside .env

# 4. Run the development server
npm run dev
