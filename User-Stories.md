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

## Logs

## Spaces