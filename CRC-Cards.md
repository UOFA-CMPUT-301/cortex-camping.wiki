## Users

### User
| Responsibility | Collaborator |
|---|---|
| Keeps user's device ID, name, email, and phone number | Role |
| Keeps set of roles for user | Image |
| Keep optional profile image | |
| Keep user's choice for opting out of notifications | |
| Answer whether user has a role | |

### Role
| Responsibility | Collaborator |
|---|---|
| List all the roles possible | User |
| Knows privileges for each role | |

### CampsiteOwner 
| Responsibility | Collaborator | 
|---|---|
| Owns campsite(s) | Campsite | 
| Provides details about campsite (price, images, capacity, date, availability, square ft., amenities, places of interest, etc.) | Campsite, AvailabilitySchedule, CampsiteMap, GeoLocation | 
| Draws entrants from waiting list | Lottery/Waiting List, Notifications | 

### Entrant/Camper
| Responsibility | Collaborator | 
|---|---|
| Views campsites (and maybe the owner's profile) | Campsite, CampsiteOwner |
| Enters lotteries | Lottery, CampsiteOwner | 
| Receives notification regarding lottery win/loss | Notification | 
| Confirms reservation and date upon winning | Campsite, AvailabilitySchedule, Notifications | 

### Admin
| Responsibility | Collaborator |
|---|---|
| Administers and moderators application infrastructure |

## QR Code

### QR Code (for each campsite)
| Responsibility | Collaborator |
|---|---|
| Holds a QR code of a campsite | --- | 
| Takes the user to details of the Campsite | Campsite | 

## Campsites

### Campsite
| Responsibility | Collaborator |
|---|---|
| Know its name, description, tag | User |
| Know maximum occupancy and price per night | Location |
| Knows location and map location | AvailabilitySchedule |
| Keeps an optional image | Image |
| Knows the availability schedule | Rating |
| Knows the campsite's rating | |

### GeoLocation
| Responsibility | Collaborator |
|---|---|
| Know its location | Campsite |
| | CampsiteMap |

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

## Lottery and WaitingList

### Lottery
| Responsibility | Collaborator |
|---|---|
| Knows the campsite in the lottery | Campsite |
| Knows waiting period for registration | WaitingList |
| Knows the booking period | User |
| Knows the amount of winners to pick | |
| Knows the winners | |

### WaitingList
| Responsibility | Collaborator |
|---|---|
| Know entrants in waiting list | User |
| Know the size of waiting list | Lottery |
| Adds an entrant | |
| Removes an entrant | |

### Reservation
| Responsibility | Collaborator | 
|---|---| 


## PolicyNotice

### PolicyNotice
| Responsibility | Collaborator |
|---|---|
| Shows the app policy and guidelines | |
