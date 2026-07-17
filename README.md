# AR-Based-Smart-Switch-using-ESP32
AR Switch is an Augmented Reality based IOT project that uses Unity and Vuforia Engine to overlay virtual buttons on a predefined image targets.These virtual controls communicate wirelessly with an ESP32 to switch LEDs in real time, demonstrating an intuitive AR interface for smart device control.This system is integration of AR, embedded and IOT.

# Demo
This project was developed as a team project.
Demo Video : https://www.linkedin.com/posts/vignesh-g2403_augmentedreality-arswitch-unity-ugcPost-7220460793467695104-XwMi?utm_source=share&utm_medium=member_android&rcm=ACoAAEnUmcMBRU4E7LgaKugisxj_mjVVk2hUgkg

# Features
- Augmented Reality based virtual switch
- Image Target Recognition
- Wireless communication with ESP32
- Real-time LED ON/OFF control
- Unity + Vuforia integration
- User-friendly AR interface
- Expandable to multiple home appliances

# Hardware
- ESP32 Development Board
- LEDs
- 220Ω Resistors
- Breadboard
- Jumper Wires

# Working
1. User opens the AR application.
2. Camera detects the predefined image target.
3. Virtual buttons appear on the image.
4. User presses a virtual button.
5. Unity sends a command to ESP32.
6. ESP32 toggles the respective LED.
7. LED status changes in real time.