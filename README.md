<h1 align="center">🚖 RideConnect</h1>

<p align="center">
  Local ride-hailing MVP with rider and driver accounts, tier-based dispatch, and persistent ride history.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-MVP-blue" />
  <img src="https://img.shields.io/badge/license-MIT-green" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen" />
</p>

---

## 📸 Screenshots

<img width="932" height="404" alt="image" src="https://github.com/user-attachments/assets/e687b52c-eb7e-43b7-a7a9-eabfb1f38cf4" />


| Rider | Driver |
|-------|--------|
| ![Rider](screenshots/rider.png) | ![Driver](screenshots/driver.png) |

## ✨ Features

- 👤 Separate **rider** and **driver** accounts with authentication
- 🎯 **Tier-based dispatch** matching riders to drivers by ride tier
- 🕘 **Persistent ride history** for both riders and drivers
- 📍 Local-area ride requests and driver assignment

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | [e.g. React] |
| Backend | [e.g. Node.js / Express] |
| Database | [e.g. MongoDB / PostgreSQL] |

## 🚀 Getting Started

```bash
# Clone
git clone https://github.com/varshithan01/Ride-Connect.git
cd Ride-Connect

# Install
[npm install]

# Run
[npm start]
```

Open `http://localhost:[3000]`.

## 🧠 How Dispatch Works

1. Rider requests a ride and selects a tier.
2. System finds available drivers in that tier.
3. Nearest/eligible driver is assigned.
4. Ride is saved to history on completion.

## 🗺️ Roadmap

- [ ] Live map tracking
- [ ] Payments integration
- [ ] Ratings and reviews
- [ ] Deployment (Vercel/Render)

## 👩‍💻 Author

**Varshitha N** · [GitHub](https://github.com/varshithan01) · [LinkedIn](https://linkedin.com/in/varshitha-n-b61304253)

## 📄 License

MIT
