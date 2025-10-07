# BiteTogether Wiki

---

## 1. Project Overview

**Project Name:** BiteTogether  

**Slogan:** *Eat. Connect. Repeat.*  

**Short Description:**  
BiteTogether is a social dining platform designed to connect users through shared food interests and personal dining experiences.  
The app simplifies restaurant discovery by leveraging users’ social circles, allowing them to explore trusted recommendations, share food moments, and plan meals together.  
Unlike traditional review platforms, BiteTogether focuses on a *social-circle-first* experience — helping users discover restaurants based on their friends’ tastes and build authentic connections through shared dining.

---

## 2. Market Research

### Similar Products and Insights

| Product | Key Features | Limitations | Insights for BiteTogether |
|----------|---------------|-------------|----------------------------|
| **Foody** | Reviews, ratings, restaurant search, delivery options | Overcrowded content, unreliable public reviews | Focus on trusted recommendations within friend circles |
| **Lozi (LoShip)** | Food reviews, delivery, user photos | Lacks strong social interaction | Add friend-based feeds and in-app interaction |
| **Zomato** | Restaurant database, menus, public ratings | Too generic, not personalized | Use AI to match users by taste and behavior |
| **Yelp** | User-generated reviews, photos, maps | Review fatigue, unverified reviewers | Prioritize social proof over crowd reviews |
| **DishDate / Eatr (Foodie Dating Apps)** | Swipe-style food discovery, social matching | Niche audiences, limited local presence | Integrate swipe UX with community and friend dynamics |

### Market Opportunity
Current food discovery platforms are impersonal, overloaded with public reviews, and lack personalization.  
BiteTogether fills this gap by combining **social networking** and **AI-driven food recommendations** to create authentic, trust-based restaurant discovery and social dining experiences.

---

## 3. Business Model Canvas

| Key Partners | Key Activities | Value Proposition | Customer Relationships | Customer Segments |
|---------------|----------------|-------------------|------------------------|-------------------|
| Google Maps API, local restaurants, payment & social login providers | App development, AI recommendation system, partnership building | Personalized, friend-based restaurant discovery | Social engagement, trusted recommendations | Young adults (18–35), urban food lovers, friend groups |
| **Key Resources** | **Channels** | **Cost Structure** | **Revenue Streams** |  |
| Development team, AI model, social infrastructure | Mobile app stores, social media | Infrastructure, cloud services, marketing, partnerships | Ads from restaurants, premium social features, group deals |  |

### Unique Value Proposition
BiteTogether adds a **social trust layer** to restaurant discovery — not just *where to eat*, but *who to eat with*.  
It merges social interaction, AI-based personalization, and gamified group decision-making.

---

## 4. MVP Features

| Feature | Description | Impact | Effort | Priority |
|----------|--------------|---------|----------|-----------|
| **Authentication & User Management** | Multi-login (Google, Facebook, Apple, phone), OTP verification, profile setup | High | Medium | High |
| **Feed Module** | Social feed of food experiences shared by friends | High | High | High |
| **Matching & Swiping** | Swipe through restaurant cards with AI-based suggestions | High | Medium | High |
| **Favorites** | Save liked restaurants and view overlap with friends | Medium | Low | Medium |
| **Messaging** | Chat 1-1 or in groups, plan meals together | High | High | High |
| **Swipe Battle** | Group voting via swipes to decide where to eat | Very High | High | High |
| **Place Details** | Show restaurant info, reviews from friends, map | Medium | Medium | Medium |
| **Map Search** | Explore nearby places and friends’ check-ins | Medium | Medium | Medium |

### Impact–Effort Matrix Summary

- **High Impact, Low/Medium Effort:** Authentication, Swipe Feature, Favorites → *MVP Core*  
- **High Impact, High Effort:** Feed, Messaging, Swipe Battle → *MVP Extended*  
- **Low Impact, Medium Effort:** Map Search, Place Details → *Future Iteration*

### MVP Scope
**Release 1 includes:** Authentication, Feed, Swipe Matching, Messaging, Favorites, and Swipe Battle.

---

## 5. User Flows

### User Flow 1 – Restaurant Discovery (Swipe Feature)

1. User opens app → lands on “Swipe” screen.  
2. Restaurants are shown as cards (photo, name, distance, average rating).  
3. User swipes right (like) or left (pass).  
4. When two friends “like” the same restaurant → system suggests “Eat Together.”  
5. The restaurant is automatically added to “Favorites.”

**Goal:** Simplify restaurant discovery using intuitive swipe gestures and AI personalization.

---

### User Flow 2 – Group Decision (Swipe Battle)

1. A user starts a group chat and initiates a “Swipe Battle.”  
2. Each participant sets filters (cuisine, distance, price range).  
3. System generates a shortlist of restaurants.  
4. All participants swipe simultaneously within a limited time.  
5. The system aggregates swipes → top liked restaurants are shown in chat.  
6. Group confirms one and schedules a meetup.

**Goal:** Reduce time spent debating restaurant choices in group chats.

---

### Optional Diagrams (for Wiki Upload)
- **Business Model Canvas Diagram**
- **Impact–Effort Matrix**
- **User Flow Diagrams (Swipe + Swipe Battle)**

These can be added as images using Markdown syntax once created:  
`![Diagram Title](image-link.png)`
