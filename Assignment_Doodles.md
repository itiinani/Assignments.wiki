
# Magic Doors

## Problem 
Access Control doors are being used in offices and universities to keep out people who are not supposed to enter an area. Commonly observed access control system uses fingerprint scanner or card scanner. Both kinds of access control require some manual work by the person entering  into the room. We are looking for a  solution where no manual work is required(no finger print scanning, no card swiping)?

## Solution
Door opens automatically as soon as the user approaches it and if he has access to that area.

1. Register the mobile phone of user on central server so that MAC address of device will be stored in the database with his unique ID and required access control. For registration,a simple application can be created that can be downloaded on user's mobile phone.

2. Chip or a detector on door that detects nearby devices connected to the network. 

3. As soon as person approaches the door MAC address of his mobile phone is matched with the central database and if a match is found then he has the access to that room and door will get opened.

![](https://cloud.githubusercontent.com/assets/25359749/22431306/13dbe6bc-e6df-11e6-84cc-007984cfcdb9.jpg)
![](https://cloud.githubusercontent.com/assets/25359749/22431398/61c6077c-e6df-11e6-9c95-4a2511e92eea.jpg)

## Gulf of Execution
1. Intentions or Goal - to enter the room
2. Action Specification - walk towards the door
3. Interface mechanism - moves in the range of the detector with the smartphone

## Gulf of Evaluation  
1. Interface Display - LED blinks green on the detector and door opens.
 or LED blinks red.Door still closed.
2. Interpretation - access granted if door opens or access denied if LED blinks red and door closed.
3. Evaluation - As per user he registered his mobile phone through access control application and is able to enter the rooms in which he has access to.He has accomplished his goal to enter the room.

## Affordances
1. We are assuming that user has basic smartphones with Wi-Fi and Bluetooth connectivity. He can download the application to register himself for the access control.
2. The affordances of Chip or a detector near the door that would capture a particular range and are able to detect devices.
3. Door is locked with proper locking system and unlocks and opens only if access is allowed to the user.

## Signifiers 
There’s no card scanning machine, no finger-print scanner just a door that will only open if user has the access to the room. There would be no handle or knob indicating that it’s an automatic door and will open by itself.
A door is the signifier here.If a person wants to enter a room he needs to pass the door.

## Feedback
Near the door where the detector would be present ,LED can be used to indicate if user has access to the door or not. It will blink red if user doesn’t have the access. It blinks green and immediately door opens to indicate user has access to the room.

## Whom would I look to test this system with?
This system can be tested on students of a university. Students can register in the application with their university IDs and access  will be granted to them only.
Student’s ID would be linked to the courses he has taken. This access control system can be implemented on lab’s and classroom doors as well so that students who have not enrolled for a particular course would not be able to enter the labs and classrooms of that course.

### Evaluation-
we can take a test case of 100 people entering through the magic door.50 with access and 50 without access.(Distributed cognition).
 
SUCCESS-
1.Green light blinks and door opens for students who have access the room.
2.Red light blinks and door doesn’t open for students who don’t have access to the room.

FAILURE-
1.Light doesn’t blink at all.
2.Light blinks red and door opens.
3.Light blinks green and door didn’t open.


