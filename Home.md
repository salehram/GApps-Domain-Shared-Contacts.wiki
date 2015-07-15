Welcome to the Add-GSharedContacts wiki!

## Preparing/installing the prerequisites
* [cURL installation on Fedora/Ubuntu](https://github.com/salehram/Add-GSharedContacts/wiki/cURL-installation-on-Fedora-Ubuntu)
* [jq installation on Fedora/Ubuntu](https://github.com/salehram/Add-GSharedContacts/wiki/jq-installation-on-Fedora-Ubuntu)
* [Generating client_secrets.json file](https://github.com/salehram/Add-GSharedContacts/wiki/Generating-client_secrets.json-file)
* [CSV file formatting](https://github.com/salehram/Add-GSharedContacts/wiki/CSV-file-formatting)

### Notes about the output files of the script
In order for the JSON data to be processed easily, the script will create 3 temporary files in the directory where it started, these files are:
* **tempToken.json**: this file holds the complete JSON response that came from Google API servers, which then get used in the script by jq to extract the information we want from it.
* **token.json**: this file will store the actual line from the JSON which holds the token data, then we will process it again with jq to get the actual token itself, to be put in the requests that will go to the API.
* **newContact.temp**: this file will be used to store the full result of each contact adding operation, then we will check it to look for any results that are not "HTTP/1.1 201 Created", this will be used as an error detection method (might change later).

All these files should be deleted automatically once the script has completed successfully, but in case there was an error or a failure in the script before it reaches the final stage where it deletes these files, then it is safe to manually delete them.
