## Purpose
This page documents the Firestore database structure for the DormDeals marketplace app, including collections, documents, fields, data types, and JSON schemas used to support listings, users, chats, and NPS feedback.​​

Database Diagram

![alt](https://private-user-images.githubusercontent.com/157398414/527174870-0a1776ef-4eb8-42ee-8e10-b20fc1838ec9.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjU5MDM5NjgsIm5iZiI6MTc2NTkwMzY2OCwicGF0aCI6Ii8xNTczOTg0MTQvNTI3MTc0ODcwLTBhMTc3NmVmLTRlYjgtNDJlZS04ZTEwLWIyMGZjMTgzOGVjOS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMjE2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTIxNlQxNjQ3NDhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1iMTE0ODZkMGRjZWVhNjhmOTM5NTM5ZTIxMDUwMjgzY2M2ZDhjMTZjNGU1MGVlZWQyNmRlZjVkZDE1OGU3NzBiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.-soyXbQBJd6bZPdxqV7gNbayHLNN5XiCIC7kZ-nSDsM)

### Collections and Documents
**Users**
*  One document per authenticated user.

* Stores identity, contact, and simple engagement metrics (e.g., login_count).​
```js
{
  "title": "User",
  "type": "object",
  "properties": {
    "created_time": { "type": "string", "format": "date-time" },
    "display_name": { "type": "string" },
    "email": { "type": "string", "format": "email" },
    "login_count": { "type": "integer", "minimum": 0 },
    "uid": { "type": "string" }
  },
  "required": ["display_name", "email", "uid"]
}
```



**Products**
* One document per item listing.

* Stores metadata such as title, category, description, price, owner references, created timestamp, and product image URL.​

```js
{
  "title": "Product",
  "type": "object",
  "properties": {
    "category": { "type": "string" },
    "created_at": { "type": "string", "format": "date-time" },
    "description": { "type": "string" },
    "image": { "type": "string", "format": "uri" },
    "owner_ref": { "type": "string" },
    "owner_uid": { "type": "string" },
    "price": { "type": "number" },
    "title": { "type": "string" }
  },
  "required": ["category", "created_at", "image", "owner_uid", "price", "title"]
}
```

**Chats**
* One document per 1:1 conversation between two users.​

* Contains references to participants, last message metadata, and usernames array.

* Has a ChatMessages subcollection with one document per message in the conversation.​
```js
{
  "title": "Chat",
  "type": "object",
  "properties": {
    "LastMessageTime": { "type": "string", "format": "date-time" },
    "UserRef1_Chat": { "type": "string" },
    "UserRef2_Chat": { "type": "string" },
    "usernames": {
      "type": "array",
      "items": { "type": "string" },
      "minItems": 2,
      "maxItems": 2
    }
  },
  "required": ["LastMessageTime", "UserRef1_Chat", "UserRef2_Chat", "usernames"]
}
```
```js
{
  "title": "ChatMessage",
  "type": "object",
  "properties": {
    "Message": {
      "type": "string",
      "description": "Text content of the chat message."
    },
    "MessageTimestamp": {
      "type": "string",
      "format": "date-time",
      "description": "When the message was sent (server timestamp)."
    },
    "NameofSender": {
      "type": "string",
      "description": "Display name of the user who sent the message."
    },
    "Sentby": {
      "type": "string",
      "description": "Reference path to the user document of the sender (e.g. `/users/{uid}`)."
    }
  },
  "required": ["Message", "MessageTimestamp", "NameofSender", "Sentby"]
}
```



**nps_responses**
* One document per NPS survey submission.​

* Captures score, optional follow‑up question text, timestamp, and respondent email.

```js
{
  "title": "NpsResponse",
  "type": "object",
  "properties": {
    "Question2": { "type": "string" },
    "score": { "type": "integer", "minimum": 0, "maximum": 10 },
    "timestamp": { "type": "string", "format": "date-time" },
    "userEmail": { "type": "string", "format": "email" }
  },
  "required": ["score", "timestamp", "userEmail"]
}
```

**nps_summary**
* Aggregated NPS metrics for quick display.

* latest document stores current overall NPS score, total responses, and last update timestamp.​

```js
{
  "title": "NpsSummary",
  "type": "object",
  "properties": {
    "npsScore": { "type": "number" },
    "npsTotal": { "type": "integer", "minimum": 0 },
    "updatedAt": { "type": "string", "format": "date-time" }
  },
  "required": ["npsScore", "npsTotal", "updatedAt"]
}
```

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


