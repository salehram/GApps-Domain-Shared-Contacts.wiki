Formatting the CSV file correctly is very important to get the script to work, 90% from the issues will come because of the CSV file is formatted wrong...

# Used attributes to add contact by Google API
Google API has a set of attributes it uses to fill the contact information, I have listed all of them below:  
`givenName`  
`familyName`  
`fullName`  
`notes`  
`eaddress`  
`displayName`  
`eaddress2`  
`phoneNumber`  
`phoneNumber2`  
`imaddress`  
`city`  
`street`  
`region`  
`postcode`  
`country`  
`formattedAddress`  

I have allowed the script to read all of these attributes and send them in the API request, however in the case of not filling all the attributes with the correct information, it is recommended to fill at least some place holder to avoid null exceptions (just until I manage to fix this by doing validation before passing the data to the API)  

By this, the general formatting for the CSV file should be as follows:  
`givenName,familyName,fullName,notes,eaddress,displayName,eaddress2,phoneNumber,phoneNumber2,imaddress,city,street,region,postcode,country,formattedAddress  `

Please keep in mind the following fields MUST have values and cannot be left empty, otherwise the script will not complete:
`givenName`
`familyName`
`fullName`
`phoneNumber`
`phoneNumber2`
`city`
`street`
`region`
`postcode`

Please note that there should be no headers in the file, so the first row should be the actual data already...  

Once the file is ready, it should be put in the same directory with the script file along with the client_secrets.json file as well.