# Requirements

## Glossaries
* **Admin**: A person who can manage other users' sharing and memories on the system.

* **User**: A person who anonymously viewing and searching memories, but can't do any editing.
* **Member**: A person who has an account and logged in, can share memories and can see others' profile pages.
* **Annotation**: Explanatory content attached to an item. A comment or note that is left to a specified part of text or rectangular area of a photo which is relevant to the content.
* **Username**: A specific handle that is unique for each registered user.
* **Password**: A specific sequence of characters that will allow members to access the system.
* **Story**:  It can contain images, videos, audios, texts and it has a specific time (this can be a time interval) and a location (this can be a region).
* **Memory**: Memory is the way users share a post in our app/website. It can contain multiple stories.
* **Profile Page**: A page that is unique to each user where members can see the memories shared by the owner of that profile page.
* **Location**: Location can be a region or can be a path.

## 1.Functional Requirements
	
### 1.1. User Requirements

* **1.1.1. Users**
   * **1.1.1.1.** Users should not be able to like or comment on current memories.
   * **1.1.1.2.** Users should not be able to do annotations on the memories.

* **1.1.2. Login/Logout and Register**
    * **1.1.2.1. Register**
        * **1.1.2.1.1.** Users shall be able to register using email verification system.
        * **1.1.2.1.2.** Registration form contains mandatory fields which are username, 
                   password and e-mail address.
        * **1.1.2.1.3.** Users shall be able to use authenticate with their Facebook accounts while registering.
        * **1.1.2.1.4.** Users shall be able to reset their password by using a link that is sent to their verified email.
    * **1.1.2.2. Login/Logout**
        * **1.1.2.2.1** Members shall be able to login with email address/username and password.
        * **1.1.2.2.2** Members who already logged in shall be able to log out.
        * **1.1.2.2.3** Members shall be able to change his/her password and e-mail.

* **1.1.3. Memory Features**
    * **1.1.3.1.** Members should be able to create and share memories.
    * **1.1.3.2.** Memories consist of stories.
    * **1.1.3.3.** Members shall be able to add location information to stories.
      * **1.1.3.3.1.** Location shall be able to have map support. 
    * **1.1.3.4.** Members shall be able to add time information to stories.
      * **1.1.3.4.1.** Time information shall be able to contain the date or the time interval of the story.
      * **1.1.3.4.2.** Time information shall be able to contain the date that the memory is added to the system.
    * **1.1.3.5.** Members shall be able to add photos to stories.
    * **1.1.3.6.** Members shall be able to add audio to stories.
    * **1.1.3.7.** Members shall be able to add video to stories.
    * **1.1.3.8.** Media are added to stories as attachments.
    * **1.1.3.9.** Members should be able to add tags to memories.

* **1.1.4. Search Conditions**
   * **1.1.4.1.** Users shall be able to search memories based on location.
   * **1.1.4.2.** Users shall be able to search memories based on username.
   * **1.1.4.3.** Users shall be able to search memories based on a specific string  
              in stories.
   * **1.1.4.4.** Users shall be able to search memories based on the times of the memory.
   * **1.1.4.5.** Users shall be able to search memories based on tags.

* **1.1.5. Browse**
   * **1.1.5.1.** Memories shall be listed based on popularity which is determined by comments/likes in homepage.
   * **1.1.5.2.** Memories shall be shown based on a memory location in homepage.
   * **1.1.5.3.** Users can go to a specific location and see all the memories there on the map.

* **1.1.6. Profile**
    * **1.1.6.1.** Profiles are visible to members.
   * **1.1.6.2. Members' own profile**
      * **1.1.6.2.1.** Members shall be able to see a list of memories that he/she liked.
      * **1.1.6.2.2.** Members shall be able to see their posted memories in their profiles.
      * **1.1.6.2.3.** Members should be able to edit his/her memories in their profiles.
      * **1.1.6.2.4.** Members should be able to delete his/her memories in their profiles.
      * **1.1.6.2.5.** Members should be able to edit his/her bio in their profiles.
      * **1.1.6.2.6.** Members should be able to add birthday, gender information(unknown if it is not set), places that they lived to their profiles.
   * **1.1.6.3. Other members' profiles**
      * **1.1.6.3.1.** Members shall be able to see the memories other members posted in their profiles.

* **1.1.7 Feedback**
    * **1.1.7.1.** Members shall be able to leave a comment to a memory.
    * **1.1.7.2.** Members shall be able to like a memory.
    * **1.1.7.2.** Members shall be able to leave an annotation.

* **1.1.8 Annotations**
   * **1.1.8.1.** Members shall be able to add annotation to images in a memory by choosing a rectangular area of the image.
   * **1.1.8.2.** Members shall be able to add annotation to a specified part of a text in a story.
   * **1.1.8.3.** Members shall be able to add annotation to a specified part of a comment in a memory.

### 1.2. System Requirements

* **1.2.1. Recommendation**
   * **1.2.1.1.** System shall recommend memories.
      * **1.2.1.1.1.** Recommendations shall be based on likes.
      * **1.2.1.1.2.** Recommendations shall be based on location.
      * **1.2.1.1.3.** Recommendations shall be based on tags.
      * **1.2.1.1.4.** Recommendations shall be based on the date of the memory.
      * **1.2.1.1.5.** Recommendations shall be based on the story text itself.



## 2. Nonfunctional Requirements

* **2.1. Security**
   * **2.1.1.** Database system shall be protected.
   * **2.1.2.** Privacy of user data shall be protected.
   * **2.1.3.** Passwords shall be at least 8 characters long and contain at least one number and one letter.
   * **2.1.4.** Passwords shall be stored in hashed format.

* **2.2 Availability**
   * **2.2.1.** The application is expected to have a web and mobile (Android) client.
   * **2.2.2.** The language of the application shall be in English.
   * **2.2.3.** Users shall navigate to every page within the application using at most 3 links.

* **2.3 Annotation**
   * **2.3.1.** The annotations must be compliant with The W3C Web Annotation Data Model.

* **2.4 Performance**
   * **2.4.1** The system should be able to respond to requests within 3 seconds with at least 16 Mbit internet speed.