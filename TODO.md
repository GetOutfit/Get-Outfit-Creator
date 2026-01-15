# TODO — Get Outfit Creator

MVP for RevenueCat Shipyard: Creator Contest  
**Deadline:** February 12, 2026 @ 11:45pm EST

---

## Phase 1: Project Setup (Week 1)

### iOS App Setup
- [ ] Configure bundle ID: `app.getoutfit.creator`
- [ ] Set up Firebase project and add `GoogleService-Info.plist`
- [ ] Integrate RevenueCat SDK
- [ ] Configure app icons and launch screen
- [ ] Set up basic navigation structure (TabView or NavigationStack)

### Backend Setup (in `../backend`)
- [ ] Add `AIStylist` model to Prisma schema:
  ```prisma
  model AIStylist {
    id          Int      @id @default(autoincrement())
    createdAt   DateTime @default(now())
    updatedAt   DateTime @updatedAt
    
    creator     Profile  @relation(fields: [creatorId], references: [id])
    creatorId   Int
    
    name        String
    description String?
    avatarUrl   String?
    personality String?  // Coaching style/tone
    brands      String[] // Preferred brands
    styles      String[] // Style keywords
    isPublic    Boolean  @default(true)
    isPremium   Boolean  @default(false)
  }
  ```
- [ ] Add GraphQL mutations: `createAIStylist`, `updateAIStylist`, `deleteAIStylist`
- [ ] Add GraphQL queries: `aiStylists`, `aiStylist(id)`, `myAIStylists`
- [ ] Add stylist-specific chat prompt template

---

## Phase 2: Core Features (Week 2)

### Browse AI Stylists
- [ ] Create `BrowseView` — grid/list of available AI Stylists
- [ ] Implement `AIStylistCard` component (avatar, name, creator, description)
- [ ] Add search/filter functionality
- [ ] Implement pull-to-refresh
- [ ] Add loading states and empty state

### Create AI Stylist (Creator Flow)
- [ ] Create `CreateStylistView` — multi-step form
- [ ] Step 1: Basic info (name, description, avatar)
- [ ] Step 2: Style preferences (brands, styles, personality)
- [ ] Step 3: Preview and publish
- [ ] Implement image picker for avatar
- [ ] Add validation and error handling

### Backend: Stylist Prompts
- [ ] Create `stylist-creator-system.md` prompt in `/prompts/`
- [ ] Add variables: `${STYLIST_NAME}`, `${PERSONALITY}`, `${BRANDS}`, `${STYLES}`
- [ ] Upload to Langfuse with `production` label

---

## Phase 3: Chat & Personalization (Week 3)

### Chat Interface
- [ ] Create `ChatView` — minimal chat UI
- [ ] Implement message bubbles (user/assistant)
- [ ] Add text input with send button
- [ ] Integrate with backend chat endpoint
- [ ] Pass stylist context to AI
- [ ] Add typing indicator
- [ ] Implement chat history persistence

### Personal Context (User Preferences)
- [ ] Create `PreferencesView` — user style profile
- [ ] Collect: gender, favorite brands, style keywords, budget
- [ ] Store in user profile via `updateProfile` mutation
- [ ] Pass user context to chat for personalized responses

### Backend: Chat Integration
- [ ] Extend `ChatModule` to accept `stylistId` parameter
- [ ] Merge stylist prompt with user context
- [ ] Add `chatWithStylist(stylistId, message)` mutation

---

## Phase 4: Monetization & Sharing (Week 4)

### RevenueCat Integration
- [ ] Configure products in App Store Connect
- [ ] Set up RevenueCat dashboard with offerings
- [ ] Implement paywall for premium stylists
- [ ] Add subscription status check
- [ ] Handle restore purchases
- [ ] Test sandbox purchases

### Share AI Stylist
- [ ] Generate shareable deep links
- [ ] Implement `ShareSheet` with stylist preview
- [ ] Add "Share" button to stylist profile
- [ ] Handle incoming deep links

### Backend: Premium Stylists
- [ ] Add `isPremium` flag to `AIStylist` model
- [ ] Validate subscription status before chat with premium stylist
- [ ] Add `premiumStylists` query

---

## Phase 5: Polish & Submission (Final Days)

### UI/UX Polish
- [ ] Refine animations and transitions
- [ ] Add haptic feedback
- [ ] Implement dark mode support
- [ ] Accessibility audit (VoiceOver, Dynamic Type)
- [ ] Test on multiple device sizes

### Testing
- [ ] Unit tests for core logic
- [ ] UI tests for critical flows
- [ ] Test RevenueCat integration in sandbox
- [ ] Beta testing via TestFlight

### Submission Materials
- [ ] Record demo video (2-3 min)
- [ ] Write proposal document (1-2 pages)
- [ ] Prepare technical documentation
- [ ] Update developer bio
- [ ] Submit to TestFlight for review
- [ ] Submit on Devpost before deadline

---

## Backend Changes Summary

All backend changes should be made in `../backend`:

| Change | File(s) | Priority |
|--------|---------|----------|
| Add `AIStylist` model | `prisma/schema.prisma` | High |
| Create migration | `prisma/migrations/` | High |
| Add CRUD resolvers | `src/app/ai-stylist/` | High |
| Add chat integration | `src/app/chat/` | High |
| Add creator prompt | `prompts/stylist-creator-system.md` | Medium |
| Premium validation | `src/app/ai-stylist/` | Medium |

---

## Judging Criteria Alignment

| Criteria | Weight | How We Address It |
|----------|--------|-------------------|
| Audience Fit | 30% | Creators can build AI coaches (stylists) for their followers |
| User Experience | 25% | Clean, minimal SwiftUI interface |
| Monetization | 20% | RevenueCat subscriptions for premium stylists |
| Innovation | 15% | AI Stylists with creator personality + user context |
| Technical Quality | 10% | Shared backend, clean architecture |

---

## Notes

- Keep UI minimal per Simon's brief
- Focus on "browse, create, share, chat" core loop
- Leverage existing backend infrastructure where possible
- Test RevenueCat early to avoid App Store delays
