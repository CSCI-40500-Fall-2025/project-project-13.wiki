
1. [Example 1](https://github.com/CSCI-40500-Fall-2025/project-project-13/blob/eec42a8dcd6e6e7dcbe72fcfc06315256d8243bf/backend/app/routes/auth/endpoints.py#L19-L34)
This example shows the /login endpoint the frontend uses to first authenticate a user. Lines 21 to 25 make sure the user has provided their login information. From line 25 onward we query the database to make sure a user with the provided credentials (email) exists. Later, if there is a user using the same account found through the email to verify the inputted password. In any example where the given data is inconsistent with the database we return an error message to the client. 

2. [Example 2](https://github.com/CSCI-40500-Fall-2025/project-project-13/blob/eec42a8dcd6e6e7dcbe72fcfc06315256d8243bf/backend/app/routes/auth/endpoints.py#L74-L80)
In this example we're looking at the /signup endpoint where users first make an account to use the services of the backend. We first check if the user provided valid fields and if their empty. If this passes we query the database for an account with the email provided by the user. If an account exists with this email already, we send an error message back to the user to prevent duplicate accounts for one email/user. 

3.  [text](https://github.com/CSCI-40500-Fall-2025/project-project-13/blob/eec42a8dcd6e6e7dcbe72fcfc06315256d8243bf/backend/app/app.py#L60-L62)
This endpoint is meant to query the database based on a search query the user provided. Here we check if the user provided any query to make sure unnecessary/bad queries are not answered.