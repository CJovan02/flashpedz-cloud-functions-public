# Flashpedz Firebase Cloud Functions

Flashpedz is a mobile application designed to help medical students learn more effectively.

Firebase Cloud Functions are used for security-sensitive operations and backend logic that should not be executed on the client.

---

# Table of contents
- [Flashpedz Firebase Cloud Functions](#flashpedz-firebase-cloud-functions)
- [Table of contents](#table-of-contents)
- [System Architecture](#system-architecture)
  - [Important Note](#important-note)
- [Deploying Function to Firebase Project](#deploying-function-to-firebase-project)
  - [First-Time Deployment from This Project](#first-time-deployment-from-this-project)
  - [Deploying](#deploying)
  - [More Detailed Guides](#more-detailed-guides)
- [Folder Structure](#folder-structure)
  - [Function Handlers](#function-handlers)

---

# System Architecture


```mermaid
graph TB
    APP[Flutter Client Application]
    APP -->|Security Operations| CF[Firebase Cloud Functions]


    subgraph FB[Firebase System]
        direction TB
        AUTH[Authentication]
        DB[Firestore Database]
        STORAGE[Storage / Images]
    end

    APP -->|Basic Operations| FB
    CF --> FB
    
    APP -->|Search and Filtering| ALG[Algolia]
    FB --> ALG

```

> Firebase system is composed of multiple managed services including authentication, database and storage, which together provide backend-as-a-service functionality.

> Algolia is connected to firebase system and it's used for fast text searching and filtering of data.

## Important Note
This repository contains **only** the code for the **Firebase Cloud Functions** layer.

---

# Deploying Function to Firebase Project
 
## First-Time Deployment from This Project
1. Download and install [Firebase CLI Tool](https://firebase.google.com/docs/cli)
2. Connect to your firebase account
```bash
firebase login
```
3. Connect to firebase project using the *CLI Tool*
```bash
firebase use <project-id>
```
4. Install node dependencies
```bash
cd functions
npm install
```

## Deploying
1. Navigate inside functions folder: 
```bash
cd functions 
```
2. Deploy the functions:
```bash
npm run deploy
```

If you encounter any lint errors, run:
```bash
npm run lint:fix
```
The linter will automatically format the code.
If errors remain, they must be fixed manually.
Lint **warnings** can safely be ignored.

## More Detailed Guides

For more details you can check the [Firebase Guide](https://firebase.google.com/docs/functions). You can also watch their [Youtube Tutorial](https://www.youtube.com/watch?v=2u6Zb36OQjM)

---

# Folder Structure

Code for **Firebase Cloud Functions** is located under:
`/functions/src`

`index.ts` is the main entry file where Cloud Functions are defined and handlers are registered.

## Function Handlers

They are located under: `/functions/src/handlers`.


