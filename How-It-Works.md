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






#### Loading Screen

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa1.png]] 

**Filter Lists Function:**

In the supporting blocks of the loading screen, the filter lists function is designed for later use on the home screen. This function creates four lists: one comprising all the names of the universities we cover, another listing universities with great food, a third for those with great student life, and a fourth for those with great housing. The names of all the universities are stored in the database under the ``universityData`` key. Within this key, indexes are used to organize the university names along with information about the best aspects of each. The function begins by initializing a count variable to zero, which will be used to iterate through each index under ``universityData``. It checks for both a university name and a non-null value, subsequently examining the best aspects associated with each university. The identified names are then placed into their respective lists. Additionally, the function stores all the names in a separate list, regardless of specific criteria.

[back to contents](#behind-our-app)

-------------------------

#### Sign Up Screen

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa2.png]]  

**Firebase Integrated User Sign-Up Function:**

Our user sign-up process is powered by a robust function, the sign-up function, seamlessly integrating with Firebase Authentication to ensure a secure and user-friendly experience. This function is triggered when the sign-up button is clicked. It first checks if the password matches the confirm password to prevent user input errors. If the user successfully signs up through Firebase Authentication, their information is securely stored in our database, and they receive a "Please check your email to complete signing up" message. However, if Firebase Authentication detects errors, the system displays relevant error messages to guide the user.


[back to contents](#behind-our-app)

---------------------

#### Login Screen

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa3.png]]  
---------------------

**Firebase Integrated User Sign-In Function:**

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa4.png]]  

Our user sign-in process relies on a robust function, the sign-in function, seamlessly integrated with Firebase Authentication to ensure a secure and user-friendly experience. This function activates upon clicking the sign-in button.The first step involves error checking, with relevant error messages displayed if any issues are detected. Following that, the system verifies whether the user has confirmed their email through the sent verification email. If not, a "Please verify your email" message is displayed. Another check involves the "Remember Me" switch; if selected, the user's information is stored. Subsequent logins then populate the fields automatically, streamlining the login process. Upon a successful login, our app session email variable and user ID variable store the user's email and ID, crucial variables used throughout the app. Using this user ID, the final check determines the user's existence. If they exist, the user is navigated to the home page; otherwise, they are directed to the profile page to add necessary information. 

[back to contents](#behind-our-app)



-------------



#### Profile Screen
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa5.png]] 

**Update User Data Function:**

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa8.png]]


Our update user data function streamlines the process of users updating their profile information seamlessly. This function is triggered by clicking the back or save button. If the save button is clicked, indicating changes to the user's profile information, these alterations are updated in our database. The function is designed to handle the input fields to be updated.
It begins by checking if the input field is empty. If it is, an error is generated, stating that the field cannot be blank. The ``canMove`` variable is utilized to determine whether to navigate the user to a different page upon a successful update. When the update is successful, the respective field in our database is updated with the new input. 


[back to contents](#behind-our-app)



-------------




#### Home Screen

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa9.png]]

**Filter Search Output Function:**

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa10.png]]  

Our filter search output function enables users to seamlessly search for other universities. Triggered by the search button, it sets the user input to our search string variable. Additionally, it initializes our templist variable to an empty list and our count variable to zero. The count variable is pivotal for looping through our ``universitiesData`` key in the database, checking each index key at every name. The function compares the name value to the search string. When a name value contains any part of the search string, that name is added to our templist. Subsequently, the templist is displayed to the user, providing an efficient and user-friendly search experience.




[back to contents](#behind-our-app)



-------------





#### University Screen:
 
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa11.png]]



[back to contents](#behind-our-app)



-------------


#### Info Screen

[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa13.png]]  
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa14.png]] 

**Add to Full List Advices Function:**

The ``addToFulllistAdvices`` function seamlessly enables users to add advices by their respective label name to our database. It utilizes the university index, accessing our ``universityData`` key at the specified label name to gather stored advices and dumps them into our ``fulllistAdvices`` list. If there's no existing information, the list remains empty. When new user title and description input advice is provided, the function appends this new advice to our ``fulllistAdvices`` list. This updated list can then be used to efficiently update our database later on.


**Add Advice Function:**

The ``addAdvice`` function serves as a helper function for the ``addToFulllistAdvices`` function. Its role is to ensure that the title and description for adding a new advice are not empty before invoking the ``addToFulllistAdvices`` function. If either the title or description is empty, the user receives an error. Otherwise, the ``addToFulllistAdvices`` function is called. This function utilizes the new updated full list of advices to efficiently update our database.




[back to contents](#behind-our-app)



-------------



#### Advice Screen
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa15.png]]

**Advisor User Id Function:**

The ``advisorUserID`` function is responsible for retrieving the user ID of an advice poster. Triggered when the chat icon button is clicked, it performs a loop through our 'users' key in the database, searching for a match with the user who posted the advice. Once found, it returns the index at which the user is located. This index is then utilized in our chat screen for the chat feature, facilitating efficient communication.








[back to contents](#behind-our-app)



-------------



#### Profile Info Screen
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa16.png]]


[back to contents](#behind-our-app)



-------------


  
#### Chat Screen
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa17.png]]  
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa18.png]]

**Filter User Search List Function:**

The ``filterUserSearchList`` function manages the search for users in the chat. Triggered by the chat's search button, it initializes two empty lists: the matching users list to store users that match the search input, and the matching user index list to store their respective indices.
It also initializes the ``user_name_searched`` variable to store the user's search input and sets the ``count_for_chat_search`` variable to one for looping through the database during the search. If the user's input isn't empty, the function iterates through the 'users' key in our database using the ``count_for_chat_search`` variable as the index until there's nothing left to loop through. At each iteration, the function checks if the name being searched contains any part of the full name at the current index. If a match is found, the name is appended to the matching users list, and the index is appended to the matching user index list. This information can then be displayed to the user, providing an efficient search functionality for chat interactions.



**Sort Active Chats List:**

The sortActiveChatList function retrieves the names of users with who a user is currently chatting. It begins by initializing two empty lists: an active ID list and an active chat names list. The function then loops through the user's chats, appending the index to the active ID list. It uses this index to access the user on the other end in our 'users' key and appends the full name to the active chat names list. This active name list is then displayed to the user, providing a view of those they are currently chatting with. The active ID list is crucial for seamless connections, determining when to connect the user with those they are already chatting with. 




[back to contents](#behind-our-app)



-------------



  
#### Chat Inbox Screen
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa19.png]]  
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa20.png]]

**Send Message Function:**

The ``sendmessage`` function facilitates users in sending messages to each other. When a user sends a message, this function is invoked. In our database, under the ``chats`` key, within the ``chatroom`` key, and under the ``roomkey`` key, is the user receiving the message, the last message sent is stored in the ``lastmessage`` key. The message content and sender details are saved under the ``messages`` key, specifically in the ``content`` and ``sentBy`` keys. Additionally, for both the user sending the message and the user receiving it, the index under their ``chats`` within the ``users`` key is set to one as the recent messages. The ``refresh messages function is then called.

**Refresh Messages Function:**

The refresh messages function ensures that the user's displayed messages are up to date and is triggered when a new message is sent or received. It begins by initializing two empty lists: a chat list and a messages list. The function then loops through the ``chats`` key at the ``chatroom`` and ``roomkey``, using the user room key to access their messages. It appends the content of the messages and the sender information into the messages list. For the chat list, only the sender information is appended.These two lists are instrumental in creating the chat inbox UI, displaying both the senders and the messages themselves. This systematic approach guarantees an accurate and updated representation of the user's chat interactions.




[back to contents](#behind-our-app)



-------------


 
#### Profile Settings Screen 
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa21.png]]


[back to contents](#behind-our-app)



-------------  
#### Followed Universities Screen
[[https://github.com/obordeau/StudyAbroadGuide/blob/main/src/wikiassets/sa22.png]]

**Update Followed List Function:**

The update followed function plays a vital role in seamlessly managing a user's following list for the universities they choose to follow. This function is triggered each time a user decides to follow a new university. The process begins by initializing a temporary followed list, which involves accessing and copying the user's existing followed list from our database. This ensures that the function operates with the most current information. Subsequently, the copied list is utilized to provide the user with an updated and accurate display of their following list.


[back to contents](#behind-our-app)

## Cloud function

#### Sync University Data

```javascript
exports.syncUniversityData = onValueWritten(
    "/universitiesData/{universityId}/advices/{adviceName}/{recordId}",
    async (event) => {
        const universityId = event.params.universityId;
        const adviceName = event.params.adviceName;
        const recordId = event.params.recordId;
        var options = {}
        var airtableData = {}

        // Exit when the data is deleted.
        if (!event.data.after.exists()) {
            const oldValue = event.data.before.val();

            options = {
                hostname: 'api.airtable.com',
                path: `/v0/${airtableBaseId}/${airtableTable}/${oldValue.id}`,
                method: 'DELETE',
                headers: {
                    'Authorization': `Bearer ${airtableApiKey}`,
                    'Content-Type': 'application/json',
                }
            };
        } else {
            const newValue = event.data.after.val();

            if (event.data.before.exists()) {
                options = {
                    hostname: 'api.airtable.com',
                    path: `/v0/${airtableBaseId}/${airtableTable}/${newValue.id}`,
                    method: 'PATCH',
                    headers: {
                        'Authorization': `Bearer ${airtableApiKey}`,
                        'Content-Type': 'application/json',
                    }
                };
            } else {
                options = {
                    hostname: 'api.airtable.com',
                    path: `/v0/${airtableBaseId}/${airtableTable}`,
                    method: 'POST',
                    headers: {
                        'Authorization': `Bearer ${airtableApiKey}`,
                        'Content-Type': 'application/json',
                    }
                };
            }

            // Prepare the data to send to Airtable
            airtableData =
            {
                "fields": {
                    "universityId": universityId,
                    "adviceType": adviceName,
                    "advisorName": newValue.advisorName,
                    "advisorId": newValue.advisorId,
                    "title": newValue.title,
                    "description": newValue.description
                }
            }
                ;

            logger.log("New trigger", universityId, adviceName, recordId, airtableData.fields.universityId);
        }

        const airtableRequest = https.request(options, (airtableResponse) => {
            let data = '';
            airtableResponse.on('data', (chunk) => {
                data += chunk;
            });

            airtableResponse.on('end', () => {
                logger.log('Airtable record updated:', data);

                // Verify if the Airtable response has an ID
                if (!JSON.parse(data).id) {
                    logger.error('Error updating Airtable record:', data);
                    return;
                }

                // Update the Firebase record with the Airtable ID
                if (!event.data.before.exists()) {
                    event.data.after.ref.child('id').set(JSON.parse(data).id);
                }
            });
        });

        airtableRequest.on('error', (error) => {
            logger.error('Error updating Airtable record:', error);
        });

        if (event.data.after.exists()) {
            airtableRequest.write(JSON.stringify(airtableData));
        }

        airtableRequest.end();
    }
)
```

This function is triggered when a new advice is added, updated or deleted in the firebase real-time database. It then adds or updates the Airtable database with the new information of the advice. The function also updates the Firebase database with the Airtable ID of the new record.
If the advice is deleted, the function deletes the corresponding record in the Airtable database.