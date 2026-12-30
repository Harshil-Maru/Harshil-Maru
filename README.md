<a href="https://harshil-maru.github.io/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <img src="./assets/hero-light.svg" width="100%" alt="Perception and estimation software for the real world. Drawing: a scan line turns a scene of a crowd, a satellite and a hand sign into what the software sees, with tracked people, density by zone, a recognised sign and orbit uncertainty.">
  </picture>
</a>

<p>
<a href="https://harshil-maru.github.io/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-portfolio-dark.svg"><img src="./assets/btn-portfolio-light.svg" height="46" alt="Portfolio"></picture></a>&nbsp;
<a href="https://harshil-maru.github.io/resume/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-resume-dark.svg"><img src="./assets/btn-resume-light.svg" height="46" alt="Résumé"></picture></a>&nbsp;
<a href="https://www.linkedin.com/in/harshil-maru/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-linkedin-dark.svg"><img src="./assets/btn-linkedin-light.svg" height="46" alt="LinkedIn"></picture></a>&nbsp;
<a href="mailto:maruharshil82@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-email-dark.svg"><img src="./assets/btn-email-light.svg" height="46" alt="Email"></picture></a>&nbsp;
</p>

I am a computer engineering student at GTU School of Engineering and Technology, Ahmedabad (batch of 2028). I build software for drones, satellites, crowded venues and a Raspberry Pi that reads hand signs.

## Projects

Each sheet opens the full case study, with what I built, what I measured and what failed. The drawings are illustrative.

<a href="https://harshil-maru.github.io/work/orion/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/orion-dark.svg">
    <img src="./assets/orion-light.svg" width="100%" alt="OR-02 ORION, solo project. Collision-avoidance pipeline for satellites. Drawing: two satellites on crossing orbits meet at a marked closest approach.">
  </picture>
</a>

A research pipeline that takes public orbit data, finds close approaches, computes collision probability and proposes manoeuvres. It cannot execute one without human approval. The repository is private.<br>[Case study](https://harshil-maru.github.io/work/orion/)

<a href="https://harshil-maru.github.io/work/argus/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/argus-dark.svg">
    <img src="./assets/argus-light.svg" width="100%" alt="AR-03 ARGUS, solo project. Satellite catalogue fusion, clustering and anomaly flags. Drawing: satellites grouped by orbit, with one flagged as it leaves its group.">
  </picture>
</a>

Combines four public catalogues and keeps the source of every field. It sorts 19,866 satellites into 49 orbit groups and flags the ones that stop matching their group. The repository is private.<br>[Case study](https://harshil-maru.github.io/work/argus/)

<a href="https://harshil-maru.github.io/work/sign-language/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/sign-dark.svg">
    <img src="./assets/sign-light.svg" width="100%" alt="SL-04 Sign-to-speech device, team project. Six hand signs, spoken in three languages by a Raspberry Pi. Drawing: a hand sign becomes a sound wave in English, Hindi or Gujarati.">
  </picture>
</a>

I wrote the recognition software. A camera reads six static signs with YOLOv8n and the device speaks the phrase. It was selected for an SSIP 2.0 grant.<br>[Case study](https://harshil-maru.github.io/work/sign-language/) · [Code](https://github.com/Harshil-Maru/Sign-Language)

<a href="https://harshil-maru.github.io/work/crowd-twin/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/crowd-dark.svg">
    <img src="./assets/crowd-light.svg" width="100%" alt="CT-05 Crowd digital twin, team project. Forecasts crowd density and tests a fix before using it. Drawing: people move from gates through a concourse that fills up over 30 minutes.">
  </picture>
</a>

Tracks people from video, forecasts density by zone and simulates changes such as metering a gate. On synthetic data, the 5 minute forecast is 29% better than assuming no change. The 30 minute forecast is worse, and the repository says so.<br>[Case study](https://harshil-maru.github.io/work/crowd-twin/) · [Code](https://github.com/Harshil-Maru/crowd-digital-twin)

## Parts list

| Item | Parts |
| :-- | :-- |
| **Vision and ML** | PyTorch, YOLO, OpenCV, scikit-learn, HDBSCAN |
| **Robotics and edge** | Raspberry Pi 5, ROS 2, PX4, camera and ultrasonic sensing |
| **Orbits and estimation** | NumPy, SciPy, SGP4, Skyfield |
| **Backend and testing** | FastAPI, SQLAlchemy, SQLite, pytest |
| **Languages** | Python, JavaScript, TypeScript |

## Recognition

| Date | Recognition |
| :-- | :-- |
| Dec 2026 | **Level 2 proof of concept**, Robofest Gujarat 6.0, GUJCOST (team) |
| Dec 2026 | **Finalist**, NeuraViz AI Challenge 2026-27 |
| Sep 2026 | **Registered design**, underwater inspection robot, Indian Patent Office (co-proprietor) |
| Mar 2026 | **SSIP 2.0 grant**, GTU SSIP Cell, for the sign-to-speech device (team) |
