## Conditions

### Add Condition

* As a logged in user, I want to be able to add any mental or medical condition to my profile:
  * On the `/conditions/new` route:
    * I can select a condition from a drop down list.
      * So I can begin to track my progress with healing and managing life with my condition.

### View Conditions

* As a logged in user, I want to be able to view all current conditions I am managing on my profile:
  * On the `/conditions` route:
    * I can see all current conditions I've chosen to track and manage and their status
      * So I can easily see and navigate to any condition currently being managed.

### Remove Condition

* As a logged in user, I want to be able to remove a mental or medical condition from my profile:
  * On the `/conditions/:conditionId/delete` route:
    * I can easily remove a condition from my profile.
      * So I can remove a condition I no longer want to track and manage.

## Symptoms

### Add Symptoms 

* As a logged in user, I want to be able to add any symptoms I'm currently experiencing for a condition:
  * On the `/conditions/:conditionId/symptoms` route:
    * I can easily add symptoms for a condition to my profile, including the latest instance, severity, and impact level.
      * So I can track the symptoms I'm experiencing to better manage my health

### View Symptoms

* As a logged in user, I want to be able to view all current symptoms related to a condition:
  * On the `/conditions/:conditionId/symptoms` route:
    * I can view all current symptoms for a condition, including the severity and impact level.
      * So I can see the extent of a condition's impact on my health.

### Remove Symptoms

* As a logged in user, I want to be able to remove a symptom related to a condition:
  * On the `/symptoms/:symptomId/delete` route:
    * I can easily remove a symptom from a condition.
      * So I can remove a symptom that no longer presents itself for a condition I have

### Edit Symptoms

* As a logged in user, I want to be able to edit any symptoms related to a condition:
  * On the `/symptoms/:symptomId/edit` route:
    * I can easily edit a symptom for a condition.
      * So I can edit the severity or impact level of the symptom to maintain an accurate understanding of my condition

## Journal Entries

### Add entry

* As a logged in user, I want to be able to add journal entries documenting my health journey:
  * On the `/journal/entries/add` route:
    * I can easily add a journal entry that is either public or private, connected/unconnected with any conditions
      * So I can document my overall journey with my health and see how I have progressed

### View entries

* As a logged in user, I want to be able to view my journal entries or the journal entries of people I follow that have made entries public:
  * On the `/journal/:journalId` route:
    * I can view all of my journal entires or the journal entires of others that allow it
      * So I can see my entire health journey documented to see my progress or to be inspired by other's health journeys

### Edit entry

* As a logged in user, I want to be able to edit any previous journal entries:
  * On the `/entries/:entryId/edit` route:
    * I can edit a previous journey entry at my discretion
      * So I can add, remove, or update anything about an entry I'd like

### Delete entry

* As a logged in user, I want to be able to delete any previous journal entries:
  * On the `/entries/:entryId/delete` route:
    * I can simply remove an entry from my journal
      * So I can have complete control over what I want to have in my journal 

## Spaces

### Create Space

* As a logged in user, I want to be able to create a space for other members to join:
  * On the `/spaces/new` route:
    * I can create a new space, including its visibility, and who/how a member can join
      * So I can create customized safe spaces for members to commune with one another and support each other through their health journey

### View Spaces

* As a logged in user, I want to be able to view spaces I've created or joined:
  * On the `/spaces` route:
    * I can see all my current spaces and any updates in those spaces
      * So I can easily navigate to any spaces and see updates from members with similar health journeys to mine

### Edit Space

* As a logged in user, I want to be able to edit a space I've created:
  * On the `/spaces/:spaceId/edit` route:
    * I can edit any information about a space I've created, like visibility, membership requirements/management, or passing ownership to another member
      * So I can easily manage a space that I have created

## Posts

### Add Post

* As a logged in user, I want to be able to make a text or image post to any space I belong to:
  * On the `/spaces/:spaceId/posts/new` route:
    * I can submit a new text or image post in an easy form
      * So I can share information and connect with other members of a space

### View Posts

* As a logged in user and member of a space, I want to be able to see all posts for that space:
 * On the `/spaces/:spaceId/posts` route:
   * I can see all recent and past posts made to the space by all members
    * So I can stay up to date on what the members are talking about in the space

### Edit Post

* As a logged in user, I want to be able to edit any post I've made in a space:
  * On the `/posts/:postId/edit` route:
    * I want to be able to easily edit a previous post I've made:
      * So that I can make changes to my posts as I see fit, like spelling or grammar mistakes.

### Delete Post

* As a logged in user, I want to be able to delete any post I've made in any space:
  * On the `/posts/:postId/delete` route:
    * I want to be able to easily delete a previous post I've made:
      * So that I can remove anything I've posted that I want to.

## Comments

### Add Comment

 * As a logged in user, I want to be able to add a comment to any post in a space:
  * On the `/posts/:postId/comments` route:
    * I can easily submit a comment in a form.
      * So I can provide input and join a conversation on a post another member has posted

### View Comments

* As a logged in user, I want to be able to view all comments for a post in a space:
  * On the `/posts/:postId/comments` route:
    * I can see all comments for a post.
      * So I can see the activity and conversation happening for a particular post

### Edit Comment

* As a logged in user, I want to be able to edit any comment I've made on a post in a space:
  * On the `/comments/:commentId/edit` route:
    * I can easily edit a comment in a simple form
      * So I can fix any errors or add more to a comment

### Delete Comment

* As a logged in user, I want to be able to delete any comment I've made on a post:
  * On the `/comments/:commentId/delete` route:
    * I can easily delete a comment I've made with a simple click
      * So I have complete control over what I want to share with others via comments

