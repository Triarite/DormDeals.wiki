## Purpose
This page documents the Firestore database structure for the DormDeals marketplace app, including collections, documents, fields, data types, and JSON schemas used to support listings, users, chats, and NPS feedback.​​

Database Diagram

-- placeholder--

### Collections and Documents
**Users**
*  One document per authenticated user.

* Stores identity, contact, and simple engagement metrics (e.g., login_count).​

**Products**
* One document per item listing.

* Stores metadata such as title, category, description, price, owner references, created timestamp, and product image URL.​

**Chats**
* One document per 1:1 conversation between two users.​

* Contains references to participants, last message metadata, and usernames array.

* Has a ChatMessages subcollection with one document per message in the conversation.​

**nps_responses**
* One document per NPS survey submission.​

* Captures score, optional follow‑up question text, timestamp, and respondent email.

**nps_summary**
* Aggregated NPS metrics for quick display.

* latest document stores current overall NPS score, total responses, and last update timestamp.​

### Fields and Data Types
Cloud Firestore supports core JSON‑compatible data types such as string, number, boolean, timestamp, array, and document reference used throughout this schema.​

**users/{userId}**
* uid: string – Firebase Auth UID.

* display_name: string – User’s display name.

* email: string – User email.

* created_time: timestamp – Account creation time.

* login_count: integer – Number of logins.

**products/{productId}**
* title: string – Listing title.

* description: string – Listing description (may be empty).

* category: string – Category label (e.g., “Textbooks”).

* price: number – Listing price.

* image: string – HTTPS URL to product image in Firebase Storage.

* owner_uid: string – UID of listing owner (denormalized from users).

* owner_ref: reference – Firestore document reference to /users/{userId}.

* created_at: timestamp – Listing creation time.​

**Chats/{chatId}**
* UserRef1_Chat: reference – /users/{userId} for participant A.

* UserRef2_Chat: reference – /users/{userId} for participant B.

* usernames: array<string> – Display names of the two participants.

* LastMessageTime: timestamp – Timestamp of most recent message.​

**Chats/{chatId}/ChatMessages/{messageId}**
* Message: string – Text content.

* MessageTimestamp: timestamp – When message was sent.

* NameofSender: string – Sender’s display name.

* Sentby: reference – /users/{userId} of sender.​

**nps_responses/{responseId}**
* score: integer – NPS score (0–10).

* Question2: string – Optional free‑response text.

* timestamp: timestamp – Submission time.

* userEmail: string – Email of respondent.​

**nps_summary/latest**
* npsScore: number – Current calculated NPS (can be fractional).

* npsTotal: integer – Total number of responses used in the score.

* updatedAt: timestamp – When the summary was last recalculated.​

### JSON Schema
Below is a 305Soft‑style JSON Schema representation for each top‑level collection.​

