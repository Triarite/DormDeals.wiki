## Metrics/Analytics

### Metric 1 – Registration Rate (Adoption)

* Measured using Google Analytics when a user successfully completes email/password registration and initial profile setup.

* Registration Rate = number of completed registrations / number of new users who open the app for the first time.

### Metric 2 – Net Promoter Score (Happiness)

* Collected via the in‑app NPS survey that appears after the user’s third successful login; each response is stored in Firestore and logged as a custom Analytics event.​

* A Cloud Function collects responses into a single NPS value using the standard promoters minus detractors formula.

### Metric 3 – Daily Active Users (Engagement)

* Tracked automatically in Firebase Analytics Active Users reports as the count of unique users who had at least one engaged session per day.​

* Used as the primary Engagement metric for the HEART framework.

### Metric 4 – Click Through Rate (Task / Engagement)

* Implemented with custom Analytics events along the Golden Path(e.g., view listing → open detail → start chat → purchase).​

### Metric 5 – Goal Completion Rate (Task Success)

* Each golden path event (e.g., listing creation, purchase completion) is logged as an event in Flutterflow and Analytics, along with the time taken to complete the task from the user’s first relevant action (e.g., opening the “Create Listing” screen) to the goal event firing.

* Goal Completion Rate = number of goal events / number of eligible sessions or users, showing how well users complete key marketplace tasks and how long it typically takes to complete a listing from start to finish (e.g., median/average “time to complete listing”).

### Metric 6 – Time From Last Login (Retention)

* Last login timestamps are stored per user (e.g., in /users or as an Analytics user property) and compared with current session time.​
* Longer time since last login flags users at risk of churn, while shorter intervals indicate healthy retention.