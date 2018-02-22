# Requirements

## Glossaries
* **Admin**: A person who can manage other users' sharing and memories on the system.

* **Unregistered User**: A person who anonymously viewing and searching memories, but can't do any editing.
* **Registered User**: A person who has an account, can share memories and can see others' profiles.
* **Annotation**: Explanatory content attached to an item. A comment or note that is left to a specified part of a memory which is relevant with the content.
* **Username**: A specific handle that is uniqe for each registered user.
* **Password**: A specific sequence of characters that will allow registered users to access to the system.
* **Memory**: A post that may contain photos, videos, audios and text stories.
* **Story**: Text explanation of the memory.

## 1.Functional Requirements
	
### 1.1. User Requirements

* 1.1.1. Unregistered Users
   * **1.1.1.1. Register**
      * 1.1.1.1.1. Unregistered users shall be able to register to the system.
      * 1.1.1.1.2. Registration form contains mandatory fields which are username, 
                   password and e-mail address.
      * 1.1.1.1.3. Unregistered Users shall be able to use authenticate with their Facebook accounts while registering.
   * 1.1.1.2. Unregistered Users shall be able to search, browse for memories.
   * 1.1.1.3. Unregistered Users should not be able to create new memories.
   * 1.1.1.4. Unregistered Users should not be able to like or comment current memories.
   * 1.1.1.5. Unregistered Users should not be able to do annotations on the memories.

* 1.1.2. Registered Users
   * 1.1.2.1. Registered users shall be able to login.
   * 1.1.2.2. Registered users shall be able to share memories.
   * 1.1.2.3. Users shall be able to search in memories.
   * 1.1.2.4. Users shall be able to change his/her password and e-mail.
   * 1.1.2.5. Users shall be able to leave a comment to a memory.
   * 1.1.2.6. Users shall be able to like a memory.
   * 1.1.2.7. Users shall be able to see a list of his/her memories.
      * 1.1.2.7.1. Users should be able to edit his/her memories.
      * 1.1.2.7.2. Users should be able to delete his/her memories.
   * 1.1.2.8. Users shall be able to add annotations to the memories.
   * 1.1.2.9. Users shall be able to see a list of memories that he/she liked.

* 1.1.3. Memory Features
   * 1.1.3.1. Memories shall be able to contain location information.
   * 1.1.3.2. Memories shall have a time information.
   * 1.1.3.3. Memories shall be able to contain photos.
   * 1.1.3.4. Memories shall be able to contain audio.
   * 1.1.3.5. Memories shall be able to contain a video.
   * 1.1.3.6. Memories shall be able to contain a story.
   * 1.1.3.7. Memories shall be able to have tags.

* 1.1.4. Search Conditions
   * 1.1.4.1. Users shall be able to search memories based on location.
   * 1.1.4.2. Users shall be able to search memories based on username.
   * 1.1.4.3. Users shall be able to search memories based on a spesific string  
              in stories.
   * 1.1.4.4. Users shall be able to search memories based on the time of the memory.
   * 1.1.4.5. Users shall be able to search memories based on tags.

* 1.1.5. Home Page Requirements

* 1.1.6. Profile Page Requirements

### 1.2. System Requirements

* 1.2.1. Recommendation Requirements
   * 1.2.1.1. System shall recommend memories.
      * 1.2.1.1.1. Recommendations shall be based on likes.
      * 1.2.1.1.2. Recommendations shall be based on location.
      * 1.2.1.1.3. Recommendations shall be based on tags.

## 2. Nonfunctional Requirements

* 2.1. Security
   * 2.1.1. Database system shall be protected.
   * 2.1.2. Privacy of user data shall be protected.
   * 2.1.3. Passwords shall be at least 8 characters long and contain at least one number and one letter.
   * 2.1.4. Passwords shall be stored in encrypted format.

* 2.2 Availability
   * 2.2.1 The application is expected to have a web and mobile (Android) client.
   * 2.2.2 The language of the application shall be in English.
   * 2.2.3 Users shall navigate to every page within the application using at most 3 links.

* 2.3 Annotation
   * 2.3.1 The W3C Web Annotation Data Model shall be used to annotate items.

* 2.4 Performance
   * 2.4.1 The system should be able to respond to requests within 3 second with at least 16 mbit internet speed.