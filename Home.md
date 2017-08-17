Welcome to the MoveMeant wiki!


## 1. Overview:
MoveMeant is an app that is intended to help users be more aware of their community by collecting aggregate information about the places and venues within local settings with the help of the users themselves. The main function is to detect the place the user has visited and a server collects and aggregates these data, and exposes the data to users in the community. 
The strength point of the app is that these data are collected without any contribution of the user other than moving around in the city, while at the same time, it preserves the user privacy without exposing the user identity, which is a choice of the user.

## 2. What data does the server needs?
As mentioned before, the app will infer the places the user goes to. For that, each place a user goes to for the first time, since installing the app, a "visit" object will be stored holding the combined information of the place and the user who visited it. The app will then visualize and categorize these data for each place. Only a unique place identifier will be stored, and the rest of the information will be shown on the app with the help of Google place API. 

## 3. The challenges:
For the sake of place detection and to not miss any information while the user is moving around the city, the app must use network connections and GPS even constantly. This will surely have negative effects on the power consumption, not to mention the resulted phone heating in the user's pocket.  
Another challenge would be the accuracy of the place detection, especially in city parts where there are many close places within a small area.
#### 3.1 Solutions: Both of these problems can be solved to a good extent by two solutions: 
 a. wait for the user until no location changes is detected, using a timer, and then trigger the place detection based on the last location of the user. This will both prevent storing wrong information if the user is on the move and not settling in one location, otherwise the app will confuse a "pass-by" with a "visit", and also save power consumption. 
 b. during the first stages of coding and testing the app, we have learned that even if the phone is compliantly still, the location coordinates values are always changing especially   