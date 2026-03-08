NEUROMIA
Cognitive Intelligence System
Version 3.1  |  Project Documentation & Hardware Integration Guide
Real-Time EEG Analysis  •  3D Brain Visualization  •  Oculomotor Tracking
 
1. Project Overview
NEUROMIA is a real-time cognitive monitoring dashboard that combines brainwave analysis (EEG), eye-tracking via webcam, and a fully anatomical 3D human brain visualization in a single-file browser application. It is designed as both a demonstration platform and a hardware-ready production system — when you connect your EEG headset, the identical data pipeline drives the 3D brain and all cognitive metrics with zero code changes.

1.1 What the System Does
•	Renders a anatomically accurate human brain with two cerebral hemispheres, cerebellum, brainstem, and dura mater using procedural geometry with real Perlin noise for gyri/sulci surface detail
•	Shows 3D eyeballs connected to the brain via glowing optic nerve tubes — visually representing the FEF→SC→Visual Cortex pathway
•	Maps 6 cortical regions (Frontal Eye Field, Supplementary Eye Field, Parietal Eye Field, Superior Colliculus, Visual Cortex, Prefrontal) with live-pulsing indicators
•	Processes 5 EEG frequency bands: Delta (0.5–4 Hz), Theta (4–8 Hz), Alpha (8–13 Hz), Beta (13–30 Hz), Gamma (30–100 Hz)
•	Derives 6 cognitive metrics: Attention, Meditation, Workload, Fatigue, Engagement, Coherence
•	Computes a Cognitive Load Index from weighted band ratios and displays it on both a ring gauge and a brain-color system
•	Runs the webcam feed with eye detection overlay and oculometric data
•	Streams a live EEG waveform chart (Chart.js) with real-time spectral analysis
•	Is pre-wired with WebSerial / WebBluetooth connection hooks ready for hardware integration

1.2 Technology Stack
Technology	Version	Purpose
Three.js	r128	3D brain rendering, optic nerves, particle effects
Chart.js	Latest CDN	Live EEG waveform + spectral bar charts
Perlin Noise	Custom JS	Realistic gyri/sulci surface displacement
WebRTC / getUserMedia	Browser API	Live webcam feed for eye tracking
WebSerial API	Browser API	USB EEG device connection (Chrome 89+)
WebBluetooth API	Browser API	BLE EEG device connection (Chrome 56+)
Font Awesome 6	6.4.0 CDN	UI icons
Google Fonts	Orbitron / Inter	Typography

2. System Architecture
2.1 File Structure
The entire application is a single self-contained HTML file (index.html). All JavaScript is embedded inline with no external dependencies beyond CDN libraries. This means it runs from any local folder, USB drive, or web server without a build step.

index.html               ← Complete application (single file)
README.md                ← This documentation

Internal JS Modules (inside index.html):
  BrainViz               ← Three.js brain + eyes + nerves
  EEGSys                 ← Spectral analysis + metrics engine
  EEGChart               ← Chart.js waveform renderer
  CamSys                 ← WebRTC camera + overlay
  noise3()               ← Perlin noise for brain surface

2.2 Brain 
