# API Details
Following are the REST API's and their Description:

## 1. Relationship API
1. Relationship API is a static API and doesn't require any session.
2. URL is **http://localhost:5000/relationship**
3. API Return Output in JSON format.
4. Output Format:
{"Relation":{"Mother":{"relationship_id":"5","relationship_name":"Mother"},"Father":{"relationship_name":"Father","relationship_id":"4"},"Mother-In-Law":{"relationship_id":"6","relationship_name":"Mother-In-Law"},"Son":{"relationship_id":"1","relationship_name":"Son"},"Father-In-Law":{"relationship_name":"Father-In-Law","relationship_id":"7"},"Brother":{"relationship_id":"8","relationship_name":"Brother"},"Wife":{"relationship_name":"Wife","relationship_id":"10"},"Daughter":{"relationship_name":"Daughter","relationship_id":"3"},"Sister":{"relationship_id":"9","relationship_name":"Sister"}}}

## 2. CheckUser API
1. CheckUser API is to check the existence of User in Database.
2. URL is **http://localhost:5000/:user/:password** Whereas user and: password are the Parameters
3. The output is in JSON format.
4. This API checks the User in the DB and return the Session Key.
5. Sample Output Format:
{"user_Exist":"4QrcOUm6Wau+VuBX8g+IPg"}

## 3. Add Family Profile API
API to add Family Member: **http://localhost:5000/family/kukreti.ashutosh@gmail.com/Foo&&Kukreti&M&2015-04-25&B+&3&40&&1**
* kukreti.ashutosh@gmail.com is the username
* Foo is the first name of the Family Member & is the Separator
* Middle Name is Optional hence it is kept as blank.
* Kukreti is the Last Name of the Family Member
* M is the gender of the family Member
* 2015-04-25 is the date of birth. 
* To reduce the load on backend, Application must need to validate the format of the date of birth
* User will only be able to enter the valid date, it should be checked at the front end.
* B+ is the blood group
* Weight is 3 (in KG)
* 40 is the height is cm
* From Add family Member Screen, User can add the Family Member.
* User needs to update all the Details of the Family Member.
API to Get the relationship ID of the Member: http://localhost:5000/relationship
When the User clicks on Save button:
If the age of the Member is greater than there must be few questions will be asked to the users.
Questions are like true and false. And All the Questions will be asked on the one screen.
And the results of the Answers will be sent to the backend API and the answers are saved in the DB.
If the user cancels the screen then Profile will be created but it is deactivated in the Front End.
When the Family Member is added in the Application, Back End API will return the certain set of information to the Application in  JSON format which includes the age of the Added Family Member:
Value of Age will be returned as 1W, 2W, 3W (W stands for Weeks)
If the age of the member is less than one week then API will return in days.
If the age of the member is less than or equal to 2 Years API will return the age in months like 10M, 12M (M Stands for Months).
There are certain age groups:
19-26, 27-49, 50-59, 60-64, greater than 65 
If the age belongs to this group, then the application must send the String mentioned above. For Ex- if the age of the member is 21, it means to calculate the Current Schedule, it must send ‘19-26’ to the backend to get the current dew Vaccinations.

## 4. Get Family Profile API
API to get Family Member: **http://localhost:5000/family/xxxx@gmail.com/id**

* kukreti.ashutosh@gmail.com is user
* id is the user login ID
* Only return value in JSON format if the user session is valid.
* Get the Relationship between User and Family

`* This API will be used by User to reset the password.
* URL **http://domain_name:5000/forgotpassword/:user/reset_password**
* Request Type: POST
* :user is the Username. While Querying the API replace :user with xxxx@yourmail.com
* When this API is called, the Verification code is generated and send the user's mail ID.
* Output:
{"fp_message":"New Password is sent to your registered Email ID.","verification_Code":9441}

## New User API

* **Description**: API Will be used to create New User.
* **URL:** http://localhost:5000/login/newuser/:user/:password    
    :User -> User Email ID    
    :key: -> User's Password
* Once the API is called, New User account is created and sends Verification Mail to the user.

## Get User Profile API

* **Description**: This will get the user profile details from the database.
* **URL**: http://localhost:5000/vCare/userProfile/:user
   :User -> Email ID of the User

## Update Password in DB
* **Description**: API will update the User Password
* **URL:** http://localhost:5000/updatePassword/:user/:code/:pass1/:pass2
     Request Type: Post
    :user -> User Email ID
    :pass1 -> Password Entered By User
    :pass2 -> Password Confirmation By User 
## Update User Profile
* **Description**: API will update the user profile
* **URL** http://localhost:5000/vCare/updateUserProfile/:user/:values
   :user -> User Email ID
   :values -> Array of values to be updated.

## Get Details of all the Family Members for Particular User

* **Description**: API will return the details of all the family members for particular User.
* **URL** http://localhost:5000/family/allmember/username/
* Request Type is Get.
* 1. First Columns is family_profile_id
  2. Second Columns is first_name
  3. The third Column is middle_name 
  4. The fourth Column is last_name
  5. Fifth Column is dob.
  6. Sixth Column is gender
  7. The Seventh Column is blood_group
  8. Eighth Column is weight
  9. Ninth Column is height 
  10. The Ninth Column is aadhar_card
  11. The eleventh Column is age

## Reset User Password
* **Description**: API will Send Verification Code to registered Email ID.
* **URL** http://localhost:5000/forgotpassword/:user/reset_password
* Request Type is Post.
* user --> username
* Second Step is to update the User Password in the database
* *Description**: API will Reset the Password.
* **URL** http://localhost:5000/updatePassword/:user/:code/:pass1/:pass2
* Request Type is Post.

## QuestionSubmit API
* **Description**: API will submit the Question from the User
* **URL** http://localhost:5000/:user/:SessionID/:memberId/:values
* Request Type --> POST
* user -> username
* SessionID -> Login Session ID
* memberID -> Family Member ID
* values -> 1&2&0&1&1&0

## Enable Features for Family Member
* ** Description**: API will enable the Features for the Family Member ID
* **URL** : http://localhost:5000/vCare/enableVCSchedule/:user/:session/:type/:memberid/:value'
* Request Type : POST
* #----------------------------------------#
# Enable Vaccination Schedule for Member #
# :user     --> User Name (Email ID)     #
# :session  --> Session ID of the User   #
# :memberid --> Family Member ID         #
# :type     --> vaccination or growth    #
#               development              #
# :value    --> 0,1 or 2                 #
#               0 -> Disable             #
#               1 -> Enable              #
#               2 -> Not Applicable      #
#----------------------------------------#
