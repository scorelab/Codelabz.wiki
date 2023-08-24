This page includes the database design changes in GSoC 23
Find the complete design [here](https://drive.google.com/file/d/171poQbBFT8-sjec5y_tcTExo3VRyGv8S/view?usp=sharing).
## Collections
### cl_user
![image](https://github.com/scorelab/Codelabz/assets/74174769/ba001192-8a30-42bd-8fec-47d4dd4b810d)
* This collection contains user details.
* This collection doesnt store a list of followers or people this user is following but just stores the number of followers and following.
* For the list of people following, we can refer to *user_followers* collection.

### org_users
![image](https://github.com/scorelab/Codelabz/assets/74174769/9886328b-9286-45af-8a0c-f202111410ec)
* This collection resembles to a realation that stores users of an organization with various levels of permissions
* permissions field: array of permissions that a user has
* permissions:
  - 0: reviewer
  - 1: editor
  - 2: admin
  - 3: owner

### org_subscribers:
![image](https://github.com/scorelab/Codelabz/assets/74174769/7ae153f6-ffd3-4d06-a22e-2edd00333cb1)
* This collection resembles to a relation that stores subscribers of an organization.
* Fields:
  - org_handle: handle of the organization
  - uid: unique id of the user document

### user_folloers
![image](https://github.com/scorelab/Codelabz/assets/74174769/1062c954-ab44-4d63-89e7-6114c33709ba)
* This collection resembles to a relation that stores users followers and following.
* Fields (If user1 is following user2, then):
  - followingId: document id of user that is begin followed (user2)
  - followerId: document id of user that is following (user1)

### cl_org_general
![image](https://github.com/scorelab/Codelabz/assets/74174769/a5d5bb73-d4c6-48bb-9958-4d5da9589f8b)
* This collection has details of an organization
* This just has contributors count, feed count and so on but not the list of contributors or feed.
* To get a list of contributors and feed, we can refer *org_users* collection and *tutorials* collection respectively.
* Fields:
  - followerCount: number of subscribers for an organization
  - contributorsCount: number of users with special permission level (look at *org_users* collection)
  - feedCount: number of tutorials under this organization.

### tutorials
![image](https://github.com/scorelab/Codelabz/assets/74174769/d687326a-01cc-44b9-b43a-7defb9310bf2)
* This collection stores all the information about a tutorial
* This collection has a sub-collection to store steps
* Each document under steps has some yjs collections that enables collaborative editing and sanitised HTML (content of that step)
* It has upVotes, downVotes, commentsCount but not the list of users that voted or commented.

### tutorial_likes
![image](https://github.com/scorelab/Codelabz/assets/74174769/544d9764-c873-46db-a9c9-468e407594db)
* This collection stores likes of tutorials.
* Fields:
  - uid: document id of user that liked a tutorial
  - tut_id: document id of the tutorial that was liked
  - value: 1 = like, -1 = dislike, 0 = no like

### comment_likes
![image](https://github.com/scorelab/Codelabz/assets/74174769/9669b12e-5372-406a-8742-c530dc29bfb1)
* This collection stores likes of comments.
* Fields:
  - uid: document id of user that liked a comment
  - comment_id: document id of the comment that was liked
  - value: 1 = like, -1 = dislike, 0 = no like

### cl_comments
![image](https://github.com/scorelab/Codelabz/assets/74174769/bfc336e0-7f95-431c-ada1-9ed223718b92)
* This collection contains comments of tutorials
* Fields:
  - replyTo:
    1. If this is comment for tutorial, it stores tut_id
    2. If this is a reply to other comment, it stores document id of that comment
  - upVotes and downVotes are dount of respective votes.