## Purpose
This page provides a detailed overview of the DormDeals Marketplace system architecture, covering both the frontend and backend design. The goal is to illustrate how the different app components interact to provide a secure and user-friendly platform for buying and selling second-hand college dorm essentials.

## Architecture Diagram

![alt](https://private-user-images.githubusercontent.com/157398414/527140626-9fad2064-ac59-4806-908c-4eb705500562.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjU4OTk1NzQsIm5iZiI6MTc2NTg5OTI3NCwicGF0aCI6Ii8xNTczOTg0MTQvNTI3MTQwNjI2LTlmYWQyMDY0LWFjNTktNDgwNi05MDhjLTRlYjcwNTUwMDU2Mi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMjE2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTIxNlQxNTM0MzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kYjJjYWNjYjFlMTI5NWIxMGJhOTY1NWE4NGE2ZDY1NDkyOTc3OGZhODBiZGU5NmIzM2IyOWVlZTY0OTFiMWNiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.uUS7XpeEvNNWmkGoSe9WIPOIh71jZKTHLKHdTriv-zo)
            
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