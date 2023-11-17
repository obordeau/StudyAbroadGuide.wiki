# Contents
1. [Study Abroad Design Architecture](#study-abroad-design-architecture)
2. [Study Abroad Database Schema](#study-abroad-database-schema)
3. [Behind Our App](#behind-our-app)
4. [Cloud Functions](#cloud-functions)



## Study Abroad Design Architecture

```mermaid
graph TD;
    user-->frontend;
    frontend-->backend;
    backend-->firebaseAuthentication;
    backend-->cloudFunctions;
    cloudFunctions-->firebaseRTB;
    firebaseAuthentication-->firebaseRTB
```

## Study Abroad Database Schema

## Behind Our App

## Cloud Functions