## Purpose
The purpose of this Backend Services Documentation is to describe how DormDeals uses Firebase and related services to authenticate users, secure data, run server‑side logic, track product metrics, run A/B tests, and remotely configure behavior. The focus is on service configuration, access rules, and how each service supports marketplace trust and engagement.​

***


### Authentication
DormDeals uses Firebase Authentication with email/password as the sole sign‑in method.​

**Configuration**

* Email/Password is enabled in Firebase Console → Authentication → Sign‑in method.

* The Flutter/FlutterFlow client uses Firebase Auth SDKs to create accounts, sign in, sign out, and listen for auth state changes.​

* On successful sign‑up, a corresponding document is created in the /users collection containing the user’s UID, email, display name, created time, and login count.

**Usage and rules**

* There are no custom auth providers (e.g., Google, Facebook) and no custom claims; all authorized access is driven by Firestore rules and client‑side logic.

* Any user who is signed in via email/password is considered an authenticated DormDeals user and can create listings, chats, and NPS responses subject to Firestore security rules.


### Cloud Functions
* DormDeals uses Firebase Cloud Functions to centralize server‑side logic that must be trusted, particularly around NPS metrics collection. Cloud Functions execute in Google Cloud and are deployed via Firebase.​

**NPS Collection Function**
*** Trigger**

* Firestore document onCreate trigger on the collection: /nps_responses/{responseId}

Every time a user submits an NPS response from the in‑app survey, a new document is added to this collection, which triggers the function.

**Behavior**

* Reads the new response document’s score field (0–10).

* Recomputes the Net Promoter Score (NPS) using the standard formula:

* Classifies scores 0–6 as detractors, 7–8 as passives, and 9–10 as promoters.​

### Cloud Function Code

```js
const functions = require('firebase-functions');
const admin = require('firebase-admin');
// To avoid deployment errors, do not call admin.initializeApp() in your code

exports.getNPS = functions.https.onCall(async () => {
  const snapshot = await admin.firestore().collection("nps_responses").get();
  const scores = snapshot.docs.map(doc => doc.data().score);

  const promoters = scores.filter(s => s >= 9).length;
  const detractors = scores.filter(s => s <= 6).length;
  const total = scores.length;
  const nps = total > 0 ? ((promoters - detractors) / total) * 100 : 0;

  await admin.firestore().collection("nps_summary").doc("latest").set({
    npsScore: nps,
    npsTotal: total,
    updatedAt: admin.firestore.FieldValue.serverTimestamp()
  });

  return { success: true };
});
```



### Database Security
Firestore is the primary data store, and security rules are managed through FlutterFlow’s Firestore Rules editor, which syncs with Firebase Console → Firestore Database → Rules.​


* Authenticated‑only access

* Users can not be null for Firebase collections.

* Anonymous or unauthenticated requests are rejected, protecting user identity and marketplace data.

**Write/Read rules**

* Read: Authenticated users can read listings, basic profile information (e.g., display name, rating), and chat messages necessary for conversations.

**Create:**

 Users can create: 
* products they own (listings).

* Chats and ChatMessages for their conversations.

* nps_responses entries when completing the NPS survey.


**NPS Collections Rules**
* nps_responses: Authenticated users can create documents to submit their own scores, but cannot update or delete others’ responses.

* nps_summary: Write access is restricted to the Cloud Function service account; regular users can only read this document to view the latest NPS.


### Metrics/Analytics
**Metric 1** – Registration Rate

* Measured using Google Analytics by tracking sign‑up events when a new user successfully creates an account.

**Metric 2** – Net Promoter Score (NPS)

* Collected via the in‑app NPS survey, with each submission logged as a custom event in Google Analytics and stored in Firestore for aggregation.​

**Metric 3** – Daily Active Users (DAU)

* Reported automatically in Firebase Analytics Active Users dashboards, which show unique users engaging with the app over 1‑, 7‑, and 30‑day windows.​

**Metric 4** – Click Through Rate (CTR)

* Implemented using custom Analytics events along the app’s “Golden Path” funnel (e.g., view listing → open detail → start chat → purchase) and calculated as the percentage of users advancing to the next step.​

**Metric 5** – Goal Completion Rate

* Each key goal (e.g., successful listing creation or completed purchase) is logged as a dedicated custom event, and its completion rate is computed as conversions divided by total eligible sessions or users.​


### A/B Testing
DormDeals uses A/B Testing to experiment with UI changes aimed at increasing trust and engagement on campus.​

**Profile Photo Prompt Experiment**
* Experiment location: Profile Creation page during initial onboarding.

* Goal: Increase the percentage of new users who upload a profile photo, improving trust and credibility between buyers and sellers.

**Variants**

_Control (Variant A):_

Standard Profile Creation page with the usual profile photo placeholder and upload button, but no extra explanatory text.

_Testt (Variant B):_

Displays a prompt above the add‑photo area that reads:

“Add a Photo to Build Trust on Campus.”

The text frames the action as a way to increase trust and safety among students using DormDeals.

DormDeals does not use remote config