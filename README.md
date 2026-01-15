# Get Outfit Creator

iOS app for creators to build, customize, and share AI Stylists with their audience.

Built for [RevenueCat Shipyard: Creator Contest](https://revenuecat-shipyard-2026.devpost.com/) — Simon's "Minimalist AI coaching in your pocket" brief.

---

## Concept

Get Outfit Creator lets influencers and content creators build personalized AI Stylists that their followers can chat with for fashion advice. Each AI Stylist can be customized with the creator's style preferences, brand partnerships, and personality.

**Target Brief:** Simon (Better Creating)
> "Create a clean, minimal mobile app where users can browse, create, and share AI coaches, add personal context/values, and start chatting immediately."

---

## Features (MVP)

- **Browse AI Stylists** — Discover stylists created by fashion influencers
- **Create AI Stylist** — Creators define style persona, favorite brands, and coaching approach
- **Share AI Stylist** — Generate shareable links for social media
- **Chat Interface** — Clean, minimal chat with AI Stylist
- **Personal Context** — Users add their preferences for personalized advice
- **Monetization** — Premium stylists via RevenueCat subscriptions

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Platform | iOS 17+ (SwiftUI) |
| Backend | [GetOutfit Backend](../backend) (shared GraphQL API) |
| AI | GetOutfit AI endpoint via backend |
| Monetization | RevenueCat SDK |
| Auth | Firebase Authentication |

---

## Backend

This app uses the **same backend** as [Get Outfit App](../Get-Outfit-App):
- GraphQL API: `https://back.us.getoutfit.net/graphql`
- See [backend README](../backend/README.md) for API documentation

Backend changes required for this app are tracked in [TODO.md](./TODO.md).

---

## Project Structure

```
GetOutfitCreator/
├── GetOutfitCreator.xcodeproj
├── GetOutfitCreator/
│   ├── App/                    # App entry point
│   ├── Views/                  # SwiftUI views
│   │   ├── Browse/             # Stylist discovery
│   │   ├── Create/             # Stylist creation
│   │   ├── Chat/               # Chat interface
│   │   └── Profile/            # User profile
│   ├── Models/                 # Data models
│   ├── Services/               # API, Auth, RevenueCat
│   └── Resources/              # Assets, Localization
├── README.md
└── TODO.md
```

---

## Requirements

- Xcode 15+
- iOS 17.0+
- RevenueCat account
- Firebase project

---

## Setup

1. Clone the repository
2. Open `GetOutfitCreator.xcodeproj` in Xcode
3. Add configuration files:
   - `GoogleService-Info.plist` (Firebase)
   - Configure RevenueCat API key
4. Build and run

---

## Hackathon Submission

**Contest:** RevenueCat Shipyard: Creator Contest  
**Brief:** Simon (Better Creating) — AI coaching app  
**Deadline:** February 12, 2026 @ 11:45pm EST

### Submission Checklist

- [ ] TestFlight link
- [ ] Demo video (2-3 min)
- [ ] Written proposal (1-2 pages)
- [ ] Technical documentation
- [ ] Developer bio

---

## Related Projects

- [Get Outfit App](../Get-Outfit-App) — Consumer iOS app
- [Backend](../backend) — Shared NestJS GraphQL backend

---

## License

This repository is intended for hackathon submission and is not licensed for public distribution.
