# Scoring Service Architecture Planning
---

Apart from the essentials, this service(s) provides endpoints with these purposes:

1. Shows the top 10 user score's in realtime using Server Sent Events.
2. Update user score (GET/POST).

The service also implement authorisation so that request owner can only exercise what their roles permit.

## Options we have.

### Option A - Firebase

If budget is not under scrutiny, use Firebase. The ecosystem is designed with this problem in mind. 

- Use Cloud Functions for logic.
- Use Firestore for storing user data and scores, and also for sorting utility.

They also provide [examples](https://firebase.google.com/learn/pathways/firebase-leaderboards-with-firestore).

![Option A - Firebase](./images/option-a.png)

### Option B - Monolithic

Implement the service in a way we can minimize the budget, starting with a minimal monolithic option. On scaling up, the service application and database can use cluster mode and will be load balanced internally or by NGINX.

- Get a server.
- Deploy NGINX. (SSL, load balancing between CPU/server)
- Deploy service application (FastAPI/Express). (Business logic, authentication, authorization)
- Deploy in-memory database for fast operation (Redis/memcached). (user scores/ranks, user session info)
- Deploy relational/document database for user data, authentication, and authorization initialization.

![Option B - Monolithic](./images/option-b.png)

### Option C - Microservices

Push the envelope of scalability and fault tolerance, with isolation and orchestration. The difference between this and Option A is that here we can control where we would like to feel the pain.

![Option C - Microservices](./images/option-c.png)

## Flow for Option B and C

### Increment user score

The service application will have authorization middleware for validating increment score request. Upon valid, the service will update user score on both in-memory DB and relational/document DB. The service will also signal event to indicate user score updated.

![Increment user score.](./images/increment-user-score.png)

### Leaderboard

The service application will utilize Server Sent Event to stream leaderboard data to its subscribers. The data stream push to subscriber will only happen once changes in user score detected.

![Leaderboard.](./images/leaderboard.png)