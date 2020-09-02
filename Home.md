Welcome to the easy-job-application-filler-extension wiki!

# Data Model
The data that is available for use in filling the job applications. 

- NAME: Name
- FIRSTNAME: First Name (for convenience)
- LASTNAME: Last Name (for convenience)
- EMAIL: Email
- PHONE: Phone Number
- CURRENT_COMPANY: Current Company you work at
- SKYPE: Skype ID
- LINKEDIN: LinkedIn ID
- GITHUB: Github Username
- PORTFOLIO: Personal Website
- COVERLETTER: Cover Letter

# Import Data

```
var company = "Twilio";
var job = "Software Developer";
var data = getData({ company, job }, autoFill);

function autoFill(data) {
    console.log(data);
}
```

