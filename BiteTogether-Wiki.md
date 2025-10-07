# BiteTogether Wiki

---

## 1. Project Overview

**Project Name:** BiteTogether  

**Slogan:** *I eat. You eat. We eat*  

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
| Google Maps API, local restaurants, payment & social login providers, food reviewers | App development, AI recommendation system, collecting and analyzing user responses | Personalized, friend-based restaurant discovery | Social engagement, trusted recommendations | Young adults (18–35), urban food lovers, friend groups |
| **Key Resources** | **Channels** | **Cost Structure** | **Revenue Streams** |  |
| Development team, AI model, social infrastructure | Mobile app stores, social media | Infrastructure, cloud services, marketing, partnerships | Ads from restaurants, premium social features, group deals |  |

### Unique Value Proposition
BiteTogether adds a **social trust layer** to restaurant discovery — not just *where to eat*, but *who to eat with*.  
It merges social interaction, AI-based personalization, and gamified group decision-making.

---

## 4. MVP Features

| Feature | Description | Impact | Effort | Priority |
|----------|--------------|---------|----------|-----------|
| **Authentication & User Management** | Profile setup | High | Medium | High |
| **Feed Module** | Social feed of food experiences shared by friends | High | High | High |
| **Messaging Module** | Chat 1-1 or in groups, plan meals together | High | High | High |

---

### Impact–Effort Matrix Summary

#### **High Impact / Low–Medium Effort → MVP Core**
- **Authentication & User Management:** Essential for access control, user identity, and personalized experience. Without it, no data or social features can function.  

#### **High Impact / High Effort → MVP Extended**
- **Feed Module:** Defines the social layer. Drives engagement through friend-based content and trust-driven discovery. Complex to implement due to dynamic feeds and media handling.  
- **Messaging:** Critical for coordination and community building. Enables social interaction and lays the foundation for group features like Swipe Battle.

---

### MVP Scope

**Release 1 Includes:**  
- Authentication & User Management  
- Feed Module  
- Messaging Module

These two features collectively form the minimum viable experience:  
They allow users to **log in, discover food social media, engage socially, communicate, and decide where to eat together** — fully representing BiteTogether’s core value proposition.


---

## 5. User Flows

### User Flow 1 – Feed Interaction (Feed Module)

1. User logs in and lands on the **Feed** screen.  
2. Feed displays food posts shared by friends (photos, captions, tagged restaurants).  
3. User can **like**, **comment**, or **share** a post.  
4. New posts from friends automatically update in the feed in real time.

**Goal:** Create an engaging and trusted social space where users share food experiences within their friend circle.

---

### User Flow 2 – Chat & Group Planning (Chat Module)

1. User opens the **Messages** tab to view one-on-one and group chats.  
2. From a chat, the user can send text.  
3. A user can create a **Group Chat** to plan meals with multiple friends.
4. Once the group agrees on a restaurant, users can schedule a time and location directly in chat.  
5. Notifications are sent to all group members for confirmation.

**Goal:** Enable seamless communication and collaborative meal planning through integrated messaging and shared restaurant interactions.


---

### Optional Diagrams (for Wiki Upload)
- **Business Model Canvas Diagram**
- **Impact–Effort Matrix**

These can be added as images using Markdown syntax once created:  
`![Diagram Title](image-link.png)`
