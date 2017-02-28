# API Details
Following are the REST API's and their Description:

## 1. Relationship
1. Relationship API is a static API and doesn't require any session.
2. URL is **http://localhost:5000/relationship**
3. API Return Output in JSON format.
4. Output Format:
{"Relation":{"Mother":{"relationship_id":"5","relationship_name":"Mother"},"Father":{"relationship_name":"Father","relationship_id":"4"},"Mother-In-Law":{"relationship_id":"6","relationship_name":"Mother-In-Law"},"Son":{"relationship_id":"1","relationship_name":"Son"},"Father-In-Law":{"relationship_name":"Father-In-Law","relationship_id":"7"},"Brother":{"relationship_id":"8","relationship_name":"Brother"},"Wife":{"relationship_name":"Wife","relationship_id":"10"},"Daughter":{"relationship_name":"Daughter","relationship_id":"3"},"Sister":{"relationship_id":"9","relationship_name":"Sister"}}}

## 2. CheckUser
1. CheckUser API is to check the existence of User in Database.
2. URL is **http://localhost:5000/:user/:password** Whereas :user and :password are the Parameters
3. Output is in JSON format.
4. This API checks the User in the DB and return the session Key.
5. Sample Output Format:
{"user_Exist":"4QrcOUm6Wau+VuBX8g+IPg"}