# **Hidden location concept (Address & GPS) vs User Facing Location Concept**

## Hidden location concept
* Creation of Event (by Admin) creates & defines hidden location.
* Keep a database of known addresses. 
* Creating events cause locations to be recognized (ex. Create a dummy event 2 months in the past to add a location to database.) 


## User Facing Location
* Users will submit their location when submitting an ad-hoc events
* The unrecognized ad-hoc flag will send their approval to super-admin
* Super-admin can add ad-hoc location to database of accepted locations
* Future ad-hoc events will point to that location



## Lingering Questions and Ideas
*** Super Admin should see everything in the approval process**
* What is the process through which unrecognized, ad-hoc locations become approved and added to the database?
* Do partnerAdmins have more than one location 'assigned' to them? Or should they then be given all recognized location, ad-hoc events of their members?