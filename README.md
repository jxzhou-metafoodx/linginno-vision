# Linginno Vision

## Vision

**Turn any camera into an AI camera.**

Linginno Vision is an open-source Edge AI camera platform that transforms any video source into intelligent events.

Supported video sources include:

- USB Camera
- RTSP Camera
- Video File
- ESP32 Camera (Future)
- ONVIF Camera (Future)

The platform focuses on **AI processing**, **event generation**, and **integration**, instead of camera hardware.

---

# Product Position

Linginno Vision is NOT another Bird Camera.

It is an **Open AI Camera Platform**.

Bird Feeder, Mailbox, Garden, Pet Camera are only application examples built on top of the platform.

Architecture:

Video Source

↓

Camera Manager

↓

AI Engine

↓

Event Bus

↓

Dashboard / REST API / MQTT / Plugins

---

# Design Principles

## Simple

Users should be able to start the platform within five minutes.

```bash
git clone ...
docker compose up
```

Open browser:

```
http://localhost:8080
```

Done.

No Python environment.

No CUDA configuration.

No complex setup.

---

## Modular

Every module should be replaceable.

Camera source should be replaceable.

AI model should be replaceable.

Output should be replaceable.

---

## Plugin First

Everything except the core should be implemented as plugins.

Examples:

- Home Assistant
- MQTT
- Telegram
- Webhook
- Bird Classifier
- ONVIF

---

# V0.1 Scope

The first version is NOT a complete product.

The goal is:

> Turn a USB or RTSP camera into an AI camera within five minutes.

Only implement the following features.

---

## 1. Camera Manager

Supported input:

- USB Camera
- RTSP Camera
- Video File

Design:

```python
class Camera:

    def open(self):
        ...

    def read(self):
        ...

    def close(self):
        ...
```

Every camera implementation should expose the same interface.

Future camera implementations:

- ESP32 Camera
- ONVIF Camera
- WebRTC
- SRT
- RTMP

---

## 2. AI Engine

Default engine:

YOLO11n

Supported detection:

- person
- bird
- dog
- cat

Design:

```python
class Detector:

    def detect(frame):
        ...
```

Future engines:

- TensorRT
- OpenVINO
- RKNN
- ONNX Runtime
- Coral TPU

---

## 3. Dashboard

Open browser:

```
localhost:8080
```

Dashboard should include:

- Live Video
- FPS
- CPU Usage
- Camera Status
- Detected Objects
- Latest Snapshots

No login.

No user management.

---

## 4. Event Bus

All AI results should become events.

Example:

```json
{
    "event":"object.detected",
    "class":"bird",
    "confidence":0.95,
    "timestamp":"2026-07-14T10:00:00"
}
```

Every output module listens to the Event Bus.

Future consumers:

- MQTT
- Home Assistant
- REST API
- Webhook
- Telegram

---

## 5. Snapshot

Automatically save detection snapshots.

Directory:

```
snapshots/
```

Filename example:

```
bird_20260714_100000.jpg
```

---

## 6. REST API

Required APIs:

```
GET /api/system

GET /api/events

GET /api/snapshots

GET /api/camera

POST /api/config
```

REST API should be independent of the frontend.

---

## 7. Docker

Everything should run with:

```bash
docker compose up
```

No additional configuration.

---

# Out of Scope

The following features should NOT be implemented in V0.1.

- User authentication
- Cloud platform
- Mobile App
- OTA
- AI Chat
- GPT
- Bird Species Recognition
- Multiple Cameras
- Database optimization
- Payment
- Subscription

---

# Project Structure

```
linginno-vision/

│
├── backend/
│   │
│   ├── api/
│   ├── camera/
│   ├── detector/
│   ├── events/
│   ├── snapshot/
│   ├── config/
│   ├── plugins/
│   ├── services/
│   └── app.py
│
├── frontend/
│
├── docs/
│
├── examples/
│   ├── bird-feeder/
│   ├── mailbox/
│   ├── garden/
│   └── pet/
│
├── models/
│
├── snapshots/
│
├── docker/
│
├── docker-compose.yml
│
├── README.md
│
└── LICENSE
```

---

# Architecture

```
                    Browser

                       │

                Dashboard (Vue)

                       │

                  REST API

                       │

                  Event Bus

      ┌────────┬─────────┬─────────┐

      │        │         │         │

 Snapshot    MQTT    Webhook   Plugins

                       ▲

                  AI Engine

                       ▲

                Camera Manager

                       ▲

USB │ RTSP │ Video │ ESP32 │ ONVIF
```

---

# Recommended Technology Stack

Backend

- Python 3.12
- FastAPI
- OpenCV
- Ultralytics YOLO
- Pydantic
- asyncio

Frontend

- Vue 3
- Vite
- TypeScript

Configuration

- YAML

Communication

- WebSocket
- REST API
- MQTT

Deployment

- Docker Compose

---

# Coding Style

- Python type hints everywhere.
- Use dataclass when appropriate.
- Every module should be independently testable.
- Avoid global variables.
- Keep AI engine independent from camera source.
- Follow SOLID principles.

---

# Future Roadmap

## V0.2

- ESP32 Camera
- MQTT
- Home Assistant
- Telegram
- Webhook

---

## V0.3

- Bird Species Recognition
- Local LLM Description
- AI Caption
- Statistics

---

## V1.0

Plugin System

Supported plugins:

- Bird Feeder
- Mailbox
- Garden
- Pet Camera
- Wildlife

---

# Mission

Linginno Vision aims to become the Home Assistant of AI Cameras.

Instead of building camera hardware, it provides an open platform that allows developers to transform any video source into intelligent AI events.
