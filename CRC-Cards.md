## Users

### User
| Responsibility | Collaborator |
|---|---|
| Keeps user's device ID, name, email, and phone number | CampsiteOwner, Entrant |
| Keeps set of roles for user | Image |
| Keep optional profile image | Entrant |
| Keep user's choice for opting out of notifications | Entrant, CampsiteOwner |
| Answer whether user has a role | Entrant, CampsiteOwner, Admin |

### Role
| Responsibility | Collaborator |
|---|---|
| List all the roles possible | User |
| Knows privileges for each role | Entrant, Admin, CampsiteOwner |

### CampsiteOwner 
| Responsibility | Collaborator | 
|---|---|
| Owns campsite(s) | Campsite | 
| Provides details about campsite (name, location, maximum occupancy, price, rating, optional promo, rules, cancellation, availability, owner) | Campsite, AvailabilitySchedule, CampsiteMap, GeoLocation | 
| Open and closes lottery | Lottery, Notifications | 

### Entrant/Camper
| Responsibility | Collaborator | 
|---|---|
| Views campsites | Campsite, CampsiteOwner |
| Rates campsites | Campsite | 
| Enters waiting list | Campsite, WaitingList |  
| Wins or loses lottery | Lottery, Notification | 
| Signs Up for campsite upon winning lottery | Lottery |
| Reserving/confirming dates for the campsite | AvailabilitySchedule | 
| Can leave waiting list, lottery, reservation at any time | CampsiteOwner, Campsite, Notification | 

### Admin
| Responsibility | Collaborator |
|---|---|
| Administers and moderates application infrastructure | Campsite, User, Notification |
| Handles Entrant and CampsiteOwner conflicts (maybe) | CampsiteOwner, Entrant |

## QR Code

### QR Code (for each campsite)
| Responsibility | Collaborator |
|---|---|
| Holds a QR code of a campsite | Campsite | 
| Takes the user to details of the Campsite | Campsite | 

## Campsites

### Campsite
| Responsibility | Collaborator |
|---|---|
| Know its name, description, tag | User |
| Know maximum occupancy and price per night | Location |
| Knows location and map location | GeoLocation |
| Keeps an optional image | Image |
| Knows the availability schedule | AvailabilitySchedule |
| Knows the campsite's rating | Rating |

### GeoLocation
| Responsibility | Collaborator |
|---|---|
| Know its location | Campsite |
| Display the location of the Campsite on a map in the app | CampsiteMap |

## AvailabilitySchedule
| Responsibility | Collaborator |
|---|---|
| Knows dates available | Campsite |
| Knows dates booked | Reservation |
| Shows a calendar view | |

## CampsiteMap
| Responsibility | Collaborator |
|---|---|
| Shows where the campsite is on the map | Campsite |

## Campsite Logistics and Scheduling (Lottery, WaitingList, Reservation)

### Lottery
| Responsibility | Collaborator |
|---|---|
| Knows the campsite in the lottery | Campsite |
| Knows waiting period for registration | WaitingList |
| Knows the booking period | User |
| Knows the amount of winners to pick | CampsiteOwner |
| Knows the winners | Entrant |

### WaitingList
| Responsibility | Collaborator |
|---|---|
| Has a waiting list for a CampsiteOwner's Campsite | CampsiteOwner, Campsite | 
| Know entrants in waiting list | User, Campsite |
| Know the size of waiting list | Lottery, Campsite |
| Adds an entrant | Entrant, Campsite |
| Removes an entrant | Entrant, Campsite |

### Reservation
| Responsibility | Collaborator | 
|---|---|
| Shows availability of a campsite during a timeframe to Entrants and CampsiteOwner | Campsite, CampsiteOwner, Entrant, AvailabilitySchedule | 
| Hides availability of a campsite during a timeframe to Entrants and CampsiteOwner | Campsite, CampsiteOwner, Entrant, AvailabilitySchedule | 

## Notifications

### Notification
| Responsibility | Collaborator | 
|---|---|
| Provides the appropriate notifications to Entrants and/or CampsiteOwners | Entrant, CampsiteOwner |


## PolicyNotice

### PolicyNotice
| Responsibility | Collaborator |
|---|---|
| Shows the app policy and guidelines | Entrant |
