# Authentication

User authentication is provided by a combination of using 'Bearer' tactic with an JWT (JSON Web Token).

Currently (November 18th/2025), the token lasts for 8 hours. But this is set to change as I continue to develop. 
 - Looking at a '2' Token strategy and how I can use this for the app.

When a user signs in, they are rewarded with the token to attach as a the 'Bearer' value. 

On every API to the Web API (other than sign in), it will decode the JWT to check and see if it's expired, or on the black list. 

A JWT only added on the blacklist when a user "Signs" out.

**Keep in mind this can change as the project goes on, this page will be updated**  