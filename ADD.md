Welcome to the MakeSchoolRespository wiki!

## Objective
My app, will help car owners know when they have to perform some type of vehicle maintenance by tracking mileage, and will refer them to local auto shops. 
## Audience
My application will more likely target higher-income people with more expensive car that care about maintaining their vehicle. I expect my users to be in age range of 20-50. 
## Experience
The user will open the application whenever they want to check how their vehicle is doing, or when the application notifies the user that something needs to be maintained. The benefit is that the user feels like they are taking care of their car and keeping it in good condition.
## Technical
# External Services
MapKit/CoreLocation
Groupon/other coupon API
# Screens
User starts at a table populated by their vehicles. They can tap the “add” button to reach a screen where they can add a new vehicle to their list and fill in the necessary information about it. Alternatively, they can tap on a vehicle in the list and reach a screen with all the information on the vehicle, and if something needs to be serviced. If something does need to be serviced, they can tap whichever component needs to be serviced and reach a final screen that links them to coupons for nearby auto shops.
# View/View Controllers
CarListViewController
CarInformationViewController
NewCarViewController
CouponViewController
# Classes (not using Parse)
Car class
Maybe having a TrackingHelper class
## MVP Milestones
Week 3: Finish Storyboard design of main screen as well as Add New Car screen. Wire up all the necessary buttons and start setting up Realm to store Car objects.
Week 4: Finish Storyboard design of the Car Information screen, and research car maintenance. Finish Car Object and start implementing GPS tracking.
Week 5: Finish implementing GPS tracking
Week 6: Implement Coupon API
Week 7: Polish
