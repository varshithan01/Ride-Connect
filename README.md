<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=RideConnect&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Local%20ride-hailing%20MVP&descAlignY=58&descSize=20" width="100%" />

<p align="center">
  Rider and driver accounts · Tier-based dispatch · Persistent ride history
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-MVP-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge" />
</p>

<p align="center">
  <a href="#-screenshots">Screenshots</a> •
  <a href="#-features">Features</a> •
  <a href="#-how-dispatch-works">Dispatch</a> •
  <a href="#-getting-started">Getting Started</a> •
  <a href="#-roadmap">Roadmap</a>
</p>

---

## 📸 Screenshots

<p align="center">
  <img width="900" alt="RideConnect screenshot" src="https://github.com/user-attachments/assets/e687b52c-eb7e-43b7-a7a9-eabfb1f38cf4" />
</p>

## ✨ Features

| | Feature | Description |
|---|---|---|
| 👤 | **Rider & driver accounts** | Separate accounts for riders and drivers |
| 🎯 | **Tier-based dispatch** | Ride requests are dispatched to drivers based on ride tier |
| 🕘 | **Persistent ride history** | Past rides are saved and available after logout or restart |
| 📍 | **Local ride-hailing** | Built as an MVP for local-area ride requests |

## 🧠 How Dispatch Works

```mermaid
flowchart LR
    A[🧍 Rider requests a ride] --> B[Tier selected]
    B --> C[Dispatch matches a driver by tier]
    C --> D[🚖 Driver assigned]
    D --> E[Ride completed]
    E --> F[(Saved to ride history)]
```

## 🚀 Getting Started

```bash
git clone https://github.com/varshithan01/Ride-Connect.git
cd Ride-Connect
```

## 🗺️ Roadmap

- [x] Rider and driver accounts
- [x] Tier-based dispatch
- [x] Persistent ride history
- [ ] Live map tracking
- [ ] Payments
- [ ] Ratings and reviews
- [ ] Deployment

## 👩‍💻 Author

<p>
  <b>Varshitha N</b><br/>
  <a href="https://github.com/varshithan01"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" /></a>
  <a href="https://linkedin.com/in/varshitha-n-b61304253"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
</p>

## 📄 License

Distributed under the [MIT License](LICENSE).

---

<p align="center">⭐ If you like this project, give it a star!</p>
