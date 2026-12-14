# Project Overview

**Title:** IoT-Based Robotic Temperature Monitoring System
**Original title:** IoT Enabled Integrated Robotic Temperature Monitoring for Communicable Disease Prevention
**Type:** Educational hardware prototype (B.E. Biomedical Engineering STEM project, June 2025)

## Background

The report describes traditional temperature monitoring as manual and bedside-based, with no wireless connectivity, remote access or automatic alerts. It proposes a movable, Wi-Fi enabled system so temperature can be checked remotely and with less close human contact, for example during outbreaks of communicable diseases.

## What was built

A four-wheel rover with:

- a NodeMCU (ESP8266) controller with Wi-Fi,
- an L298N motor driver and DC gear motors,
- an MLX90614 non-contact infrared temperature sensor,
- a battery supply,
- a mobile "Wi-Fi Controller" app for driving the rover.

An Arduino Uno with the Arduino IDE Serial Monitor was also used to read the MLX90614 (see "Technical Details to Verify" in the main README).

## Objectives

- Contactless temperature measurement.
- Remote, wireless control of a mobile platform.
- Integration of sensing, actuation and wireless communication.

## Scope and limitations

- Educational prototype only; not a medical device and not clinically validated.
- Only temperature sensing is documented. Heart rate, blood pressure and SpO2 are mentioned in the report's text but no hardware for them is shown.
- No accuracy testing against a reference thermometer is documented.
- The report's later sections discuss cloud, AI and EHR integration as ideas; they are **not** part of the built prototype.

## Conclusion (from the report, summarized)

The report concludes that IoT-enabled temperature monitoring can support remote monitoring, earlier detection of abnormal temperatures and data sharing, and proposes future work in additional sensors, AI/ML analytics, security, and longer battery life.
