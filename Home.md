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

| Product | Key Features | Limitations | Insights for **BiteTogether** |
|----------|---------------|-------------|--------------------------------|
| **Instagram** | Visual sharing, reels, stories, DMs | Not food-focused, lacks restaurant discovery | Combine visual appeal and friend-based interactions for a trustworthy food social feed |
| **Grab** | Food delivery, restaurant search, promotions, user ratings | Transaction-focused, lacks social engagement or friend connections | Add **social and community layers** to make food discovery more engaging and trust-based |
| **Locket** | Real-time photo sharing with close friends | Limited functionality, personal-use only | Apply the “close friends feed” model to create intimate, authentic food-sharing experiences |
| **Tinder** | Swipe-based matching, mutual interest | Not food-related, focuses on dating | Reuse **swipe mechanics** for restaurant discovery and taste-based matching between users |
| **Google Maps** | Rich restaurant data, maps, public reviews | No social or community layer | Leverage map data while adding social connections and AI-driven curation |

---

### Market Opportunity

Current platforms fail to merge **authentic social connection** with **personalized food discovery**:

- **Instagram / Grab**: Highly functional but **lack social trust and personalization**.  
- **Locket**: Encourages intimacy but **lacks broader functionality**.  
- **Tinder**: Great engagement through swipe UX, yet **limited to dating context**.  

**BiteTogether** combines the best aspects of these apps to create a **social dining ecosystem**, focusing on:
- **Friend-based food discovery** rather than public reviews.  
- **AI-driven recommendations and swipe UX** for quick, fun, and tailored exploration.  
- **Social dining experiences** — connecting people to eat together, not just review or order food.  

**Opportunity Highlight:**  
BiteTogether bridges the gap between **social networking** and **food discovery**, turning “where to eat” into a shared, engaging experience among friends and like-minded food lovers.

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

### Feature Prioritization (Impact–Effort Matrix)

| Feature | Description | Impact | Effort | Priority |
|----------|--------------|---------|----------|-----------|
| **Authentication & User Management** | Enable sign-up, login, and personal profiles with food preferences | High | Medium | High |
| **Feed Module** | Social feed for sharing food posts, reviews, and photos among friends | High | High | High |
| **Messaging Module** | 1–1 and group chat for planning meals and sharing restaurant ideas | High | High | High |

---

### Explanation: Why These Features Are Chosen for MVP

#### **1. Authentication & User Management → MVP Core**
- Fundamental for identifying users, storing preferences, and personalizing the experience.  
- Required to enable all other modules that rely on user data and social connections.  
- **High impact**, as it’s the foundation of all user interactions, with **medium effort** to implement.

#### **2. Feed Module → Core Social Experience**
- Represents BiteTogether’s **key differentiator** — a social food discovery feed focused on friends, not public reviews.  
- Drives user engagement, retention, and authenticity by letting people share real dining moments.  
- **High impact**, but **high effort** due to real-time content and media handling.

#### **3. Messaging Module → Social Coordination**
- Enables communication and group coordination — the heart of BiteTogether’s “eat together” vision.  
- Forms the base for future features like **Swipe Battle** or **group dining events**.  
- **High impact**, **high effort**, but essential for realizing the platform’s social dynamics.

---

### MVP Scope (Release 1)

**Included Features:**
- Authentication & User Management  
- Feed Module  
- Messaging Module  

These features together establish the **minimum viable experience** for BiteTogether:  
They allow users to **log in, discover and share food experiences with friends, and communicate to plan meals together** — fully expressing the platform’s **core value: social dining powered by trust and connection.**

---

## 5. User Flows

### User Flow 1 – Authentication & User Management (User Module)

1. User opens the BiteTogether app and lands on the **Welcome** screen.  
2. User selects Sign Up (for new users) or Login (for existing users).  
3. New users are prompted to set up their profile.  
4. Existing users can manage their profile by updating or deleting from the Profile tab.
5. Users can build their social network:
- Send Friend Request: Search for users by phone number, then send a friend request.
- Accept Friend Request: View pending requests in the Friends tab and accept or decline.
- View Friend List: Access the Friends tab to see a list of current friends.
- View Friend’s Profile: Click on a friend’s name or picture to view their profile, including their food preferences and recent posts.
<img width="751" height="722" alt="UserFlow_Mobile drawio (2)" src="https://github.com/user-attachments/assets/90c9a6a2-80ce-4d9d-9e80-b7e6178ec9d9" />

**Goal:** Create an engaging and trusted social space where users share food experiences within their friend circle.

### User Flow 2 – Feed Interaction (Feed Module)

1. User logs in and lands on the **Feed** screen.  
2. Feed displays food posts shared by friends (photos, captions, tagged restaurants).  
3. User can **like**, **comment**, or **share** a post.  
4. New posts from friends automatically update in the feed in real time.

<img width="1576" height="1032" alt="image" src="https://github.com/user-attachments/assets/99d799d4-6655-4d1e-91cb-1e4b80532ebb" />

**Goal:** Create an engaging and trusted social space where users share food experiences within their friend circle.

### User Flow 3 – Chat & Group Planning (Chat Module)

1. User opens the **Messages** tab to view one-on-one and group chats.  
2. From a chat, the user can send text.  
3. A user can create a **Group Chat** to plan meals with multiple friends.
4. Once the group agrees on a restaurant, users can schedule a time and location directly in chat.  
5. Notifications are sent to all group members for confirmation.

<img width="1010" height="693" alt="chat-module" src="https://github.com/user-attachments/assets/0cd9ed50-58f1-4d30-847c-bf91668b894e" />

**Goal:** Enable seamless communication and collaborative meal planning through integrated messaging and shared restaurant interactions.
