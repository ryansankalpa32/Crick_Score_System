# 🏏 Sri Lankan Grassroots Cricket App 

[cite_start]*(Project Name Suggestions: PapareScores, LankaCric Hub, AdooCric, CreaseLanka)* [cite: 282, 284, 287, 288, 292]

## 📖 Project Overview
[cite_start]A digital network and scoring platform designed specifically for grassroots and amateur cricket in Sri Lanka[cite: 2, 17]. [cite_start]This platform replaces the traditional scorebook, bringing international-level live scoring, statistical tracking, and community building to local street, club, corporate, and school cricket matches[cite: 3].

## 💻 Tech Stack
* **Frontend (Mobile):** React Native (Cross-platform iOS & Android)
* **Backend (API & Logic):** Java / Spring Boot
* **Real-time Communication:** Spring WebSockets (for live score broadcasting)

## ✨ Core Platform Features
* [cite_start]**Live Scoring:** Allows local scorers to digitally log ball-by-ball updates that can be followed live from mobile devices[cite: 51].
* [cite_start]**Tournament Management:** Enables organizers to schedule matches, manage points tables, and automatically track team standings[cite: 52].
* [cite_start]**Player Profiles:** Provides individual players with a dedicated digital resume tracking statistics like runs, wickets, strike rates, and economy rates over time[cite: 53].
* [cite_start]**Community Building:** Helps players and organizers locate nearby local teams, available grounds, umpires, and professional scorers[cite: 54].

## 🇱🇰 Sri Lanka-Specific Innovations
* [cite_start]**Softball Cricket Mode:** A custom rules engine toggle tailored to the unique regulations of tennis ball/softball cricket (e.g., maximum 5 overs, specific field restrictions, or bowling action constraints)[cite: 58].
* [cite_start]**"Big Match" & Alumni Hub:** Features school tagging capabilities, "Alumni Leaderboards," and specialized tournament brackets dedicated entirely to school old boys' clubs[cite: 59].
* [cite_start]**Multi-Lingual & Slang Support:** An interface that switches seamlessly between English, Sinhala, and Tamil[cite: 60]. [cite_start]Includes automated text-to-speech commentary that uses local Sri Lankan cricket slang (such as "Adoo", "Kollo", and "Niyamai")[cite: 61].
* [cite_start]**Local Payment Gateways:** Financial transactions utilizing FriMi or local Internet Payment Gateways (IPG) like Commercial Bank and Sampath[cite: 64]. [cite_start]Also supports Dialog eZ Cash, Mobitel mCash, and direct carrier billing[cite: 62, 63].
* [cite_start]**"Monsoon-Proof" Tools:** Digital calculation tools handling both standard Duckworth-Lewis-Stern (DLS) and local rain rule variations[cite: 66]. [cite_start]Integration of a weather API to alert teams regarding the high probability of rain[cite: 65].
* [cite_start]**Hyper-Local Marketplace & Talent Scout:** A gig-economy marketplace platform built for hiring verified local umpires, coaches, and scorers[cite: 68]. [cite_start]Also includes a "Talent Dashboard" highlighting top-performing grassroots and rural players[cite: 70].
* [cite_start]**Fan Virality & Culture:** Instant generation of shareable, pre-formatted graphics for scorecards directly to WhatsApp[cite: 71]. [cite_start]Features an interactive "Papare" soundboard allowing digital fans to play horn or cheering sounds to celebrate boundaries and wickets[cite: 72].

---

## 👥 Team Distribution & Architecture (Full-Stack Vertical Slices)
[cite_start]The project is built using a vertical slice architecture[cite: 98]. [cite_start]Each of the 4 team members acts as a full-stack developer (React Native + Spring Boot) for complete ownership of their modules[cite: 98]:

### 🧑‍💻 Member 1: Live Scoring & Match Engine
[cite_start]**Theme:** The core gaming mechanics and match heartbeat[cite: 185].
* [cite_start]**React Native Frontend:** Mobile-optimized, ultra-fast clicker interface for ball-by-ball logging and interrupted match DLS calculators[cite: 186, 190].
* [cite_start]**Spring Boot Backend:** Real-time state management server (WebSockets) for broadcasting scores, and a rule-validation microservice for custom softball regulations[cite: 187, 189].

### 🧑‍💻 Member 2: Tournaments, Profiles & Talent Ecosystem
[cite_start]**Theme:** Data architecture, user progression, and structural hierarchies[cite: 192].
* [cite_start]**React Native Frontend:** Interactive dashboards for organizers, beautiful player profile cards, and school alumni/talent scout filter interfaces[cite: 194, 196].
* [cite_start]**Spring Boot Backend:** Automated league scheduler algorithms, deep historical stat aggregation pipelines, and cron-job scoring systems for ranking top district performers[cite: 195, 197].

### 🧑‍💻 Member 3: Integrations, Logistics & E-Commerce
[cite_start]**Theme:** Commercial monetization, external data pipelines, and physical-world utility[cite: 202].
* [cite_start]**React Native Frontend:** Seamless checkout screens, indoor net availability calendars with weather banners, and a marketplace listing directory[cite: 203, 205].
* [cite_start]**Spring Boot Backend:** Secure processing webhooks for local payment gateways, booking reservation engines with double-booking prevention, and weather API cron-jobs[cite: 204, 206].

### 🧑‍💻 Member 4: Localization, Virality & Fan Engagement
[cite_start]**Theme:** Growth loop, accessibility, and cultural connection[cite: 209].
* [cite_start]**React Native Frontend:** Trilingual UI, tap-to-share WhatsApp buttons, and interactive live match views with crowd reaction tap triggers (Papare band horns)[cite: 211, 213].
* [cite_start]**Spring Boot Backend:** i18n localization mapping, automated image rendering scripts for match summaries, and socket infrastructure for a live crowd excitement index[cite: 212, 214].

---

## 🚀 Getting Started

### Prerequisites
* Node.js & npm (for React Native)
* Java 17+ & Maven/Gradle (for Spring Boot)
* React Native CLI or Expo
* MySQL / PostgreSQL (Database)

### Running the Backend (Spring Boot)
1. Navigate to the `/backend` directory.
2. Configure your database credentials in `src/main/resources/application.yml`.
3. Run the application:
   ```bash
   ./mvnw spring-boot:run
