# How are we handling dates and times?

Poorly. Going forward try to store times as UTC, and then convert to EST/EDT right before showing to the user.

### Resources:

http://stackoverflow.com/questions/2532729/daylight-saving-time-and-time-zone-best-practices

http://momentjs.com/timezone/
