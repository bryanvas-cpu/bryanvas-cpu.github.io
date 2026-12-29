---
title: "AQISM: Portable Indoor Air Quality Monitor"
description: Low-cost PM / CO2 / VOC monitor with on-device calibration, GSM + Wi-Fi cloud upload, validated against Atmos and GRIMM (B.Tech final year project)
date: 2026-05-04
categories: [Projects, Environmental Engineering, Hardware]
tags: [hardware, embedded, pcb, air quality, sensors, iot]
author: "Bryan Vas"
image: assets/images/AQISM/final_device.jpg # Feature image for the post
---

# Portable Low-Cost Indoor Air Quality Monitor with Embedded Calibration and Cloud Connectivity

My B.Tech final year project at IIT (ISM) Dhanbad (session 2025–26), Department of Environmental Science and Engineering, under the guidance of Prof. Saifi Izhar.

**Status: Completed.** Four finished units were built and validated in four collocation campaigns against commercial monitors (Atmos units and Airshed/Tera NextPM units) and a research-grade GRIMM 11-D aerosol spectrometer.

**Everything was done by me:** PCB design, hardware and enclosure, firmware, cloud dashboard, the collocation experiments and the data analysis.

<div style="display: flex; justify-content: center; margin-bottom: 24px;">
  <div style="max-width: 380px; width: 100%;">
    <img src="assets/images/AQISM/four_units.jpg" alt="Four finished units" style="width: 100%; height: auto; border-radius: 8px;">
    <div style="text-align: center; margin-top: 6px; font-weight: bold;">Four finished units</div>
  </div>
</div>

## Why

Research-grade instruments are accurate but expensive and bulky. Many low-cost monitors give up calibration control, depend on Wi-Fi only, or measure only particulate matter. The goal was a **portable, battery-powered, multi-sensor monitor** that a user can **recalibrate on the device itself**, that uploads data over **GSM or Wi-Fi**, and that costs far less than the benchmarked devices.

| | AQISM | Atmos |
|---|---|---|
| Cost | ~₹13–15k | ~₹50k |
| Sensing | PM, CO2, VOC, T/RH, GPS | PM, T/RH |
| Link | GSM + Wi-Fi | GSM |
| Calibration | On the device | — |

## Hardware

- **ESP32** controller on a custom PCB designed by me.
- **Sensors:** Plantower **PMS7003** (laser-scattering PM1/PM2.5/PM10 and particle counts), Sensirion **SCD30** (NDIR CO2, temperature, humidity), Sensirion **SGP40** (VOC index).
- **Connectivity:** **SIM7080G** modem for GSM and GNSS/GPS, ESP32 Wi-Fi with a captive setup portal.
- **Storage and time:** microSD card for local CSV logs, RTC synchronised from GPS or NTP.
- **User interface:** 128×64 OLED, three buttons, RGB LED and buzzer for alerts.
- **Power:** Li-ion battery with charging and boost regulation, battery voltage measured with an ADS1115 ADC.
- **Modular layout:** sensors can be swapped, which keeps repair cost low. The enclosure follows Plantower's guidance on inlet/outlet airflow.

<div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; margin-bottom: 24px;">
  <div style="flex: 1 1 30%; min-width: 180px;">
    <img src="assets/images/AQISM/pcb_sensor_board.jpg" alt="Custom PCB with the sensors and display" style="width: 100%; height: auto;">
    <div style="text-align: center; margin-top: 6px; font-weight: bold;">Custom PCB with sensors and display</div>
  </div>
  <div style="flex: 1 1 30%; min-width: 180px;">
    <img src="assets/images/AQISM/internal_hardware.jpg" alt="Internal hardware" style="width: 100%; height: auto;">
    <div style="text-align: center; margin-top: 6px; font-weight: bold;">Internal hardware</div>
  </div>
  <div style="flex: 1 1 30%; min-width: 180px;">
    <img src="assets/images/AQISM/breadboard.jpg" alt="Breadboard prototype" style="width: 100%; height: auto;">
    <div style="text-align: center; margin-top: 6px; font-weight: bold;">Breadboard prototype</div>
  </div>
</div>

![System block diagram](assets/images/AQISM/block_diagram.jpg)
_System block diagram: hardware and communication (top), firmware and data flow (bottom)_

## Firmware

The firmware is a state machine on the ESP32:
1. **Boot and self-tests:** SCD30, SGP40, PMS7003, ADC, LED, buzzer, RTC and SD card are checked one by one.
2. **Connectivity:** GSM check and/or Wi-Fi portal, then time sync from GPS or NTP.
3. **Operational loop:** reads all sensors every 5 s, applies the stored calibration (y = m·x + c) to PM2.5, PM10, temperature and humidity, packages the readings with time and location, logs them to microSD, and uploads them to a **Firebase** realtime database (full history plus a "latest" record) for a remote live dashboard.
4. **Alerts:** LED and buzzer warnings at PM2.5 of 60 and 120 µg/m³ (based on the CPCB 24-hour limit) and CO2 above 1,000 ppm (a ventilation warning).
5. **Menu and calibration:** settings (data rate, Wi-Fi, SD card) and calibration from the device's own screen and buttons.

<div style="margin-bottom: 24px;">
  <div style="position: relative; width: 100%; padding-bottom: 56.25%; height: 0; overflow: hidden;">
    <div id="aqism-setup-video" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"></div>
  </div>
  <div style="text-align: center; margin-top: 8px; font-weight: bold;">Connection setup, played at 2× speed (<a href="https://youtu.be/l7lVcnJkFJk">watch on YouTube</a>)</div>
</div>

<script>
  // Embed the connection-setup video and play it at 2x speed (YouTube IFrame API).
  (function () {
    var tag = document.createElement('script');
    tag.src = 'https://www.youtube.com/iframe_api';
    document.head.appendChild(tag);
    window.onYouTubeIframeAPIReady = function () {
      new YT.Player('aqism-setup-video', {
        videoId: 'l7lVcnJkFJk',
        width: '100%',
        height: '100%',
        playerVars: { rel: 0, playsinline: 1 },
        events: {
          onReady: function (e) { e.target.setPlaybackRate(2); },
          onStateChange: function (e) {
            // Set 2x once on the first play; the viewer can still change the speed afterwards.
            if (e.data === YT.PlayerState.PLAYING && !e.target.__speedSet) {
              e.target.__speedSet = true;
              e.target.setPlaybackRate(2);
            }
          }
        }
      });
    };
  })();
</script>

## On-Device Calibration

One of the most practical features: calibration needs no computer and no return to the manufacturer.
- **CO2:** place the device in fresh air (~400 ppm) and trigger the SCD30's forced recalibration from the menu.
- **PM2.5, PM10, temperature, humidity:** the slope and intercept found by collocation with a reference are entered with the buttons and stored in the ESP32's non-volatile memory.

<div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 16px; align-items: flex-start; margin-bottom: 24px;">
  <div style="flex: 1 1 45%; min-width: 240px;">
    <img src="assets/images/AQISM/calibration_screens.jpg" alt="Calibration screens" style="width: 100%; height: auto;">
    <div style="text-align: center; margin-top: 6px; font-weight: bold;">Calibration screens</div>
  </div>
  <div style="flex: 0 1 260px;">
    <video src="{{ '/assets/images/AQISM/manual_calibration.mp4' | relative_url }}" controls muted playsinline preload="metadata" style="width: 100%; height: auto; border-radius: 8px;"></video>
    <div style="text-align: center; margin-top: 6px; font-weight: bold;">Manual calibration on the device</div>
  </div>
</div>

## Validation: Collocation Campaigns

The device was run side by side with other monitors, with incense and candle smoke used to create realistic indoor pollution events. All units logged once a minute. The data were cleaned (timestamp alignment, removal of duplicates, invalid rows and non-overlapping periods) into one master file per campaign, then compared with time-series plots, scatter plots with best-fit lines and correlation matrices.

<div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; margin-bottom: 24px;">
  <div style="flex: 1 1 45%; min-width: 220px;">
    <img src="assets/images/AQISM/collocation_setup.jpg" alt="Collocation setup" style="width: 100%; height: auto;">
    <div style="text-align: center; margin-top: 6px; font-weight: bold;">Collocation with Atmos and other monitors</div>
  </div>
  <div style="flex: 1 1 45%; min-width: 220px;">
    <img src="assets/images/AQISM/comparator_devices.jpg" alt="Comparator devices" style="width: 100%; height: auto;">
    <div style="text-align: center; margin-top: 6px; font-weight: bold;">Comparator devices available in the lab</div>
  </div>
</div>

| Set | Setup | Records | PM2.5 r |
|---|---|---|---|
| 1 | Breadboard vs Atmos | 5,644 | 0.78–0.92 |
| 2 | Breadboard vs GRIMM | 3,295 | 0.87 |
| 3 | Final PCB, still room | 303 | 0.95–0.97 |
| 4 | Final PCB, AC on | 419 | up to 0.999 |

- **Sets 1 and 2** ran about five days each. Temperature agreed at r = 0.96–0.99. Against the GRIMM, PM1 reached r = 0.86–0.88, while PM10 was weak (~0.36) for **every** low-cost device in the test.
- **Sets 3 and 4** ran 10–12 hours each with two final units. The two units agreed with each other at r = 0.999 for PM2.5 and PM10 and 0.996–0.997 for CO2.

<div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; margin-bottom: 24px;">
  <div style="flex: 1 1 45%; min-width: 220px;">
    <img src="assets/images/AQISM/set2_grimm_scatter.jpg" alt="PM2.5 against GRIMM" style="width: 100%; height: auto;">
    <div style="text-align: center; margin-top: 6px; font-weight: bold;">PM2.5 against the GRIMM reference (Set 2)</div>
  </div>
  <div style="flex: 1 1 45%; min-width: 220px;">
    <img src="assets/images/AQISM/set1_pm25_scatter.jpg" alt="PM2.5 against Atmos units" style="width: 100%; height: auto;">
    <div style="text-align: center; margin-top: 6px; font-weight: bold;">PM2.5 against the Atmos units (Set 1)</div>
  </div>
  <div style="flex: 1 1 45%; min-width: 220px;">
    <img src="assets/images/AQISM/set1_pm25_timeseries.jpg" alt="PM2.5 time series" style="width: 100%; height: auto;">
    <div style="text-align: center; margin-top: 6px; font-weight: bold;">PM2.5 over five days: smoke events tracked by every device (Set 1)</div>
  </div>
  <div style="flex: 1 1 45%; min-width: 220px;">
    <img src="assets/images/AQISM/final_co2_scatter.jpg" alt="CO2 against other sensors" style="width: 100%; height: auto;">
    <div style="text-align: center; margin-top: 6px; font-weight: bold;">CO2: final units against each other and Atmos</div>
  </div>
</div>

### The enclosure finding

The final campaigns compared an **open** unit with a **fully enclosed** one. PM tracking was nearly identical, but the enclosed unit ran about **3 °C warmer**, **4–5 %RH drier** and about **170 ppm lower in CO2**. This points to self-heating from the electronics and changed airflow around the SCD30, which Sensirion's documentation also warns about. It turned the project from "the sensors work" into a real product-design lesson: vent geometry, board heat and component placement matter as much as the choice of sensor.

<div style="display: flex; justify-content: center; margin-bottom: 24px;">
  <div style="max-width: 560px; width: 100%;">
    <img src="assets/images/AQISM/final_temperature_scatter.jpg" alt="Temperature comparison" style="width: 100%; height: auto;">
    <div style="text-align: center; margin-top: 6px; font-weight: bold;">Temperature: the enclosed unit reads consistently warmer than the open one</div>
  </div>
</div>

## What the results show

- **Strongest validated capabilities:** PM1/PM2.5 trend tracking, CO2 monitoring, hybrid GSM/Wi-Fi connectivity and on-device calibration.
- **Honest limits:** PM10 is the weakest PM fraction (as for every low-cost sensor in the tests). The VOC channel is an index for detecting events, not a concentration, and was not benchmarked against a VOC reference. The device is a validated low-cost monitor, not a replacement for regulatory instruments.
- **Next steps:** SCD30 temperature-offset compensation in the enclosed build, separate PMS7003 inlet and outlet paths, humidity- and temperature-aware calibration models, longer multi-season collocations, and measured battery life and upload reliability.

<div style="display: flex; justify-content: center; margin-bottom: 24px;">
  <div style="max-width: 560px; width: 100%;">
    <img src="assets/images/AQISM/example_data.jpg" alt="Example logged data" style="width: 100%; height: auto;">
    <div style="text-align: center; margin-top: 6px; font-weight: bold;">Example of the logged data (CSV)</div>
  </div>
</div>

## Acknowledgments

- PCB design, hardware, firmware, cloud dashboard, experiments and analysis: me
- Guidance: Prof. Saifi Izhar, Department of Environmental Science and Engineering, IIT (ISM) Dhanbad
