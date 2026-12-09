# Mr. DP – Bilingual Voice Assistant (ESP32-S3)

A low-cost voice assistant that listens, thinks and speaks in **English and Hindi**. An **ESP32-S3** with a digital microphone, an I2S amplifier and a small speaker streams speech over WiFi to a voice server on a laptop. The server converts speech to text, generates an answer with a **locally hosted LLM** or an **online LLM** (selectable), and sends the spoken reply back to the device.

> **Note:** This repository is a project showcase (documentation, diagrams, photos and videos). The source code is kept in a private repository and is available on request.

---

## Demo

See the [`media/`](media/) folder for photos and videos of the working device.

<!-- After adding your files, uncomment and fix the names:
![Assembled device](media/photos/01_assembled_device.jpg)
-->

---

## Features

- **Bilingual:** English and Hindi, detected automatically
- **Two selectable AI modes:** local LLM (offline, private) or online LLM (stronger answers, live web information)
- **Live information:** optional weather, news and facts through web search
- **Optional wake name** "Mr. DP": the assistant also answers without it
- **Short-term memory** for follow-up questions
- **Two network modes:** WiFi and cellular (mobile hotspot)
- **Easy WiFi setup** through a temporary setup page, saved for later boots
- **Over-the-air (OTA) firmware updates**
- **Status LED:** slow blink = waiting, solid = listening, fast blink = speaking
- **Microphone paused during playback**, so it never hears itself
- **Low cost:** roughly ₹1,000 for the hardware, assembled and soldered on a dot PCB

---

## System overview

![System block diagram](docs/images/01_system_block_diagram.png)

The **voice device** (ESP32-S3) handles sound input and output. The **voice server** (laptop or PC) does the heavy work: speech recognition, answer generation and text-to-speech.

### How one conversation works

![Conversation flowchart](docs/images/04_conversation_flowchart.png)

---

## Hardware

| Part | Purpose |
|---|---|
| ESP32-S3 dev board (16 MB flash, 8 MB PSRAM) | Controller: audio, WiFi, LED |
| INMP441 microphone | Digital I2S MEMS microphone |
| MAX98357A amplifier | I2S Class-D amplifier |
| 40 mm, 8 Ω, 0.5 W speaker | Plays the reply |
| Dot PCB | All parts soldered for a permanent assembly |

### Connections

| INMP441 | ESP32-S3 |
|---|---|
| SCK (BCLK) | GPIO 14 |
| WS (LRCL) | GPIO 21 |
| SD (DOUT) | GPIO 13 |
| VDD / GND / L/R | 3.3 V / GND / GND |

| MAX98357A | ESP32-S3 |
|---|---|
| BCLK | GPIO 4 |
| LRC | GPIO 5 |
| DIN | GPIO 6 |
| VIN / GND / SD | 5 V / GND / 3.3 V |
| GAIN | not connected (9 dB default) |

Status LED: on-board LED on GPIO 41.

![Circuit connections](docs/images/02_circuit_connections.png)

---

## Local LLM vs online LLM

![Local vs online LLM](docs/images/03_local_vs_online_llm.png)

| | Local LLM (offline) | Online LLM (cloud) |
|---|---|---|
| Runs on | The laptop itself | A remote server via API |
| Internet | Not needed (live search off) | Needed |
| Privacy | Questions stay on the laptop | Question text is sent to the provider |
| Answer quality | Good for simple questions | Stronger reasoning, better Hindi |
| Live information | Not available offline | Optional web search |
| Cost | Free | Free tiers available |

Only the question **text** is sent to an online service. The recorded voice never leaves the laptop.

---

## Tech stack

**Firmware:** ESP32-S3 · ESP-IDF · I2S audio · WebSocket client · Opus codec · ESP-SR (VAD) · SoftAP provisioning · NVS · OTA

**Server:** Python · Faster-Whisper (speech-to-text) · Ollama (local LLM) · Groq API (online LLM) · web search · neural TTS

---

## Documentation

Full project report (design, working, limitations, future scope): [`docs/Project_Report.pdf`](docs/Project_Report.pdf)

## Limitations and future scope

- A laptop or PC must run the voice server.
- Detect the name "Mr. DP" on the device itself, so audio is sent only when the assistant is called.
- Add more languages, a custom PCB and an enclosure.

---

## Source code

The source code is private. For a code walkthrough or access, contact: **devpatel.dnb@gmail.com**

## Author

**Dev Patel** · ECE student, embedded systems and IoT · [LinkedIn](https://www.linkedin.com/in/devpatel-embedded/) · [GitHub](https://github.com/devx9)
