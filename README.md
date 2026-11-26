# MoodClip: A Wearable Digital Mood Display

## Project Overview

MoodClip is a compact, wearable electronic accessory designed to allow users to communicate their current mood through a customizable digital display. Combining wearable technology, embedded programming, and interactive design, the project transforms a traditional hair clip into a small digital communication device.

The system is built around the **LILYGO T-Display S3**, an ESP32-S3-based microcontroller board featuring an integrated color TFT display. The device uses programmed graphics, colored backgrounds, and continuously scrolling text to represent five different emotional states: Happy, Relaxed, Sad, Nervous, and Calm.

## Technical Design and Functionality

The device uses an ESP32-S3 microcontroller to control the display, process button inputs, and execute the programmed animations.

Its primary features include:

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

## Project Goals

The goal of MoodClip is to explore how wearable electronics can create new ways for people to express themselves. By combining a familiar fashion accessory with interactive digital technology, the project demonstrates how embedded systems can be used in creative, practical, and personalized applications.

Future development includes integrating a rechargeable battery, designing a compact protective enclosure, and refining the physical assembly to make the device comfortable and suitable for everyday wear.

## Innovation

MoodClip combines fashion and technology in a small interactive device. Rather than functioning as a conventional hair accessory, it uses programmable digital content to give the wearer a simple and expressive way to communicate their mood.
