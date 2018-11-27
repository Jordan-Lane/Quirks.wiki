# Use Cases:
&nbsp;

## Use Case 1: Create_New_Quirk
###### US 01.01.01: As a participant, I want to add a new type of habit, giving it a brief title, reason, and date to start.
###### US 01.02.01: As a participant, I want a habit to have a plan for what days of the week it should regularly occur.
###### US 01.06.01: As a participant, I want a habit title to be no more than 20 characters and habit reason to be no more than 30 characters.
&nbsp;

Characteristics | Description
------------ | -------------
Name | Create_New_Quirk
Participating Actors | Participant
Goal | Participant creates a new type of habit giving it a title, reason and date to start and goal, they can decide how often the habit should reoccur 
Trigger	 | Participant chooses create new Habit option
Precondition| Participant knows that type of habits and the title and reason and the date and goal they can decide if they want it be reoccurring or not 
Post Condition  | On success, create a new habit entry in which will be on our list of habits if its reoccurring then the system will display that habit on those reoccurring days 

<br>

Basic Flow| User Perspective
------------ | -------------
1 | System prompts participant to a new window
2 | System will ask participant to input Type,Title,Date,Reason,Goal
3 | System will also have option for how often it should re occur
4 | System saves the habit and add it into the  participant habit entries

<br>

Exceptions | What Should Happen
------------ | -------------
If there is no habit type| System will remind user to decide a type
If there is no title| System will not save unless this is inputted so it will remind the participant to put a title
If there is no date| System will remind user to decide a date 
If there is no Goal| System will not save unless his is inputted

<br>

Refined Use Case | Description
------------ | -------------
Constraint| Title can be no longer than 20 characters
Contraint| Reason can be no longer than 30 characters

<br>

## Use Case 2: View_Quirk
###### US 01.03.01: As a participant, I want to view a given habit and its details.
&nbsp;

Characteristics | Description
------------ | -------------
Name | View_Quirk
Participating Actors | Participant
Goal | Participant views the details of their own Habits
Trigger	 | Participant selects a habit from the list of habit entries
Precondition| The Participant knows which habit they would like to see the details of 
Post Condition  | On success, the system displays all the information of that habit that was clicked 



<br>

Basic Flow| User Perspective
------------ | -------------
1|In the list of habits it shows all entries
2|Participant taps on any entry of the list of habits which will display the details of that habit


<br>

Exceptions | What Should Happen
------------ | -------------
No habit to view | If there is nothing in the list of habit entries then nothing will happen

Refined Use Case |Description
------------ | -------------
Includes|Use Case 6: All_My_Quirk

<br>

##  Use case 3: Edit_Quirk
###### US 01.04.01: As a participant, I want to edit the details of a habit of mine.
&nbsp;

Characteristics | Description
------------ | -------------
Name | Edit_Quirk
Participating Actors | Participant
Goal | Participant wants to edit their own Habits
Trigger	 | Participant selects a Habit from the list which opens a window showing the details of the habit and letting them edit it 
Precondition| Participant knows which of their habits they want to edit
Post Condition  | The habit is saved with its new details or returned to its unedited state
<br>

Basic Flow| User Perspective
------------ | -------------
1| Participant taps on any habit they would like to edit from the list of habits
2| System opens a window where they can edit the habit
3| Participant can save the entry or replace the old one

<br>

Exceptions | What should happen
------------ | -------------
If they removed the date/name/title/goal| The system shouldn't save without those required fields - prompt to fill in.

<br>

Refined Use Case |Description
------------ | -------------
Includes|Use case 6: All_My_Quirks
Extends|Use Case 2 : View_Quirk


<br>

##  Use Case 4: Delete_Quirk
###### US 01.05.01: As a participant, I want to delete a habit of mine
&nbsp;

Characteristics | Description
------------ | -------------
Name | Delete_Quirk
Participating Actors | Participant
Goal | Participant wants to delete a habit from their own list of habits
Trigger	 | Participant selects a habit from the list of habits in which opens a window that lets them delete it 
Precondition| Participant knows which habit they would like to delete from the list of habits 
Post Condition  | The habit is deleted from the entries of habits 

<br>

Basic Flow| User Perspective
------------ | -------------
1| Participant selects a habit from the habits list 
2| System opens Edit Window with a delete option
3| System will now delete that entry from the list of habits

<br>

Refined Use Case |Description
------------ | -------------
Includes| Use case 6: All_My_Quirk
Extends| Use Case 2: View_Quirk


<br>

##  Use Case 5: My_Quirks_Today 
###### US 01.07.01: As a participant, I want to see what habits I need to do today.
&nbsp;

Characteristics | Description
------------ | -------------
Name | My_Quirks_Today 
Participating Actors | Participant
Goal | Participant wants to see what habits they have to do today 
Trigger	 |Participant selects their own profile which displays their habits 
Precondition|Participant wants to see their habits for the day 
Post Condition  | System will then display a list of habits and the progress on each habit.

<br>

Basic Flow| User Perspective
------------ | -------------
1| Participant navigates to their list of habits
2| Participant chooses to filter the list by today's habits
3| System filters habits to only show today's
4| System displays only today's habits

<br>

Exceptions | What Should Happen
------------ | -------------
Participant has no habits for that day | The display will tell the user that there are no habits and that they should create one. 


<br>

Refined Use Case |Description
------------ | -------------
Extends|Use case 6: All_My_Quirks


<br>

##  Use Case 6: All_My_Quirks
###### US 01.08.01: As a participant, I want for each habit type, a visual and statistical habit status indicator to show how closely I am following its plan.
&nbsp;

Characteristics | Description  
------------ | -------------
Name | All_My_Quirks
Participating Actors | Participant
Goal |Participant wants to see all of their habits that they currently have and see the progress of each habit 
Trigger	 |Participant selects to see all of their habits in the option bar  
Precondition|Participant knows that they want to see all of their habits or not 
Post Condition  | On success the system will then prompt to a new window displaying a statistical habit status indicator of each habit that the participant has 

<br>

Basic Flow| User Perspective
------------ | -------------
1| Participants can select instead of seeing today's habits they can choose to view all of their habits
2| System then displays all habits with a visual and statistical status showing the progress


<br>

Exceptions | What should happen
------------ | -------------
The participant has no habits. | The display will tell the user that there are no habits and that they should create one. 



<br>

##  Use Case 7: Post_Habit_Event
###### US 02.01.01: As a participant, I want to add a habit event to my habit history when I have done a habit as planned.
###### US 02.02.01: As a participant, I want a habit event to have an optional comment of no more than 20 characters.
&nbsp;

Characteristics | Description
------------ | -------------
Name | Post_Habit_Event
Participating Actors | Participant
Goal | Participant wants to post which habits they have accomplished in which will be posted on their news feed 
Trigger	 |Participant selects post habit event 
Precondition|Participant knows which habit they have accomplished and decides if they want to post it or not 
Post Condition  | System will then take the entry of that habit that is successfully done in which will then proceed to post it onto the news feed 

<br>

Basic Flow| User Perspective
------------ | -------------
1|Participant can select new event button in which prompts user to select a quirk from their list of entries
2|After selecting a Quirk they can post it as a habit event
3|System grabs that habit and makes it a habit event
4|System then post that habit onto the news feed


<br>

Exceptions | What Should Happen
------------ | -------------
Participant has already posted that habit to their newsfeed | Application tells the P	articipant they have already posted that habit. 
Participant tries to publish a habit that hasn't been completed | Application tells the participant that the habit they selected cannot be published


<br>

Refined Use Case |Description
------------ | -------------
Constraints| Optional comment can be no more of 20 characters 
Includes|Use Case 6: All_My_Quirks
Extends|Use Case 9: View_Habit_Event

<br>

##  Use Case 8: Add_Photo_Habit_Event 
###### US 02.03.01: As a participant, I want a habit event to have an optional photograph to record what happened.
###### US 02.07.01: As a system administrator, I want the storage for each photographic image to be under 65536 bytes.
&nbsp;

Characteristics | Description
------------ | -------------
Name | Add_Photo_Habit_Event 
Participating Actors | Participant
Goal | When the participant is creating a new habit event they can add a optional photo along with that habit event that they created 
Trigger	 |When the 	participant is creating a new habit event they can select if they would like to add a photo or not 
Precondition|The participant knows what photo they would like to add and if they want to add a photo or not
Post Condition  | On success the habit event will now have the photo attached to it 

<br>

Basic Flow| User Perspective
------------ | -------------
1|When the participant is creating a new habit event
2|There will be a option to add a photo
3|Participant can upload a photo if they want 
4|Once saved the system will attach the photo along with the habit
5|In which the system will post it on the news feed 

<br>

Exceptions | What Should Happen
------------ | -------------
Photo permission denied (participant doesn't give permission) | Returns to the creation screen for a habit event, and notifies the user that there was an error grabbing the photo
Photo selected in incorrect size (too big) | Returns to the creation screen for a habit event, and notifies the user that the photo was too large

<br>

Refined Use Case |Description
------------ | -------------
Constraints| Image should be less than 65536 byte
Includes|Use Case 9: View_Habit_Event
Extends| Use Case 7: Post_Habit_Event
Extends| Use Case 10: Edit_Habit_Event


<br>

##  Use Case 9: View_Habit_Event
###### US 02.04.01: As a participant, I want to view a given habit event and all its available details.
&nbsp;

Characteristics | Description 
------------ | -------------
Name | ViewHabitEvent
Participating Actors | Participant
Goal | Participant wants to view a certain habit event on their news feed 
Trigger	 |Participant selects a habit event on their news feed which prompts a view of its details and what habit was accomplished 
Precondition|Participant knows which habit event they would like to select in which the system grabs that entry of habit events 
Post Condition  | System takes the entry of the habit event and on success habit event information is displayed

<br>

Basic Flow| User Perspective
------------ | -------------
1|Participant will see all habit events on their news feed
2|Participant can click any of the habit events 
3|After clicking system will display details of that habit event

<br>

Exceptions | What Should Happen
------------ | -------------
The news feed was not updated and the habit event no longer exists| System will display a dialog box to notify the user that the habit event no longer exists

<br>

Refined Use Case |Description
------------ | -------------
Extends| Use Case 6: All_My_Habits

<br>

##  Use Case 10: Edit_Habit_Event
###### US 02.05.01: As a participant, I want to edit the details of a habit event of mine.
&nbsp;

Characteristics | Description  
------------ | -------------
Name | Edit_Habit_Event
Participating Actors | Participant
Goal | Participant selects a given habit event and edits the details of it
Trigger	 |Participant selects which habit event they would like to edit 
Precondition|Participant knows what habit to select and what details they would like to change  
Post Condition  |System will either replace the old entry if some new details were added if not then don’t do anything 

<br>

Basic Flow| User Perspective
------------ | -------------
1|Participant will see all habit events on their news feed
2|Participant can select any of the habit events from the news feed
3|After selecting a habit event system will let the participant edit any details

<br>

Exceptions | What Should Happen
------------ | -------------
Event feed is empty|A text will be displayed in the center of the screen telling the particpants there is no events


<br>

Refined Use Case |Description
------------ | -------------
Includes|Use Case 6: All_My_Habits
Extends|Use Case 9: View_Habit_Event

<br>

##  Use Case 11: Delete_Habit_Event
###### US 02.06.01: As a participant, I want to delete a habit event of mine.
&nbsp;

Characteristics | Description
------------ | -------------
Name | Delete_Habit_Event
Participating Actors | Participant
Goal | Participant wants to select any of the habit events that they posted and delete them from their entries 
Trigger	 | Participant selects habit events and can select the delete option
Precondition|  Participant knows which habit event they would like to get rid of 
Post Condition  | After selecting the delete option the system will then remove that habit event from the list of habit event entries
<br>

Basic Flow| User Perspective
------------ | -------------
1|Participant sees their habit events and can select any one of them
2|After selecting a habit event they can see the delete option to the side of the event
3|After selecting the delete option the system will remove that habit event 

<br>

Refined Use Case |Description
------------ | -------------
Includes|Use Case 6: All_My_Habits
Extends|Use Case 9: View_Habit_Event

<br>

#  Profile



##  Use Case 12: Habit_Profile
###### US 03.01.01: As a participant, I want to be uniquely identifiable.
&nbsp;

Characteristics | Description 
------------ | -------------
Name| Habit_Profile
Participating Actors | Participant
Goal | Participant wants to be uniquely identifiable
Trigger	 | When the Participant is signing up for Quarks application, the system will check if the username exists in the database 
Precondition|  Participant knows the username he/she would like to be distinctively recognized as
Post Condition  |On success the system will create a new user with the Participant's username

<br>

Basic Flow| User Perspective
------------ | -------------
1| Participant once opening the app will be asked for a login 
2| Particpant inputs a distinct login name 
3| System then puts that Particpant associated with that login name
4| System saves the Particpant's login information and logs in the Particpant


<br>

Exceptions | What Should Happen
------------ | -------------
If the username exists in the database| Then the system will display dialog box to notify the particpant that the username entered is already used.


<br>

# Habit History



##  Use Case 13: Filter_Habit_History 
###### US 04.01.01: As a participant, I want to view as a list my habit history, sorted in reverse chronological order (most recent coming first).
###### US 04.02.01: As a participant, I want to filter my habit history list to show only a particular type of habit.
###### US 04.03.01: As a participant, I want to filter my habit history list to show only habit events whose comment text contains a given word.
&nbsp;

Characteristics | Description 
------------ | -------------
Name| Filter_Habit_History 
Participating Actors | Participant
Goal | Participant wants to filter the habit given type of information be it type of habit or comments that contains a given word
Trigger	 | In the habit list the participant can select the filter option to only display those habits that follow those conditions  
Precondition|  Participant knows what type of habit to filter out or what given word they would like to see before hand 
Post Condition  |On success the system will then go through the habit entry’s given the following condition in which will display those that fit it

<br>

Basic Flow| User Perspective
------------ | -------------
1| Participant on their feed they can select the filter option
2| Filter option prompts to ask how they would like to filter out the habits
3| System then takes the option from the participant and proceeds to filter out the habits
4| System then displays only those habits that fit the filter

<br>

Exceptions | What Should Happen
------------ | -------------
If there is no habits at all| Then the system should prompt the participant to enter a new habit 
when in offline mode with no connection| then the system should still be able to filter using the local habit entries 

<br>

Refined Use Case |Description
------------ | -------------
Extends|Use Case 6: All_My_Quirks


<br>

# Habit Following and Sharing
##  Use Case 14: Follow_Friend
###### US 05.01.01: As a participant, I want to ask another participant to follow the statuses of all their habits, and follow for each of their habits, its most recent event.
&nbsp;

Characteristics | Description   
------------ | -------------
Name | Follow_Friend
Participating Actors | Participant
Goal | Participant wants to be able to follow another user on their habits and see its most recent events 
Trigger	 | Participant selects follow option on their friends list   
Precondition|  Participant knows what friend they would like to follow  
Post Condition  |On success the system will then grab the habits of another participant from their list of habit entries and start displaying their friends habits now 

<br>

Basic Flow| User Perspective
------------ | -------------
1|Participants navigates to the social tab
2|The participant can then select the add friend button
3|Participant types in the user they would like to add
4|System then checks if that user exist in their database 
5|If user exist then the system sends a friend request to that user
6|System then displays to the participant that a request has been sent 

<br>

Exceptions | What Should Happen
------------ | -------------
When the participant sends a request but system doesn't send it at all| The system should notify the participant when a request is sent at least to notify the student that system has sent it 

<br>

##  Use Case 15: Permission_for_Friend 
###### US 05.02.01: As a participant, I want to grant another participant permission to follow the statuses of all my habits, and follow for each of my habits, its most recent event.
&nbsp;

Characteristics | Description  
------------ | -------------
Name | Permission_for_Friend 
Participating Actors | Participant
Goal | Let other participants look at my habit entries and let them see the progress of each habit entry 
Trigger	 | When another participant wants permission the system will indicate that another participant would like to be able to see our habit entries and progress 
Precondition|  Participant knows what friend they would like to see and the current participant can decide if they want to give permission or not 
Post Condition  |On success the user will enable that other user to be able to view all of that participants habit entries and the progress of each habit 

<br>

Basic Flow| User Perspective
------------ | -------------
1|Participant can select the social tab 
2|Social tab then brings the participant to three tabs in which they can select the Request tab
3|After selecting the check mark the system then adds that user to the friends tab of the participant 

<br>

Exceptions | What Should Happen
------------ | -------------
If participant cancels the request and does nothing| The system should display error and ask the user to cancel the request again 

<br>


##  Use Case 16: View_List_of_Habits_Statuses
###### US 05.03.01: As a participant, I want to view as a list the habit statuses of the participants I am granted to follow, ordered by participant identifier then habit title.
&nbsp;

Characteristics | Description   
------------ | -------------
Name | View_List_of_Habits_Statuses
Participating Actors | Participant
Goal | Participant would like to view a list of habit statuses of other participants that are followed in order of participant identifier then habit title
Trigger	 | When the Particpant is in habit event feed, a list of habits ordered by username then by habit title will be displayed with the progress 
Precondition| Particpant is friends with other participants. 
Post Condition |  On success the system will display a list of Particpants's friends habits with the progress ordered by Participant's friends' names along with the habit tile

<br>

Basic Flow| User Perspective
------------ | -------------
1|Participant goes to the social tab
2|Participant goes to habit event feed tab
3|System displays a list of habit statuses of the participants

<br>

Exceptions | What Should Happen
------------ | -------------
Particpant has no friends| The system will display a text message in the center of the display "Go make friends"

<br>

# Geolocation and Maps
##  Use Case 17: Add_Location_To_Habit_Event
###### US 06.01.01: As a participant, I want to optionally attach my current location to a habit event.
&nbsp;

Characteristics | Description   
------------ | -------------
Name | Add_Location_To_Habit_Event
Participating Actors | Participant
Goal | Participant will be asked if they would like to attach their current location to that habit event 
Trigger	 | When adding a habit event the system will have a option to let the user if they would like to add their current location or not  
Precondition| System knows the location of the participant, participant can decide if they would like to add their current location or not to that habit event 
Post Condition |  On success the system will post a map of the pined current location of the participant in which will now be displayed along with the habit event 

<br>

Basic Flow| User Perspective
------------ | -------------
1|Participant can select the option if they want to add their current location
2|If selected the system will then add the current location to their habit event

<br>

Exceptions | What Should Happen
------------ | -------------
If the current location cannot be found| The system informs the participant to try again in which the owner can try again or decide to cancel it 

<br>

Refined Use Case |Description
------------ | -------------
Includes|Use Case 9: View_Habit_Event
Extends| Use Case 7: Post_Habit_Event
Extends| Use Case 10: Edit_Habit_Event
<br>

##  Use Case 18: Filter_Habit_Event_Location
###### US 06.02.01: As a participant, I want to see a map of the habit events (that have locations) from my filtered habit history list.
###### US 06.03.01: As a participant, I want to see a map of the recent habit events (that have locations) from participants I am following.
&nbsp;

Characteristics | Description  
------------ | -------------
Name | Filter_Habit_Event_Location
Participating Actors | Participant
Goal | Participant wants to filter out the habit events that have a map attached along with their habit event in which will display a list of habit events from their own habit events and their friends habit events that have a map attached 
Trigger	 | Participant will click on a button to let them filter out their habit event to habit events with just maps/locations   
Precondition| Participant knows that they would like to see habit events of their own or their friends that have a map attached to it
Post Condition | On success the system will then filter out each habit event that has a map attached to it in which will display it on to the screen of all habit events with a map attached 

<br>

Basic Flow| User Perspective
------------ | -------------
1|Participant will select the Quirk Map tab
2|Select Following to see a map of the recent habits events from followed participants
3|Select My Events to see a map of the habit events from the Particpant's habit history list

<br>

Exceptions | What should happen
------------ | -------------
Participant are following no other participants|System will display a message in the center of the screen to notify the user that the Participant is not following any participants
Particpants have no habit events|System will display a message in the center of the screen to notify the user that the Participant has no habit events


<br>

##  Use Case 19: Highlight_Events 
###### US 06.04.01: As a participant, I want to highlight habit events of mine or by participants I am following that are within 5 km of my current location.
&nbsp;

Characteristics | Description   
------------ | -------------
Name | Highlight_Events 
Participating Actors | Participant
Goal | Participant can highlight their own events or their friends events that are within a certain radius of their location
Trigger	 | Participant selects highlight option on their news feed
Precondition| Participant knows which habit they would like to highlight and the range that they would like to keep at 
Post Condition | System will then highlight all habit events within that range and display on news feed

<br>

Basic Flow| User Perspective
------------ | -------------
1|Participant can select Nearby checkbox
2|System will then display only the habits events within that radius from the current location



<br>

# Offline_Behaviour
## Use case 20: Offline_Behaviour
##### US 07.01.01 : As a participant, I want to add, edit, or delete a habit event while offline, and have any of these changes synchronized once I get connectivity.

&nbsp;

Characteristics | Description
------------ | -------------
Name | Offline_Behaviour
Participating Actors | Participant
Goal | Participant wants to change habit data while offline and have it synchronize after gaining connectivity 
Trigger	 | Participant tries to add, edit, or delete a habit while offline
Precondition|  Participant makes changes to local data 
Post Condition  | After gaining connectivity the changes are applied to remote data
<br>

Basic Flow| User Perspective
------------ | -------------
1|Participant makes changes to data while offline
2|Data is updated locally
3|After a network connection is established the local data is used to update the remote data

<br>

Refined Use Case | Description
------------ | -------------
Extends|Use Case 9: View_Habit_Event
Extends| Use Case 7: Post_Habit_Event
Extends| Use Case 10: Edit_Habit_Event

<br>

# "Wow" Factor
## Use Case 21: Trophy_Hunt 
##### US 08.01.01 : As a participant, I want to log a habit event and have chance to receive a tradable rare trophy

&nbsp;

Characteristics | Description
------------ | -------------
Name | Trophy_Hunt
Participating Actors | Participant
Goal | Participant logs a habit event in which there could be a random occurence of that user collecting a rare trophy in which they can trade with other users  
Trigger	 | Logs a habit event gives a random chance for the user to get a trophy to trade 
Post Condition  | After logging the event the system will then add that trophy to that participants profile
<br>

Basic Flow| User Perspective
------------ | -------------
1|Participant logs a habit event
2|Recieves notification that they just recieved a trophy
3|After recieving the trophy they can see the all the trophys that they have collected 

<br>

Refined Use Case | Description
------------ | -------------
Extends| Use Case 7: Post_Habit_Event