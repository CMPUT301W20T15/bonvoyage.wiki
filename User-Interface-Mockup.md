![](https://raw.githubusercontent.com/CMPUT301W20T15/bonvoyage/master/doc/UI_Mockups_Images/BonVoyage_Banner.PNG)
# Overview
An application that allows drivers to search for open and recent ride requests, and for riders to post requests for rides. Riders will describe the start and end of their ride and their suggested payment. Drivers will browse for nearby requests and accept ride requests that they are willing to fulfil. We're going to use the new baloney currency QR-Bucks! It's like an IOU but in QR code form!
# For the User(s)
These user interfaces will be seen by both the rider and the driver. Settings, profile, payments, additional information are accessed by any user. 
<br><br>
## Splash/Sign in Activity
![](https://raw.githubusercontent.com/CMPUT301W20T15/bonvoyage/master/doc/UI_Mockups_Images/Sign_In_Activity.PNG)\
On startup, the splash screen will display the app name with BonVoyage. When the screen is tapped,
the user will see the two options pop up, giving the option to 'Sign In' or 'Register'. If the user already
has an existing account they will be able to log in with their username and/or email and their password. 
If the user does not have an account they can register as a new user by providing information for the 
respective fields (Full Name, Email Address, Username, etc.)
## Menu Navigation
![](https://raw.githubusercontent.com/CMPUT301W20T15/bonvoyage/master/doc/UI_Mockups_Images/User_Menu.PNG)
When successfully logging in and/or registering, the rider will be displayed in the app's main landing page. On this main page users will see.
On the top left on the screen, the three dash icon allows for users to expand a menu. 
![](https://raw.githubusercontent.com/CMPUT301W20T15/bonvoyage/master/doc/UI_Mockups_Images/User_Menu_Expand.PNG)
When expanded, the user's name is displayed at the top left with their photo (if provided). Below their photo and name, is a list of different options that will help the user navigate their needs.
<br><br>
### Your Trips 
![](https://raw.githubusercontent.com/CMPUT301W20T15/bonvoyage/master/doc/UI_Mockups_Images/Rider_Your_Trip.PNG)\
When selected, it will open a new activity that shows the user's trip history. The trip history can be sorted by most recent, oldest, total cost, etc. For the rider, they will see the previous trip requests that has information on the date at which the trip took place, the driver's information, the rating the rider gave the rider, and the total cost. These trip requests can be selected to see further information like start location and end location, the visual distance between those locations, and the QR-Buck Code (expired) used to pay. There is a back arrow at the top left to allow the user to go back to the menu options.
<br><br>
![](https://raw.githubusercontent.com/CMPUT301W20T15/bonvoyage/master/doc/UI_Mockups_Images/Driver_Trip_History_.PNG)\
Likewise, the driver is also able to see their trip history that shows the information on the date at which the trip took place, the rider's information, the rating they gave you, and the total cost
<br><br>
### Payments
![](https://raw.githubusercontent.com/CMPUT301W20T15/bonvoyage/master/doc/UI_Mockups_Images/User_Payment.PNG)\
If the user selects the payment option in the menu it displays their current balance (in QR-Bucks). They have the option to add funds to their existing balance. Also, an auto-refill option allows the user to automatically add balance once the user's current balance runs out. The voucher/coupon option allows the user to redeem promotion/voucher codes to add to the the user's current balance.
<br><br>
### Settings
![](https://raw.githubusercontent.com/CMPUT301W20T15/bonvoyage/master/doc/UI_Mockups_Images/User_Setting_Options.PNG)\
If the user selects the setting option in the menu it displays the user's information (Full Name, Phone Number, and Email), the user's favorite addresses/locations, and the ability to sign out of the app. If the user's information is selected then it will display personal information—like username, first name, last name, password, phone number, and email. When selecting any of these elements it allows the user to change them respective if the user enters their password. Changing the user's password to a new password requires them to know their current password or send a verification text message to their phone number (if verified).
<br><br>
### Help
![](https://raw.githubusercontent.com/CMPUT301W20T15/bonvoyage/master/doc/UI_Mockups_Images/User_Help.PNG)\
If the user selects the help option in the menu it displays the user of various of options to inquiry specific information. Trip issues provides a basic process of what to do when have a trip issue and the ability to report that issue to the company. Refunds allow for the user to revoke an amount of their current balance within certain conditions. Accessibility offers those with more attentive transportation needs to be able to receive trip services. The other tab has more specific topics that provide additional information to the user. 
<br><br>
# For the Rider(s)
These user interfaces will be seen by the riders. The riders will be able to plan trips, see their trip history, manage their profile, access their payments, and access additional information through the help tab.
<br><br>
## Trip Planning
![](https://raw.githubusercontent.com/CMPUT301W20T15/bonvoyage/master/doc/UI_Mockups_Images/Rider_Trip_Planning.PNG)
When successfully logging in and/or registering, the rider will be displayed the app's main landing page. From there the rider can see options that allow the rider to plan a trip. Current location is the rider's geo-location by default which is where the driver will pick up the rider. However, they can select a new location on the map (that is not their geo-location) that will be their start location. The add destination button is the rider's desired location that they intend to be dropped off to. By selecting the destination button, the user will be able to search a location through a map or a searched address. Once both the start and end location is determined, the rider will be able to request a driver and see the estimated fare — calculated based on distance and service, for the trip. Also, if the rider wants to go back for any reason they can by selecting the back arrow and will show the rider their selection start location and end location. When the rider is ready, they can press the request driver button to send a trip request to the closest and/or local driver that it near the start location. After sending a trip request, a display will show the trip information, estimated fare, and the ability to cancel the request before a driver accepts the trip request.
<br><br>
![](https://raw.githubusercontent.com/CMPUT301W20T15/bonvoyage/master/doc/UI_Mockups_Images/Rider_Trip_Finished_.PNG)\
Once the trip is accepted by a driver, the rider will be able to see the driver's name, vehicle model/licenses plate, and rating. Information on the start and end location is displayed as well as the ability to contacting the diver by calling or texting the driver for confirmation, communication, and concerns. The rider may cancel the trip even when a driver has already accepted the trip request. When the driver arrives at the start location and the rider is in their vehicle, the driver can begin the trip. The rider will see that the ride is in progress and see the location of the driver's vehicle on the map in realtime. Information on the driver will be displayed as well as the trip request information. Once the ride is finished, the driver will end the trip and the rider will be prompted to pay the driver through QR-Bucks (a QR Code). Once the driver receives the payment, the trip is complete!
<br><br>
![](https://raw.githubusercontent.com/CMPUT301W20T15/bonvoyage/master/doc/UI_Mockups_Images/Rider_Rating_BadPayment.PNG)\
After the completion of the trip request, the rider will be able to rank their experience and rate their driver or they can rate their driver later through trip history. If the transaction failed to process then further information will be provided to resolve this issue. 
<br><br>
# For the Driver(s)
These user interfaces will be seen by the drivers. The driver will be able to available trip request, see their trip history, manage their profile, access their payments, and access additional information through the help tab.
<br><br>
## Trip Services
![](https://raw.githubusercontent.com/CMPUT301W20T15/bonvoyage/master/doc/UI_Mockups_Images/Driver_Trip_Planning_.PNG)
When successfully logging in, the driver will be displayed the app's main landing page. From there the driver can see options to accept available trip requests (always updating) from local riders. On the bottom of the screen, there will be a list of trip requests around the drivers current location. This list of trip requests is ordered to show closest first with the rider's name, the distance from the driver to that location, and the fare the rider is willing to pay. When selecting these trip requests it will expand and show a start location and end location as well as the estimated time it will take between those two locations. The driver has the option to decline or accept the trip request. If the driver declines or selects the back arrow, the driver will go back and see the list of available trip requests locally. If the driver accepts the trip request, shows the shows the driver the information to locate the rider and their fare. Selecting the pick up rider button will it confirms the trip request on the rider's side of the app and calculates the route to the rider's start location. Once the driver locates the rider and the rider is inside the vehicle, the driver is able to begin the ride or cancel the ride.\
![](https://raw.githubusercontent.com/CMPUT301W20T15/bonvoyage/master/doc/UI_Mockups_Images/Driver_Trip_Finished.PNG)\
When transporting the rider, the driver is able to complete the trip at anytime (with communicate with the rider) and see the distance left of the ongoing trip request. Once the driver ends the trip request, the rider will generate a QR-Buck code in which the driver is able to scan the code to get paid.
