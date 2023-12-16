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
        >advices
        bestpart: string
        index: string
        localisation: string
        name: string
    }

    class advices {
        >food
        >housing
        >previousStudent
        >studentLife
    }

    class food {
        >foodIndex
    }

    class housing {
        >housingIndex
    }

    class previousStudent {
        >previousStudentIndex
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

    class previousStudentIndex {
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
    advices <|-- previousStudent
    advices <|-- studentLife
    food <|-- foodIndex
    housing <|-- housingIndex
    previousStudent <|-- previousStudentIndex
    studentLife <|-- studentLifeIndex

    class users {
       >userId
    }

   class userId{
       about: string
       >chats
       >followed
       fullName: string
       majorsAndMinors: string
       origin: string
       university: string
   }

   class chats{
       >receivingUserid
   }

   class followed{
       university: bool
   }

   class receivingUserid{
       index: int
   }


   users <|-- userId
   userId <|-- chats
   userId <|-- followed
   chats <|-- receivingUserid

   class Chats{
      >chatroom
   }

   class chatroom{
      >roomkey
   }

   class roomkey{
      >userID
   }

   class userID {
      lastmessage: string
      >messages
   }

   class messages{
      >index
   }

   class index{
      content: string
      sentBy: string
   }

   Chats <|-- chatroom
   chatroom <|-- roomkey
   roomkey <|-- userID
   userID <|-- messages
   messages <|-- index
```

## Behind Our App
1. [Loading Screen](#loading-screen)
2. [Sign Up Screen](#sign-up-screen)
3. [Login Screen](#login-screen)
4. [Profile Screen](#profile-screen)
5. [Home Screen](#home-screen)
6. [University Screen](#university-screen)
7. [Info Screen](#info-screen)
8. [Advice Screen](#advice-screen)
9. [Profile Info Screen](#profile-info-screen)
10. [Chat Screen](#chat-screen)
11. [Chat Inbox Screen](#chat-inbox-screen)
12. [Profile Settings Screen](#profile-settings-screen)
13. [Followed Universities Screen](#followed-universities-screen)






### Loading Screen:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa1.png]] 

**Filter Lists Cloud Function:**

In the supporting blocks of the loading screen, the filter lists function is designed for later use on the home screen. This function creates four lists: one comprising all the names of the universities we cover, another listing universities with great food, a third for those with great student life, and a fourth for those with great housing. The names of all the universities are stored in the database under the 'universityData' key. Within this key, indexes are used to organize the university names along with information about the best aspects of each. The function begins by initializing a count variable to zero, which will be used to iterate through each index under 'universityData.' It checks for both a university name and a non-null value, subsequently examining the best aspects associated with each university. The identified names are then placed into their respective lists. Additionally, the function stores all the names in a separate list, regardless of specific criteria.


#### Sign Up Screen:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa2.png]]  

**Sign Up Screen Overview:**

The sign up screen functions as the initial point of entry for users to create their accounts. It serves a way to deliver a smooth and secure onboarding experience for our users. In the event of any errors during the sign up process, informative feedback is provided to guide users seamlessly through the registration journey. To fortify account security, the sign up screen may implement Firebase Authentication's email verification process, adding an extra layer of confirmation for user registration. Upon successful creation of a new account, the user will be redirected to the login screen where they can login.

- ##### Cloud Function: 

**Firebase Integrated User Sign-Up Cloud Function:**

Our user sign-up process is powered by a robust cloud function, seamlessly integrating with Firebase Authentication to ensure a secure and user-friendly experience. This cloud function not only capitalizes on Firebase's authentication capabilities but also introduces features to enhance the sign up process.

**Key Features:**

**Firebase Authentication Integration:**

The cloud function seamlessly integrates with Firebase Authentication, utilizing its powerful features to securely handle user sign ups.
Firebase ensures industry standard security measures during the creation of new user accounts.

**Error Handling:**

In the event of any sign up errors, the cloud function incorporates Firebase's error handling capabilities. This allows for clear and informative error messages to be relayed to the user interface, facilitating a smooth troubleshooting experience.







#### Login Screen:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa3.png]]  

**Login Screen Overview:**

The login screen serves as the gateway for users to access their accounts, representing a critical interface that balances security and user-friendliness. It is meticulously designed to ensure a seamless and secure login experience for our users. In the event of forgotten passwords, the login screen provides a secure and user-friendly mechanism for password recovery or reset. This typically involves email verification to ensure account ownership. Once a user successfully logins into their account, our application stores that email and user ID into our session variables that we can use later on. If the user is a first time user then they will be redirected to their profile screen where they can add their information, if not they're not a first time user then they will be redirected to the home screen.


- ##### Cloud Function:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa4.png]]  

**Login Screen Cloud Function:**

Our user login functionality is seamlessly powered by Firebase Authentication, streamlining the login process and ensuring robust security measures. The cloud function associated with user login not only leverages Firebase's authentication capabilities but also incorporates additional features to enhance user experience.

Key Features:

**Firebase Authentication Integration:**

The cloud function seamlessly integrates with Firebase Authentication, leveraging its powerful capabilities for secure user authentication.
Firebase handles the majority of the authentication process, ensuring industry-standard security protocols are in place.

**Error Handling:**

In the event of any login errors, Firebase's error-catching mechanism is utilized within the cloud function. Detailed error messages can be relayed to the user interface, providing meaningful feedback for troubleshooting.

**Remember Me Switch:**

To enhance user convenience, a "Remember Me" switch is incorporated into the login interface. When activated, this feature allows users to remain logged in across sessions, eliminating the need for frequent manual logins.

**Forgot Password Functionality:**

In cases where users forget their passwords, the cloud function seamlessly triggers Firebase Authentication's reset password functionality. This initiates a secure process where users can reset their passwords through email verification or other secure methods.



#### Profile Screen:
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa5.png]] 

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa6.png]] 
 
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa7.png]]  

**Profile Screen Overview:**

The profile screen serves as a personalized hub for users to manage and showcase their individual information within our application. This crucial interface empowers users with the ability to both curate and modify details that reflect their identity, fostering a sense of individuality and engagement. Users can seamlessly input and edit various aspects of their profile, including their full name, the university they are attending, details about their academic pursuits such as majors or minors, their place of origin, and any additional personal information they wish to share.


- ##### Cloud Functions:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa8.png]]

Our profile picture upload function is designed to make it a breeze for users to personalize their profiles. You can easily retake your picture if you change your mind, and if anything goes wrong during the upload, we provide clear messages to guide you. Once you successfully upload your profile picture, it's securely saved in our database. This user-friendly process lets you take your time to get the perfect picture, adding a personal touch to your online presence. It's all about making your profile uniquely yours in our community.

 

Much like our profile image upload function, this cloud function plays a vital role in enhancing user profiles by efficiently handling the input of user information and securely storing it in our database.

#### Home Screen:

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa9.png]]

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa10.png]]  

- ##### Cloud Function: 


Our home screen is where users can explore universities that we cover and just giving them a little insight. This cloud function is what enables users to be able to search universities and those are pulled from our database. 


#### University Screen:
 
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa11.png]]

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa12.png]] 

When a user is exploring universities from our home page and they select one of them to view more information about that university, this is the page they land on. A user can follow that university and also view all housing and food options along with what the student life is like and advices from previous students.

#### Info Screen

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa13.png]]  
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa14.png]]  

#### Advice Screen
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa15.png]]  
#### Profile Info Screen
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa16.png]]  
#### Chat Screen
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa17.png]]  
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa18.png]]  
#### Chat Inbox Screen
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa19.png]]  
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa20.png]] 
#### Profile Settings Screen 
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa21.png]]  
#### Followed Universities Screen
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa22.png]]  




