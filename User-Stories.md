## Final Event/Location Logic

* Everything handled through Events
* When partnerAdmin / super Admin creates event, it's "recognized location"
* if user checks within X meters from a recognized location, approval is routed to partner admin
* if their further away, or geolocation fails, routed to super admin
* if partner admin wants to create "recognized location", e.g. a park, they can create a dummy event in the past at that location
* for 2.0, we need to figure out how to more gracefully handle this

There are 6 possible use cases for a member who is searching for and tracking events. Based upon the case, Members will use either the Check-In Screen or the Calendar Function.

## Check-In Screen Use Cases

***1. A Person who is checking in at an actual event ***
* (Recognized location, Recognized Current Event)
* Similar to a "Punch-Card", there is no approval needed

**2. A Person who is checking into an ad-hoc event at a recognized location**
* (Recognized location, Non-recognized Event)
* Member uploads photo and details, Requires Partner Admin approval

**3. A Person who is checking into an ad-hoc event at an unrecognized location**
* (Unrecognized location, Non-recognized Event)
* Member uploads photo and details(including date?), Requires Super Admin approval

## Calendar Screen Use Cases


**1. A Person who is checking in for a past event**
* (Unrecognized location, Recognized Past Event)
* Partners will delineate which documents they require as proof- possibly allowing partners to add their own docs?

**2. Person who is RSVP-ing to a future event**
* (location N/A, Recognized Future Event)
* These events will shoot straight to the top of the check-in screen at the actual event date?

**3. Person who wants to plan their week- just wants to view the calendar**
* (location N/A, Event N/A)

### Other Calendar thoughts
* The calendar default will be + 1 week from today, with an additional option to view -1 week from today's events.  
* All future events on the calendar will include an 'RSVP' button.
* All past events on the calendar will include either an 'I attended' message, or 'Submit proof of attendance' button.
* All current events will have a button to direct to the check-in screen???
