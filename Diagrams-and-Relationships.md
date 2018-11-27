## UML Diagrams
The images that follow are UML diagrams representing our initial design of the application. Note that there may be multiple changes throughout the project.

## Complete UML
**see below for notes**
![completeuml](images/UML/complete_UML.png)

## Relationships

### Interfaces
1. All of the models which are to be passed through intents implement the Serializable class. 

2. Both Quirks and Events implement the Newsable interface. This interface represents the objects that could be displayed in the NewsFeed.

3. Quirk and Event also implement Mappable. The mappable interface represents the objects that can be displayed in the geolocation map.

4. Drop implements Tradable. The tradable interface is for objects that can be "traded" or "swapped" between users.

### Inheritance
1. The NewEventActivity, QuirksActivity and MainActivity all extend BaseActivity. BaseActivity is a parent class that contains the navigation bar at the bottom of the activities. Every activity that has this navigation bar must extend BaseActivity.

### Aggregations & Compositions
1. A User has a QuirkList attribute which is a list of Quirks.

2. A Quirk has an EventList attribute which is a list of Events logged onto that specific Quirk.

3. A User also has an Inventory attribute which is a list of Drops obtained by that user.

4. An Event and Quirk may have a Geolocation attribute. This Geolocation attribute holds longitudinal and latitudinal information about the corresponding objects.

### Design Patterns
1. The Model-View-Controller pattern is used for this project. Each object in our design (Events, User, Quirks, etc...) are Models which hold the data to be displayed. The Model notifies the view (XML Layout files) for changes. Then, an action in the view calls upon their corresponding activity which is the controller in this regard.

2. We also used the Template Method pattern. The BaseActivity abstract superclass is extended by MainActivity, NewEventActivity, and QuirksActivity. Each of the child activities call the same method, but defers some steps.

