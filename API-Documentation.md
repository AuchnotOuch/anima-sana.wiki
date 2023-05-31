## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required"
      }
    }
    ```

## CONDITIONS

### Get All Conditions:

Returns all current users conditions.

* Require Authentication: true
* Request:
  * Method: GET
  * URL: /api/conditions
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Conditions": [
       {
         "id": 1,
         "name": "Major Depressive Disorder",
         "description": "Major depressive disorder (MDD), also known as clinical depression, is a mental disorder characterized by at least two weeks of pervasive low mood, low self-esteem, and loss of interest or pleasure in normally enjoyable activities.",
         "impact": "Medium",
         "ownerId": 1,
         "status": "active",
         "createdAt": "2023-05-24 20:20:20" 
        },
       {
         "id": 2,
         "name": "Post Traumatic Stress Disorder",
         "description": "Post-traumatic stress disorder (PTSD) is a mental and behavioral disorder that can develop because of exposure to a traumatic event, such as sexual assault, warfare, traffic collisions, child abuse, domestic violence, or other threats on a person's life. Symptoms may include disturbing thoughts, feelings, or dreams related to the events, mental or physical distress to trauma related cues, attempts to avoid trauma-related cues, alterations in the way a person thinks and feels, and an increase in the fight-or-flight response.",
         "impact": "High",
         "ownerId": 1,
         "status": "active",
         "createdAt": "2023-05-24 20:20:20"
        },
       {
         "id": 3,
         "name": "Generalized Anxiety Disorder",
         "description": "Generalized anxiety disorder (GAD) is a mental and behavioral disorder, specifically an anxiety disorder characterized by excessive, uncontrollable and often irrational worry about events or activities. This worry often interferes with daily functioning, and individuals with GAD are often overly concerned about everyday matters such as health, finances, death, family, relationship concerns, or work difficulties. Symptoms may include excessive worry, restlessness, trouble sleeping, exhaustion, irritability, sweating, and trembling.",
         "impact": "High",
         "ownerId": 1,
         "status": "active",
         "createdAt": "2023-05-24 20:20:20"
        }
      ]
    }
     ```
### Get details of a condition based on id

Returns the details of a condition based on its id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/conditions/:conditionId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
         "id": 2,
         "name": "Post Traumatic Stress Disorder",
         "description": "Post-traumatic stress disorder (PTSD) is a mental and behavioral disorder that can develop because of exposure to a traumatic event, such as sexual assault, warfare, traffic collisions, child abuse, domestic violence, or other threats on a person's life. Symptoms may include disturbing thoughts, feelings, or dreams related to the events, mental or physical distress to trauma related cues, attempts to avoid trauma-related cues, alterations in the way a person thinks and feels, and an increase in the fight-or-flight response.",
         "impact": "High",
         "ownerId": 1,
         "status": "active",
         "Symptoms": [
           {
            "id": 1,
            "name": "Flashback",
            "description": "Today I had to interact with a man who looked exactly like my aggressor, and almost immediately I felt like I was back in the military experiencing my trauma over again. I felt paralyzed, like I couldn't control myself in the present.",
            "severity": 9,
            "conditionId": 2,
            "dateTime": "2023-05-25 12:30:00",
           },
           {
            "id": 2,
            "name": "Horrible nightmare",
            "description": "I woke up screaming in the middle of the night. All I remember is being chased by a group of men in uniform through a parking lot yelling slurs at me and that they were going to kill me",
            "severity": 10,
            "conditionId": 2,
            "dateTime": "2023-05-26 02:35:00",
           }
         ]
    },
    ```
* Error response: Couldn't find a condition with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Condition couldn't be found",
      "statusCode": 404
    }
    ```
### Add a Condition

Adds a condition and returns the new condition.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/conditions
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Psoriasis",
      "description": "Psoriasis is a long-lasting, noncontagious autoimmune disease characterized by raised areas of abnormal skin. These areas are red, pink, or purple, dry, itchy, and scaly. Psoriasis varies in severity from small, localized patches to complete body coverage. Injury to the skin can trigger psoriatic skin changes at that spot, which is known as the Koebner phenomenon.",
      "impact": "Low",
      "status": "Active"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 4,
      "ownerId": 1,
      "name": "Psoriasis",
      "description": "Psoriasis is a long-lasting, noncontagious autoimmune disease characterized by raised areas of abnormal skin. These areas are red, pink, or purple, dry, itchy, and scaly. Psoriasis varies in severity from small, localized patches to complete body coverage. Injury to the skin can trigger psoriatic skin changes at that spot, which is known as the Koebner phenomenon.",
      "impact": "Low",
      "status": "Active",
      "createdAt": "2023-05-26 11:17:34",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required",
        "impact": "Impact level is required",
        "status": "Status of the condition is required"
      }
    }
    ```

### Edit a Condition

Updates and returns the updated condition.

* Require Authentication: true
* Require authorization: Condition must belong to the current user
* Request
  * Method: PUT
  * URL: /api/conditions/:conditionId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "impact": "none",
      "status": "resolved"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 4,
      "ownerId": 1,
      "name": "Psoriasis",
      "description": "Psoriasis is a long-lasting, noncontagious autoimmune disease characterized by raised areas of abnormal skin. These areas are red, pink, or purple, dry, itchy, and scaly. Psoriasis varies in severity from small, localized patches to complete body coverage. Injury to the skin can trigger psoriatic skin changes at that spot, which is known as the Koebner phenomenon.",
      "impact": "none",
      "status": "resolved",
      "createdAt": "2023-05-26 11:17:34",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
         "impact": "Impact level is required",
         "status": "Status of condition is required"
      }
    }
    ```

* Error response: Condition with specified id not found.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Condition couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Condition

Deletes an existing condition.

* Require Authentication: true
* Require proper authorization: Condition must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/conditions/:conditionId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Condition with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Condition couldn't be found",
      "statusCode": 404
    }
    ```

## SYMPTOMS

### Get All Symptoms:

Returns all current users symptoms.

* Require Authentication: true
* Request:
  * Method: GET
  * URL: /api/symptoms
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Symptoms": [
       {
            "id": 1,
            "name": "Flashback",
            "description": "Today I had to interact with a man who looked exactly like my aggressor, and almost immediately I felt like I was back in the military experiencing my trauma over again. I felt paralyzed, like I couldn't control myself in the present.",
            "severity": 9,
            "conditionId": 2,
            "dateTime": "2023-05-25 12:30:00",
           },
           {
            "id": 2,
            "name": "Horrible nightmare",
            "description": "I woke up screaming in the middle of the night. All I remember is being chased by a group of men in uniform through a parking lot yelling slurs at me and that they were going to kill me",
            "severity": 10,
            "conditionId": 2,
            "dateTime": "2023-05-26 02:35:00",
           },
           {
            "id": 3,
            "name": "Dissociation",
            "description": "Today at work I felt like I was viewing everything happening around me outside my body. I felt zombie like and completely withdrawn from what was happening around me. I had some coworker have to snap me out of it. It probably looked like I was spacing out.",
            "severity": 7,
            "conditionId": 1,
            "dateTime": "2023-05-23 13:45:00"
           }
      ]
    }
     ```
### Get details of a symptom based on id

Returns the details of a symptom based on its id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/symptoms/:symptomId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
        "id": 1,
        "name": "Flashback",
        "description": "Today I had to interact with a man who looked exactly like my aggressor, and almost immediately I felt like I was back in the military experiencing my trauma over again. I felt paralyzed, like I couldn't control myself in the present.",
        "severity": 9,
        "conditionId": 2,
        "dateTime": "2023-05-25 12:30:00",
        "Condition": {
                       "id": 2,
                       "name": "Post Traumatic Stress Disorder",
                       "description": "Post-traumatic stress disorder (PTSD) is a mental and behavioral disorder that can develop because of exposure to a traumatic event, such as sexual assault, warfare, traffic collisions, child abuse, domestic violence, or other threats on a person's life. Symptoms may include disturbing thoughts, feelings, or dreams related to the events, mental or physical distress to trauma related cues, attempts to avoid trauma-related cues, alterations in the way a person thinks and feels, and an increase in the fight-or-flight response.",
                       "impact": "High",
                       "ownerId": 1,
                       "status": "active"
        }
      }
    ```
* Error response: Couldn't find a symptom with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Symptom couldn't be found",
      "statusCode": 404
    }
    ```
### Add a Symptom

Adds a symptom and returns the new symptom.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/symptoms
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Suicidal thoughts",
      "description": "I've been thinking a lot about killing myself. I have no plan or desire to kill myself, but I do think about how much better it would be if I just didn't exist, especially in a world that doesn't feel compatible with me.",
      "severity": "8",
      "conditionId": "1",
      "dateTime": "2023-05-25 07:30:00",
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 4
      "name": "Suicidal thoughts",
      "description": "I've been thinking a lot about killing myself. I have no plan or desire to kill myself, but I do think about how much better it would be if I just didn't exist.",
      "severity": "8",
      "conditionId": "1",
      "dateTime": "2023-05-25 07:30:00",
      "Condition": {
                     "id": 1,
                     "name": "Major Depressive Disorder",
                     "description": "Major depressive disorder (MDD), also known as clinical depression, is a mental disorder characterized by at least two weeks of pervasive low mood, low self-esteem, and loss of interest or pleasure in normally enjoyable activities.",
                     "impact": "Medium",
                     "ownerId": 1,
                     "status": "active",
                     "createdAt": "2023-05-24 20:20:20" 
     }
    
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required",
        "severity": "Severity of the symptom is required",
        "conditionId": "The condition this symptom is related to is required",
        "dateTime": "The date and time the symptom started is required"
      }
    }
    ```

### Edit a Symptom

Updates and returns the updated symptom.

* Require Authentication: true
* Require authorization: Symptom must belong to the current user
* Request
  * Method: PUT
  * URL: /api/symptoms/:symptomId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Suicidal thoughts",
      "description": "I've been thinking a lot about killing myself. I have no plan or desire to kill myself, but I do think about how much better it would be if I just didn't exist.",
      "severity": 10,
      "dateTime": "2023-05-25 07:30:00",
      "conditionId": 1
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 4
      "name": "Suicidal thoughts",
      "description": "I've been thinking a lot about killing myself. I have no plan or desire to kill myself, but I do think about how much better it would be if I just didn't exist.",
      "severity": "10",
      "conditionId": "1",
      "dateTime": "2023-05-25 07:30:00",
      "Condition": {
                     "id": 1,
                     "name": "Major Depressive Disorder",
                     "description": "Major depressive disorder (MDD), also known as clinical depression, is a mental disorder characterized by at least two weeks of pervasive low mood, low self-esteem, and loss of interest or pleasure in normally enjoyable activities.",
                     "impact": "Medium",
                     "ownerId": 1,
                     "status": "active",
                     "createdAt": "2023-05-24 20:20:20" 
     }
    
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required",
        "severity": "Severity of the symptom is required",
        "conditionId": "The condition this symptom is related to is required",
        "dateTime": "The date and time the symptom started is required"
      }
    }
    ```

* Error response: Symptom with specified id not found.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Symptom couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Symptom

Deletes an existing symptom.

* Require Authentication: true
* Require proper authorization: Symptom must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/symptoms/:symptomId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Symptom with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Symptom couldn't be found",
      "statusCode": 404
    }
    ```

## JOURNAL ENTRIES

### Get All Entries:

Returns all current users journal entries.

* Require Authentication: true
* Request:
  * Method: GET
  * URL: /api/entries
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Entries": [
       {
            "id": 1,
            "title": "Tough Day",
            "body": "Having major depressive disorder is like walking through life in a heavy fog, even on a day that should be clear. Today, it felt as if a leaden blanket had enveloped me, every movement a monumental effort. My energy was sapped, my motivation lost in a sea of desolation. Nothing seemed to hold any pleasure or meaning. The simplest tasks, like getting out of bed or preparing a meal, became Herculean challenges. The world outside seemed to spin at its usual pace, but I felt stuck, locked in my own gloomy world. Conversations felt like distant echoes, smiles from others looked more like strained grimaces. A feeling of pervasive sadness dominated every thought. I was not just in the grip of a bad mood; it was as if my capacity to experience joy had been amputated.",
            "ownerId": 1,
            "visibility": "hidden",
            "createdAt": "2023-05-25 12:30:00",
           },
           {
            "id": 2,
            "title": "Skipping Leg Day Today",
            "body": "A brutal flare-up of psoriasis ignited my legs today. Walking felt like stepping on shards of glass, every stride echoing with stinging discomfort. The patches were as crimson as embers, raw and itchy, the skin taut and crinkled like burnt parchment. Each bend of the knee was a grimace-inducing chore, the inflamed skin protesting loudly. Even the brush of fabric against the lesions was unbearable, like an unwelcome grating. I felt the aridness extend, the scales thickening, turning into silver plaques. The day was an uncomfortable dance between trying to move and yearning for respite, a painful battle against my own skin.",
            "ownerId": 1,
            "visibility": "public",
            "createdAt": "2023-05-26 02:35:00",
           }
      ]
    }
     ```
### Get details of an entry based on id

Returns the details of an entry based on its id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/entries/:entryId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      
        {
            "id": 1,
            "title": "Tough Day",
            "body": "Having major depressive disorder is like walking through life in a heavy fog, even on a day that should be clear. Today, it felt as if a leaden blanket had enveloped me, every movement a monumental effort. My energy was sapped, my motivation lost in a sea of desolation. Nothing seemed to hold any pleasure or meaning. The simplest tasks, like getting out of bed or preparing a meal, became Herculean challenges. The world outside seemed to spin at its usual pace, but I felt stuck, locked in my own gloomy world. Conversations felt like distant echoes, smiles from others looked more like strained grimaces. A feeling of pervasive sadness dominated every thought. I was not just in the grip of a bad mood; it was as if my capacity to experience joy had been amputated.",
            "ownerId": 1,
            "visibility": "hidden",
            "createdAt": "2023-05-25 12:30:00"
        }
    ```

* Error response: Couldn't find an entry with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Entry couldn't be found",
      "statusCode": 404
    }
    ```
### Add a Symptom

Adds an entry and returns the new entry.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/entries
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "title": "Grocery Shopping Gone Wrong",
      "body": "Grocery shopping turned scary today. My PTSD kicked in and every man in the store became a potential threat. I was hyper-vigilant, on edge. I watched their every move, trying to predict any signs of danger. Were they looking at me? Were their intentions harmful? My heart pounded like a drum, a cold sweat ran down my back. Even picking out vegetables felt like a high-risk task. The simple act of being in public transformed into a battle of fear and paranoia. I just wanted to feel safe, but my mind wouldn't let me. The grocery store was a battlefield today.",
      "visibility": "hidden"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 3,
      "title": "Grocery Shopping Gone Wrong",
      "body": "Grocery shopping turned scary today. My PTSD kicked in and every man in the store became a potential threat. I was hyper-vigilant, on edge. I watched their every move, trying to predict any signs of danger. Were they looking at me? Were their intentions harmful? My heart pounded like a drum, a cold sweat ran down my back. Even picking out vegetables felt like a high-risk task. The simple act of being in public transformed into a battle of fear and paranoia. I just wanted to feel safe, but my mind wouldn't let me. The grocery store was a battlefield today.",
      "visibility": "hidden",
      "ownerId": 1,
      "createdAt": "2023-05-24 20:22:53"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "title": "A title must be provided",
        "body": "A body must be provided",
        "visibility": "Visibility must be set for entry"
      }
    }
    ```

### Edit an Entry

Updates and returns the updated entry.

* Require Authentication: true
* Require authorization: Entry must belong to the current user
* Request
  * Method: PUT
  * URL: /api/entries/:entryId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "title": "Grocery Shopping Gone Wrong",
      "body": "Grocery shopping turned scary today. My PTSD kicked in and every man in the store became a potential threat. I was hyper-vigilant, on edge. I watched their every move, trying to predict any signs of danger. Were they looking at me? Were their intentions harmful? My heart pounded like a drum, a cold sweat ran down my back. Even picking out vegetables felt like a high-risk task. The simple act of being in public transformed into a battle of fear and paranoia. I just wanted to feel safe, but my mind wouldn't let me. The grocery store was a battlefield today.",
      "visibility": "hidden",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 3,
      "title": "Grocery Shopping Gone Wrong",
      "body": "Grocery shopping turned scary today. My PTSD kicked in and every man in the store became a potential threat. I was hyper-vigilant, on edge. I watched their every move, trying to predict any signs of danger. Were they looking at me? Were their intentions harmful? My heart pounded like a drum, a cold sweat ran down my back. Even picking out vegetables felt like a high-risk task. The simple act of being in public transformed into a battle of fear and paranoia. I just wanted to feel safe, but my mind wouldn't let me. The grocery store was a battlefield today.",
      "visibility": "hidden",
      "ownerId": 1,
      "createdAt": "2023-05-24 20:22:53"
      "updatedAt": "2023-05-25 20:22:53"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "title": "A title must be provided",
        "body": "A body must be provided",
        "visibility": "Visibility must be set for entry"
    }
    ```

* Error response: Entry with specified id not found.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Entry couldn't be found",
      "statusCode": 404
    }
    ```

### Delete an Entry

Deletes an existing entry.

* Require Authentication: true
* Require proper authorization: Entry must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/entries/:entryId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find an Entry with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Entry couldn't be found",
      "statusCode": 404
    }

    ```

## SPACES

### Get All Spaces for Current user

Returns all the spaces the current user is a member of.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/spaces/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Spaces": [
        {
         "id": 1,
         "name": "Alcoholics with PTSD Support Space",
         "description": "A community for anyone struggling with alcoholism brought on by trauma",
         "ownerId": 1,
         "visibility": "hidden",
         "createdAt": "2023-05-22 12:00:01"
        },
        {
         "id": 2,
         "name": "LGBTQ+ Trauma Survivors",
         "description": "A space for LGBTQ+ individuals struggling with PTSD to come together and support one another",
         "ownerId": 2,
         "visibility": "public",
         "createdAt": "2023-05-22 12:00:01"
        }
      ]
    }
    ```
### Get all Spaces

Returns all spaces

* Requires Authentication: false
* Request
  * Method: GET
  * URL: /api/spaces
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: 

    ```json
    {
      "Spaces": [
        {
         "id": 1,
         "name": "Living With Psoriasis",
         "description": "A community for anyone struggling with the autoimmune disease Psoriasis to come together and support each other",
         "ownerId": 2,
         "visibility": "public",
         "createdAt": "2023-05-22 12:00:01"
        },
        {
         "id": 2,
         "name": "LGBTQ+ Trauma Survivors",
         "description": "A space for LGBTQ+ individuals struggling with PTSD to come together and support one another",
         "ownerId": 2,
         "visibility": "public",
         "createdAt": "2023-05-22 12:00:01"
        }
      ]
    }
    ```

### Get Space Information Based on a Space's id

Returns the information about a Space specified by id

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/spaces/:spaceId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
      {
         "id": 1,
         "name": "Alcoholics with PTSD Support Space",
         "description": "A community for anyone struggling with alcoholism brought on by trauma",
         "ownerId": 1,
         "visibility": "hidden",
         "createdAt": "2023-05-22 12:00:01"
        }
    ```
### Create a new space

Creates a new space for other members to join

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/spaces
  * Body:
    ```json
       {
        "name": "Alcoholics with PTSD Support Space",
        "description": "A community for anyone struggling with alcoholism brought on by trauma",
        "visibility": "hidden",
       }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: 
    ```json
      {
         "id": 1,
         "name": "Alcoholics with PTSD Support Space",
         "description": "A community for anyone struggling with alcoholism brought on by trauma",
         "ownerId": 1,
         "visibility": "hidden",
         "createdAt": "2023-05-22 12:00:01"
        }
    ```
### Edit a space

Edits a space's name, description, or visibility using the space id. 

* Require Authentication: true
* Require Authorization: true ( only owner of space can edit )
* Request
  * Method: PUT
  * URL: /api/spaces/:spaceId
  * Body:
    ```json
       {
        "name": "Alcoholics with PTSD Support Space",
        "description": "A community for anyone struggling with alcoholism brought on by trauma",
        "visibility": "public",
       }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: 
    ```json
      {
         "id": 1,
         "name": "Alcoholics with PTSD Support Space",
         "description": "A community for anyone struggling with alcoholism brought on by trauma",
         "ownerId": 1,
         "visibility": "public",
         "createdAt": "2023-05-22 12:00:01"
        }
    ```

### Delete a space

Deletes a space based on the space id

* Require Authentication: true
* Require Authorization: true ( only owner of space can delete )
* Request
  * Method: DELETE
  * URL: /api/spaces/:spaceId
  * Body: none
   
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: 
     ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a space with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Space couldn't be found",
      "statusCode": 404
    }

    ```
