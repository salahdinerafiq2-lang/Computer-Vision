# Computer Vision

**Production-ready computer vision pipelines for real-world deployment.**

Most computer vision repositories stop at a research notebook. This project goes all the way to deployable services: real-time inference, a backend API, and analytics that businesses can actually use. It is built for teams that need reliable CV in the field, on affordable hardware.

> 🚧 **Status: active development.** Modules are being built and released progressively.

---

## Use cases

- **People counting & footfall analytics**: entries, exits, peak hours, occupancy (retail, malls, events)
- **Object detection & multi-object tracking**: people, vehicles, custom classes
- **Zone monitoring**: dwell time, heatmaps, line crossing, restricted-area alerts
- **Video analytics**: from live RTSP camera streams or recorded footage

## Architecture

```
Cameras (RTSP / video files)
        │
        ▼
Ingestion ──► Inference (detection + tracking, GPU) ──► Analytics engine
                                                          │
                                                          ▼
                                             REST API ──► Dashboard
```

## Design principles

- **Modular**: each pipeline is a reusable template that adapts to a new use case quickly
- **Edge-first**: runs on consumer GPUs, no expensive cloud required
- **Production-minded**: configuration, logging, and clean APIs from day one
- **Privacy-aware**: analytics are computed from video without storing identities

## Tech stack

- Python, PyTorch, OpenCV
- Modern object detectors and multi-object trackers
- FastAPI for the backend
- Docker for deployment

## Roadmap

- [ ] Core inference pipeline (detection + tracking)
- [ ] People counting & line-crossing module
- [ ] Zone analytics (dwell time, heatmaps)
- [ ] REST API
- [ ] Web dashboard
- [ ] Docker deployment
- [ ] Documentation & examples

## Development hardware

Developed and tested on consumer hardware (NVIDIA RTX 5060, Intel i7 13th gen) to show that serious computer vision can be deployed affordably.

## Contact

Interested in a deployment or a collaboration? Open an issue in this repository.
