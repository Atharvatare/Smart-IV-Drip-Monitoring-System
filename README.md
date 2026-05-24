# Smart-IV-Drip-Monitoring-System

# Smart IoT Medical Telemetry System: Automated IV Drip Monitoring

An IoT-based automated healthcare solution designed to monitor patient saline levels in real-time, send alerts to medical staff, and execute a physical cutoff for patient safety. This project was successfully exhibited at **Advantage Vidarbha 2026**.

## 📝 Project Overview
In busy hospitals, tracking IV fluid levels manually can lead to delays. This system automates the process by continuously measuring the weight of the saline bottle using sensors. 

If the fluid levels run low, the system sends continuous notifications to the assigned nurse and doctor. If the staff is delayed and cannot attend to the patient, a local bedside alarm sounds, and a mechanical valve physically stops the fluid flow before the line runs dry to keep the patient safe.

---

## 🚀 Key Features
- **Real-Time Weight Tracking:** Uses a weight sensor to check how much fluid is left.
- **Repeated Mobile Alerts:** Sends continuous notifications to mobile apps at specific levels (60ml, 50ml, and 40ml).
- **Bedside Audio Alarm:** Sounds a loud buzzer in the room if the nurse is delayed.
- **Automated Fluid Cutoff:** Physically clamps and stops the saline flow automatically to protect the patient.
- **Staff-Patient Mapping:** Connects specific patients to their designated doctors and nurses.

---

## 🔌 How It Works (Step-by-Step)
1. **Measurement:** A load cell sensor constantly measures the physical weight of the saline bottle.
2. **Processing:** An ESP32 microcontroller processes this weight data and sends it to a Node.js backend server over Wi-Fi.
3. **60ml Target:** When the fluid drops to 60ml, a notification is sent to the assigned nurse's mobile app.
4. **50ml Target:** If the nurse has not arrived and fluid drops to 50ml, an urgent alert goes to both the nurse and the doctor.
5. **40ml Emergency:** If the fluid drops to 40ml without being attended to, a local buzzer sounds loudly, and a valve physically closes the IV line to stop the flow completely.

---

## 🛠️ Technology Stack
- **Hardware:** ESP32 Microcontroller, Load Cell Sensor, HX11 Amplifier, Piezo Buzzer, Solenoid Valve.
- **Backend Software:** Node.js, Express API, MongoDB.
- **Communication:** Wi-Fi, WebSockets / Mobile Push Notifications.


---

## 🏥 The Patient Safety Story: How It Works in the Ward

Imagine a busy night shift in a large hospital ward. The corridors are quiet, but the nurses and doctors are completely stretched, caring for dozens of patients across multiple floors. 

In Room 304, a patient is receiving a critical saline IV drip. Normally, a nurse would have to walk into this room every hour, shining a flashlight on the plastic bottle just to check how much liquid is left. If they get distracted by an emergency down the hall, that bottle could run empty, causing severe safety risks for the patient.

Tonight, Room 304 is equipped with this Smart IV Monitoring System, and here is how it protects the patient:

*   **Stage 1: The Quiet Watchman (60ml Remaining)**
    The patient is fast asleep. A small, smart weight sensor is constantly measuring the saline bottle. The physical weight is instantly converted into data and sent through the hospital’s Wi-Fi. Suddenly, the volume drops to 60ml. Down at the main nursing station, Nurse Sarah's phone lights up with a calm, clear notification: 
    *"🔔 Room 304: Saline level is at 60ml. Please check in when available."*

*   **Stage 2: The Urgent Reminder (50ml Remaining)**
    Ten minutes pass. Nurse Sarah gets called into an unexpected emergency in another room. Meanwhile, the saline continues to drop, hitting the 50ml mark. The system realizes no one has checked into Room 304 yet. It escalates the situation. This time, both Nurse Sarah’s phone and Resident Doctor Rahul’s phone vibrate with an urgent, high-priority alert:
    *"⚠️ Urgent: Room 304 saline dropping fast (50ml). Assigned staff, please attend."*

*   **Stage 3: The Ultimate Fail-Safe (40ml Emergency)**
    Before Doctor Rahul can reach the door, a critical delay happens on the floor. The fluid hits the danger zone: 40ml. The software realizes human response has been delayed, so the hardware takes over to save the patient. Instantly, a loud buzzer sounds right inside Room 304 to warn nearby ward staff. Simultaneously, an electronic valve attached to the IV line clicks shut, **physically stopping the flow of the fluid**. The patient remains completely safe, the line is locked, and the system keeps sounding the alarm until the medical team arrives, clicks "Reset" on their mobile app, and changes the bottle.
