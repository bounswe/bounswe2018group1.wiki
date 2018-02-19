# Requirements

## Glossaries
* **Admin**: A person who can manage other users' sharing and memories on the system.
* **Unregistered User**: A person who anonymously viewing and searching memories, but can't do any editing.
* **Registered User**: A person who has an account, can share memories and can see others' profiles.
* **Annotation**: Explanatory content attached to an item. A comment or note that is left to a specified part of a memory which is relevant with the content.
* **Username**: A specific handle that is uniqe for each registered user.
* **Password**: A specific sequence of characters that will allow registered users to access to the system.
* **Memory**: A post that may contain photos, videos, audios and text stories.

## 1.Functional Requirements
	
### 1.1. User Requirements
* 1.1.1. Unregistered Userss
   * 1.1.1.1. Register: Unregistered users shall be able to register to the system.
      * 1.1.1.1.1. Registration form contains mandatory fields which are username, 
                   password and e-mail address
         * 1.1.1.1.2. Unregistered Users shall be able to use authenticate with their Facebook accounts while registering.
* 1.1.2. Registered Users
   * 1.1.2.1. Users shall be able to login
   * 1.1.2.2. Users shall be able to share memories
      * 1.1.2.2.1. Memories shall have a location information
      * 1.1.2.2.2. Memories shall have a time information
      * 1.1.2.2.3. Memories shall be able to contain photos
      * 1.1.2.2.4. Memories shall be able to contain audio
      * 1.1.2.2.5. Memories shall be able to contain a video
      * 1.1.2.2.6. Memories shall be able to contain a story
   * 1.1.2.3. Users shall be able to search in memories
      * 1.1.2.3.1. Users shall be able to search memories based on location
      * 1.1.2.3.2. Users shall be able to search memories based on username
      * 1.1.2.3.3. Users shall be able to search memories based on a spesific string 
                   in stories
   * 1.1.2.4. Users shall be able to change his/hers password and e-mail
   * 1.1.2.5. Users shall be able to leave a comment to a memory
   * 1.1.2.6. Users shall be able to like a memory
   * 1.1.2.7. Users shall be able to see his/hers memories
      * 1.1.2.7.1. Users should be able to edit his/hers memories
      * 1.1.2.7.2. Users should be able to delete his/hers memories
   * 1.1.2.8. Users shall be able to add annotations to the images of the memories
	
### 1.2. System Requirements
* 1.2.1. Memory Requirements
   * 1.2.1.1. A memory shall have a title
   * 1.2.1.2. A memory shall have a location
   * 1.2.1.3. W3C shall be used to store annotations
   * 1.2.1.4. System shall recommend users
   * 1.2.1.5. System shall recommend memories

## 2. Nonfunctional Requirements
* 2.1 Security
   * 2.1.1 Database system shall be protected.
   * 2.1.2 Privacy of user data shall be protected.

* 2.2 Availability
   * 2.2.1 The application is expected to have a web and mobile (Android) client.
   * 2.2.2 The language of the application shall be in English.
   * 2.2.3 Users shall navigate to every page within the application using at most 3 links.
   * 2.2.4 The system shall have both Android and Web versions.
* 2.3 Annotation
   * 2.3.1 The W3C Web Annotation Data Model shall be used to annotate items.
* 2.4 Performance
   * 2.4.1 The system should be able to respond to requests within 5 second.