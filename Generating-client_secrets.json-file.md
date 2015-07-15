In order for the script to work, it has to authenticate with Google servers, this is being done using the client_secrets.json file, which can be obtained from the developers console.  

# How to get client_secrets.json file
* To to the developers console: (https://console.developers.google.com/project)
* Login with the super admin account of your Google apps domain
* Create a new project, and name it something will make you recognize it in the future
* In the new project properties, go to **APIs & Auth** page
* Find and enable **Admin SDK** and **Contacts API**, which are in the **Google Apps APIs** group
* Go to **Consent screen** and fill the required email and application name information
* Go to **Credentials** page and create a new Client ID
* Select the **Application type** as **Installed application**, and the **Installed application type** to **Other**, then create the new Client ID
* Once the Client ID created, click on **Download JSON** button and save the file in the same location as the script file, and rename it to **client_secrets.json**
* You should be now able to start the script and authenticate with Google servers
