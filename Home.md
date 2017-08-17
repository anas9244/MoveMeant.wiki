Welcome to the MoveMeant wiki!


## 1. Overview:
MoveMeant is an app that is intended to help users be more aware of their community by collecting aggregate information about the places and venues within local settings with the help of the users themselves. The main function is to detect the place the user has visited and a server collects and aggregates these data, and exposes the data to users in the community. 
The strength point of the app is that these data are collected without any contribution of the user other than moving around in the city, while at the same time, it preserves the user privacy without exposing the user identity, unless the user chooses to.

## 2. What data does the server needs?
As mentioned before, the app will infer the places the user goes to. For that, each place a user goes to for the first time, since installing the app, a "visit" object will be stored holding the combined information of the place and the user who visited it. The app will then visualize and categorize these data for each place. Only a unique place identifier will be stored, and the rest of the information will be shown on the app with the help of Google place API. 

## 3. The challenges:
For the sake of place detection and to not miss any information while the user is moving around the city, the app must use network connections and GPS constantly. This will surely have negative effects on the power consumption, not to mention the resulted phone heating in the user's pocket.  
Another challenge would be the accuracy of the place detection, especially in city parts where there are many close places within a small area.
#### 3.1 Solutions: Both of these problems can be solved to a good extent by two solutions: 
 a. Wait for the user until no location changes is detected, using a timer, and then trigger the place detection based on the last location of the user. This will both prevent storing wrong information if the user is on the move and not settling in one location, otherwise the app will confuse a "pass-by" with a "visit", and also save power consumption.  

b. during the first stages of coding and testing of the app, we have learned that even if the phone is completely still, the location coordinates are constantly changing, unlike the emulator, especially the last digits on the right in the latitude and longitude double values(the least valuable digits). We found out about this when we saw the app triggering the place detection code even though we put this code in onlocationchanged method, which we though it would run only when changing the physical location of the phone in the real world. Having learned that, we set a threshold on the latlng values with which the app must disregard any changes in the last digits on the right and only consider the changes in the first 7 digits on the left, which approximativ means in the real world that the user has moved from his previous to a new location by about 12m which is fair when we talk about moving from one building to another.  

## 4. How the place detection works?

With the help of Google's Places API library, we were able to get the place_id, based on the current location of the phone as an input, and store this Id on the server, which will then be used when reviewing the places information by the user to retrieve further information about that place: type (restaurant, cafe etc. ), name and most importantly, the likelihood percentage which indicates how much accuracy and confidence that the phone is at a certain place. In other words, this API will give us a list of likely places the user might be in, ordered by the highest likability. The problem is that the place type with the highest likelihood could be just a street, which, in the case of this app, is useless. For that, we made the app disregard the place with the highest likelihood if the type is a street address. We implemented an Android service to handle the place detection operation in the background. 

The following resources were helpful for that matter: 

[Places API for Android](https://developers.google.com/places/android-api/start)  
[Select Current Place tutorial](https://developers.google.com/places/android-api/current-place-tutorial)

