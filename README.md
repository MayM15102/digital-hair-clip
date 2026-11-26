# Mood Display Hair clip 

## Project Overview

MoodClip is a compact, wearable electronic accessory designed to allow users to communicate their current mood through a customizable digital display. Combining wearable technology, embedded programming, and interactive design, the project transforms a traditional hair clip into a small digital communication device.

The system is built around the **LILYGO T-Display S3**, an ESP32-S3-based microcontroller board featuring an integrated color TFT display. The device uses programmed graphics, colored backgrounds, and continuously scrolling text to represent five different emotional states: Happy, Relaxed, Sad, Nervous, and Calm.

## Technical Design and Functionality

The device uses an ESP32-S3 microcontroller to control the display, process button inputs, and execute the programmed animations.

Its primary features include;

- **Five Mood Modes:** Users can select between Happy, Relaxed, Sad, Nervous, and Calm.
- **Color-Coded Interface:** Each mood is assigned a distinct pastel background color to make the selected mode visually recognizable.
- **Scrolling Text Animation:** The selected mood and a heart symbol continuously scroll horizontally across the display.
- **Physical Button Controls:** Two onboard buttons allow users to switch between moods without requiring a phone or external application.
- **Embedded Software:** The interface and animations are programmed in C++ using the Arduino IDE.
- **Display Management:** The TFT_eSPI graphics library controls the screen, while sprite-based rendering helps reduce flickering and improve animation smoothness.
- **Wearable Design:** The compact electronics are intended to be incorporated into a hair clip or similar wearable accessory.

## Hardware and Software

**Hardware:**
- LILYGO T-Display S3 development board
- Integrated TFT color display
- Two onboard physical buttons
- 3.7V LiPo battery planned for portable operation
- Wearable hair clip enclosure (planned)

**Software:**
- Arduino IDE
- C++ programming language
- TFT_eSPI graphics library
- ESP32-S3 microcontroller platform
