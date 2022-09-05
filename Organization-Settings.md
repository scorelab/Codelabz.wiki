![Screenshot 2022-09-01 100219](https://user-images.githubusercontent.com/73013838/187831960-14eb721d-8a0e-410f-8534-29d863603ba7.png)

### Component Path
``` src\components\Organization\index.js ```

### Use
Used to Edit/Update the Organization Information.



### Tabs

Located in  ``` src\components\Organization\pages\*.js ```

1. **General**
   Updates the general information about the organization such as
   1. Name
   2. Website url
   3. Profile
   4. Description
   
    *The profile image is a square image that is used to represent the organization.*

    Any Change in the field will be automatically updated in firestore using ``` useDebounceCallback ``` function

    _Edit Profile Component_ - ``` src\components\Profile\ChangeProfile\ChangeProfile.js ```

2. **Users**

   This displays the Admins and Contributors in the organization and allows the admin to add / remove the users.

   _Firebase integration has not been implemented yet_

3. **Password**
   
   Updates the password for the organization

   _Firebase integration has not been implemented yet_

4. **Social Media**

   Links the Codelabz Organization to their social media accounts.

   _Firebase integration has not been implemented yet_