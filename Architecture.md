## Purpose
This page provides a detailed overview of the DormDeals Marketplace system architecture, covering both the frontend and backend design. The goal is to illustrate how the different app components interact to provide a secure and user-friendly platform for buying and selling second-hand college dorm essentials.

## Architecture Diagram

---placeholder---
            
## Frontend Architecture
The frontend of DormDeals is built using Flutter, allowing cross-platform deployment and a consistent UI. The architecture follows a component-based structure with modular widgets and functions for maintainability and reuse.

## Key Components
**Pages** – Each screen (e.g., Browse, Profile, Payment, Chat) is structured as a separate page with reactive UI updates bound to backend data.

**Widgets** – Reusable UI components include:

* Bottom Sheets - e.g., Confirm Chat, Edit Listing

* Buttons - page navigation, beginning chats, confirming actions, and Floating Action Buttons 

* Text Fields - for input and search

* Custom Product Cards - to display items on the browse page

**Custom Functions**– Encapsulate business logic across features:

* Item Listings – Fetch and display available items.

* NPS Popup – Displays a feedback dialog for Net Promoter Score.

* Profile View Component – Displays user details.

* Seller Info Component – Shows seller rating.

* Edit Listing Component – Enables sellers to manage and update listings.

* Payment Handler – Initializes secure payments and confirmation.

* Payment Failed Notification – Alerts users about failed transactions.

## State Management and Navigation
The frontend uses Flutter’s state management and navigator routing system to handle:

* Data flow between pages using widgets.

* Dynamic updates when backend data changes.

* Smooth navigation between browsing, chatting, and payment workflows.

## Backend Architecture
The DormDeals backend is powered by Firebase, providing scalability, real-time updates, and built-in security.

**Core Backend Services:**
* Firestore Database - Stores item listings, user profiles, chat messages, ratings, and transactions.

* Indexed queries - ensure fast retrieval for category browsing and search filters.

* Firebase Authentication - Handles user sign-up, login, and secure session management.

* Firebase Cloud Functions - Calculates and saves the nps in a collection called Nps_Summary

* Firebase Storage - Stores product images and user avatars with controlled access levels.

**Third-Party Integrations**
* Stripe Payment – Processes secure checkout transactions between users and sellers.

* Analytics & Monitoring – Tracks user engagement, performance, and payment metrics.

* NPS Service Integration – Captures user feedback via the in-app NPS popup for quality improvement.