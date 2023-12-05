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

```mermaid
classDiagram
    class universitiesData {
        >id
    }
    class id {
        bestpart: string
        index: string
        localisation: string
        >advices
    }

    class advices {
        >food
        >housing
        >studentLife
    }

    class food {
        >foodIndex
    }

    class housing {
        >housingIndex
    }

    class studentLife {
        >studentLifeIndex
    }

    class foodIndex {
        advisorId: string
        advisorName: string
        description: string
        id: string
        title: string
    }

    class housingIndex {
        advisorId: string
        advisorName: string
        description: string
        id: string
        title: string
    }

    class studentLifeIndex {
        advisorId: string
        advisorName: string
        description: string
        id: string
        title: string
    }
    universitiesData <|-- id
    id <|-- advices
    advices <|-- food
    advices <|-- housing
    advices <|-- studentLife
    food <|-- foodIndex
    housing <|-- housingIndex
    studentLife <|-- studentLifeIndex

    class users {
       >userId
    }

   class userId{
       about: string
       fullName: string
       majorsAndMinors: string
       origin: string
       university: string
   }

   users <|-- userId
```

## Behind Our App
1. [Loading Screen](#loading-screen)
2. [Login Screen](#login-screen)
3. [Sign Up Screen](#sign-up-screen)
4. [Profile Screen](#profile-screen)
5. [University Screen](#university-screen)
6. [Info Screen](#info-screen)
7. [Advice Screen](#advice-screen)
8. [Home Screen](#home-screen)





### Loading Screen:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/loadingscreen.png]] 

**Loading Screen Overview:**

Our loading screen is intentionally designed to be simple and user-friendly, focusing on a clean layout and efficient functionality. The primary goal is to enhance the user experience during the initial loading phase.

**Key Components:**

- **Top Right Block:**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This block is crucial for initiating the image loading process, ensuring a visually engaging experience for &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;users.
Specifically designed to sustain the loading screen for a minimum of three seconds, creating a &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seamless transition to the main content.

- **Cloud Function Integration:**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Implemented to optimize block space on the home screen, enhancing &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;overall performance.
Exclusively tailored for use in the home screen  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;environment, providing streamlined cloud-related functionalities.



**Cloud Function:**

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/loadingscreenCloudfunc.png]]  

**Integration of Cloud Function in Loading Screen:**

One of the key functionalities embedded within our loading screen is the strategic integration of a cloud function block. This block serves a sole purpose in preparing essential data for the home screen. The cloud function, placed within the loading screen, is specifically designed to free up crucial block space on the home screen. By executing tasks related to data management and optimization during the loading phase, it ensures that the home screen operates with streamlined efficiency.

**Dynamic University List:**

The cloud function dynamically assembles a list by extracting university names from the database. This list becomes a dynamic and up-to-date repository of universities associated with our institution. The utilization of the cloud function ensures that the home screen is equipped with the latest and most accurate data, fostering a dynamic and responsive user experience.










#### Login Screen:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/loginscreen.png]]  

- ##### Cloud Function:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/loadingscreenCloudfunc.png]]  




#### Sign Up Screen:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/signup.png]]  

- ##### Cloud Function:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/signupscreenCloudfunc.png]]  







#### Profile Screen:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/profilescreen.png]]  

- ##### Complex Block:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/complexblock1profile.png]]  
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/complexblock2profile.png]]  

- ##### Cloud Function:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/profilescreenCloudfunc.png]]  



#### University Screen:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/uniscreen.png]]  

- ##### Complex Block:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/complexblockUniScreen.png]]  






#### Info Screen:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/infoscreen.png]]  

- ##### Cloud Function:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/infoscreenCloudfunc.png]]  







#### Advice Screen:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/advicescreen.png]]  






#### Home Screen:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/homescreen.png]]  

- ##### Cloud Function:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/homescreenCloudfunc.png]]  









