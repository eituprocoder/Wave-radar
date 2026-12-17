EITU Wave Radar

Real-Time Acoustic Detection & Audio Radar

EITU Wave Radar is an experimental acoustic analysis application built with HTML, CSS and JavaScript. It uses a device's microphone to analyze environmental sounds in real time and visualize acoustic activity through a futuristic green radar interface.

Features

- Real-time microphone input.
- Audio analysis using Web Audio API.
- FFT frequency analysis.
- Acoustic activity detection.
- Adjustable microphone sensitivity.
- Environmental noise calibration.
- Low, mid and high frequency analysis.
- Circular radar visualization.
- Sound activity history.
- CSV data export.
- Experimental stereo channel comparison.
- Directional sound estimation when independent audio channels are available.

Experimental Direction Detection

EITU Wave Radar includes an experimental system that compares stereo audio channels to estimate the possible direction of incoming sounds.

Important: Direction estimation depends on the microphone hardware and Android audio configuration. If the device provides mono audio, accurate directional detection is unavailable.

Technologies

- HTML5
- CSS3
- JavaScript
- Web Audio API
- FFT Audio Analysis
- MediaDevices API

Installation

1. Download "EITU_Wave_Radar.html".
2. Upload it to your GitHub repository.
3. Enable GitHub Pages.
4. Open the published HTTPS website.
5. Grant microphone permission.

Android Compatibility

Designed for modern Android devices with microphone access.

The application can be packaged into an APK using an Android WebView wrapper.

The Android application must request the "RECORD_AUDIO" permission and allow microphone access through WebView.

Privacy

- Audio is processed locally.
- No audio recordings are uploaded.
- Microphone access requires user permission.
- The application does not identify people.

Limitations

EITU Wave Radar analyzes acoustic activity; it is not a professional radar or an object-tracking system.

A single microphone cannot reliably determine sound direction. Stereo channel comparison is experimental and does not guarantee accurate localization.

It cannot reliably measure the physical distance of sound sources.

Project

EITU Wave Radar
Created by "Eituprocoder" (https://github.com/eituprocoder).

An experimental project exploring acoustic sensing, audio analysis and interactive visualization.

---

Built with curiosity, programming and technology.

Eituprocoder © 2026
