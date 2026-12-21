---
title: "VFRAME releases DFACE web application for private automatic face redaction"
slug: "vframe-releases-dface-web-application-for-private-automatic-face-redaction"
description: "VFRAME.io has released DFACE.app, a web application designed to perform private, automatic face redaction directly within a web browser. The tool utilizes the YOLOv5 object detection architecture and..."
date: 2026-12-21T12:07:42+05:30
tags: [DFACE, ComputerVision, Privacy, YOLOv5, WebDevelopment]
categories: ["AI", "Computer Vision", "Privacy Technology", "Web Development"]
image: "https://avatars.githubusercontent.com/u/43744512?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# VFRAME releases DFACE web application for private automatic face redaction

VFRAME.io has released DFACE.app, a web application designed to perform private, automatic face redaction directly within a web browser. The tool utilizes the YOLOv5 object detection architecture and Tensorflow.js to secure biometric data.

## 🧩 How it works

DFACE relies on the YOLOv5 computer vision architecture, originally developed by Glenn Jocher and based on Joseph Redmon’s original YOLO. The application processes models placed in `public/assets/models/`, where it looks for a `model.json` file. Users can manage these models via a YAML-based configuration, which can be rebuilt using the command `yarn modelzoo`.

## ⚙️ Key details

To set up the development environment, users must follow these technical requirements:

* Node.js version 14.17.1 (managed via nvm)
* Yarn package manager
* Next.js (telemetry can be disabled via `npx next telemetry disable`)

Deployment is supported by building the static site to the `out/` directory. The application also features customizable emoji, which can be managed in `components/common/Emoji.js` and grouped according to options defined in `constants/index.js`.

## 💡 Why it matters

Development of DFACE was supported by the NLnet Foundation and the Next Generation Internet (NGI0) program between 2019 and 2021. Funding was provided through the NGI0 Privacy Enhancing Technologies Fund, which is supported by the European Commission’s Next Generation Internet program.

## ⚖️ Licensing

| Software | License |
| :--- | :--- |
| DFACE | MIT |
| Next.js | MIT |
| Tensorflow.js | Apache 2.0 |

#DFACE #ComputerVision #Privacy #YOLOv5 #WebDevelopment

---

*Source: [vframeio/dface](https://github.com/vframeio/dface)*
