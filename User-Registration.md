## How do I configure the user registration workflow.
The User registration is managed by the following components:

**UserSignup**

This is the main component that handles the render and the flow of the user registration process. The registration process is managed in the state while the user steps through the various steps. Once the user is finished they will review and submit there information. At this point the information will be saved to the database along with there username and password.

The form is automated in the since that all you have to do is configure the fields and there values in the **registration.js** file. This will allow easy scaleability of the form as more information is desired. The registration.js allows for you to determine which fields are required.