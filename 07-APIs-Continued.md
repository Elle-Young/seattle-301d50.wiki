### I really want to make a weather app, specifically one that helps track the phases of the moon, and air pressure (predicting storms). I took these notes on the DarkSky API resource and wanted to share it. :)

# Darksky API things to note:
* you get 1k API requests for free every 24 hrs. Afterward, it is .0001. per API request 
* You are required to display the message “Powered by Dark Sky” that links to https://darksky.net/poweredby/ somewhere prominent in your app or service. If attribution isn't for you, email sales@darksky.net for details about white labeling.
* check dark sky FAQ and TOS for more (found /https://darksky.net/dev/docs/faq (Links to an external site.)/ & /https://darksky.net/dev/docs/terms#attribution (Links to an external site.)/)
* dark sky has an open-source GitHub languages#ESL API translation module //#ESL denotes when speaking about a spoken language instead of a programming language//
* Interesting Known Bugs:
1. Property 'offset' deprecated
The current timezone offset in hours. (Use of this property will almost certainly result in Daylight Saving Time bugs. Please use timezone, instead.)
## Summary: I strongly recommend researching the properties of DarkSky that you want to use beforehand. I also recommend reading darksky.net/dev/docs#response-notes.