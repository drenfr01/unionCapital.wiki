## Locations derived from Events
* Location data *not* is stored separately for each event that is created
* Once an official event (non ad-hoc) is created, that location of the event will be considered 'recognized' 
* To have a location not associated with an event become recognized, partner admins can create a dummy event sometime in the past 


## Ad-Hoc Events
* Users will provide their location through GPS geolocation when submitting an ad-hoc event
* The user's location will be checked against all events in the database 
* If any past or future recognized event has an address within 100 yards of the user's current location, the event will be send to the user's partner admin for approval
* If the above condition is not met, the ad-hoc event will be sent to a super-admin for approval

## Decision Tree
![Decision Tree](https://github.com/drenfr01/unionCapital/blob/master/docs/decision_tree.png)

## Lingering Questions and Ideas
*** Super Admin should see everything in the approval process**
* What is the process through which unrecognized, ad-hoc locations become approved and added to the database?
* Do partnerAdmins have more than one location 'assigned' to them? Or should they then be given all recognized location, ad-hoc events of their members?