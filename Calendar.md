This is only loosely based off of the legacy system. 

### Functionality

* Add events 
* Delete events
* Add a calendar as a read-only or editable calendar to your email (based on one's permissions)
* Search for an event based on the description or name. 

### Linked with Google calendars

In general, the use of donut calendars has been pretty minimal. Due to the popularity of google calendar, it was decided that there would be full google calendar integration. 

Tags do not exist in google calendars. Instead, there are just separate calendars. There are currently 11 calendars -- add more will require generating a new calendar using google calendar's api, and hardcoding them in the backend. 

Because donut would be requesting large amounts of data from 11 separate calendars, and because this is a very expensive (time-wise) process, donut also has a local version of all the events that are also in the google calendars account. Whenever the calendar page is accessed, donut tried to get events from google calendar api. This operation times out after 3 seconds. Users, however, can manually request a sync from google calendars to our db. 

The calendars in caltech.donut.devteam@gmail.com are owned by a project in the google cloud account for the gmail. 

