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
