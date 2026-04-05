### **January 29, 2026**

A lot of documentation (prof cares more about this)

PO cares more about the product itself

3 things:
* mockups
* personas
* retro


meeting minutes (need to do these in the future.)


See the raw data
* Who suggested the ideas
* Who gave a thumbs-up
* PO talks to a few students

* Retro have oppourtunity to see






meeting all together.

Feedback:
* Mockup should look closer to what the app should be later.

* | separators,

One mockup for many user stories is a red flag.

With screenshots, easier to see that something is missing.

We don't have a corresponding Loyola screenshot.


Highlight entire building is good.

Button to find yourself (reset)


PO wants to visualize what the app is going to be like.

Mockups are meant to be.

If you keep scrolling until you hit loyola, and then hit loyola toggle, what happens?

2 alternatives:
* Limit the map when you're in the campus (how far you can go)
* React when scrolling towards loyola.

We need to consider more edge cases like the above.

Higher level: Our team is building a product.

Course requirements is tomake an app, like everybody else.

How can we make our app unique. How do we make users prefer our app over others. Give it a touch.

If this was the final product, PO would think we thought out of the box, but not in a good way.

We should make our app much less boring.

When highlighting, put a shade over the entire building, show that its selected. Distinguish visually.

We put obvious info.
* SGW is already there
* address is implied and takes up a lot of space
* "putrid smell" thing could be our branding. Maybe show the quality of how good it is for studying. This might make it more unique.

Missing:
* Opening hours
* Accessible
* Access to metro?
* Expand to show the address, it takes too much space at the moment.

One real feature missing in mockup: Button to reset position.

Path to find branding opportunity. In the info about the buildings.

What's the app's purpose? Just a Google maps but using Concordia?

Details about rooms.
* Are there tables etc.
* "Oh I know an app that has this info", the selling point.

* Show the club buildings (they're currently not highlighted.)


Visitor: 
* might want to find a hotel

Student already knows where everything is.

Accessibility: Might not be able to read as well. Or not being able to read in English.

Personas are important to the PO. These personas are a commitment to the team. PO will roleplay them when judging our app.

Visitor being a one-time user. What does that mean. How can we make the app more useful for them.
* No account sign-up (shouldn't be any friction) --> guest mode

* When adding the class schedule stuff later, we should make sure that stuff doesn't clutter for the visitor.

* Add a grad student (they have different goals). They might have group/department meetings. Events. Depending on the course, might have to go back and forst from one campus to the other. (example: biology might have meetings on both campuses.)

Having something beyond the undergrad student.

Escalators broken report button?

How does the guy in wheelchair get to school? Does he drive and park? Could be good addition to the persona that he prefers to drive to campus. Might need some instructions on where the entrance to the parking lot is etc.

Weren't sure about Google Calendar or Open Data API.

* Maybe have some favourite locations? So that they don't have to type in every time.

*** Has anyone considered the clubs?

*** How can we be most useful for the next sprint meeting?

At minimum: all buildings that have classrooms should be supported. No mention of clubs.

PO is really leaning to what the noise is like. Or the smell.

For the professor: 
* How many seats are there? What about the projector? Everything there to plug in own laptop, or need to use their pc?

Crowdsourced information about the experience in that building.

* Delegate building info to the user.

For each feature (Good/bad/non-existent)

* Allen could be a grad student. We're one of the groups that went a little shorter on accessibility. He could care more about dark-mode? 

* Allen could live near Loyola but need to take the bus to get to SGW? Allen needs a little more content.


We should use a tool where people can comment. Where people can react.

Retro should be about:
* How we communicate
* How do we assign tasks
* How noisy the communication is
* Maybe make smaller teams (example of things we might discuss)

Stop: Is what you consider a mistake that you were doing in the previous sprint.
* We were having meetings without meeting minutes (if someone was late or absent we can't tell them)

Continue: Opposite. After the critisize our mistakes, look back and praise the things that work. What are the strategies that make a difference.

Prioritizing the retro is a "start".

### **February 2nd**
Meeting to review the US based on feedback.
Assignment of tasks:
Malcolm: US 1.1

Max: US 1.2 

Amar: US 1.3

Malcolm: US 1.4

Joseph: US 1.5

Yanis: UI mockups - 

Hugo: Sonar Cube Intergration - 

Rim: MockUps

Owen: gone for the sprint with a university event

Sam:  ???

Retrospective will be done both online and offline. Some of us will meet and discuss, others will write their opinions offline in advance due to a busy schedule.

### **February 12th**

AT issues:
Put the gifs on the AT issues, it will make it easier for him to see
The acceptance test are missing criteria steps to be accepted (make it a checklist)
Needs to be a series of steps
He wants us to clarify the difference between AT-1 and AT-3 so that it is clearer

For US-1.5
He wants information about each building (open hours) (accessibility icons)
Remove the SGW text in each location information

Remove the second popup on the screen, they have the same info for rn, could either remove it or change the information in it for something else that could be interesting.

Remove the Montreal  QC

He would want to make it so that the location can be turned on after it is denied, basically to remind the user that they turned it off earlier
He said we could make a red box around the perimeter of the app that warns the user that they are in offline mode
To get AT-4 accepted, we would need to have a “find your pinpoint feature” 
Get rid of the google maps button at the bottom right of the screen
We need to stay ahead in mockups, one sprint ahead 
We need to address the schedule of the student, the one of the shuttle bus, etc

We should have:
Professor is a driver

Did we highlight with red shapes the grey nuns building- yes!

The personas include people that would take public transit, our navigation should include the different modes of transport

For ETA, need to account for the time it takes for the next bus to arrive

Can play around with the polling of the api, if they are driving, then they need to get constant updates, but if they are walking, then no need to update as much

### **March 22nd**

Discussed issues : 

AT for each user stories missing after EPIC 1, No updates since
Fix Sprint Velocity 
Feedback from PO → Done or not 
→ Implemented different colors for different navigation types ( ex. Walk is dotted and bike is green ) 
→ Combining navigation methods was NOT done 
→ Indoor mapping and outdoor mapping working together was NOT done 
    – Feedback : Google API should be able to help with combinating navigation since already implemented / shuttle bus could be implemented after that 

Code Review report not updated : To update , check merged PR, then TOP 5 PR, and then describe each in this section of wiki 
Quality Measurement Reports - Release 2 not updated ; Hugo can provide links for that


Tasks

@Everyone : Have their AT done for each feature and added to the Wiki
@Everyone : Add comments in reetro - Please follow Teacher’s feedback available in the doc he sent in the chat 
@Everyone : Collaborate in PR Reviews - Follow the format suggested which is available in important course material section of SOEN 390 Class Server 
@Ammar and @Rim : Work on Feedback of PO, Research and finish the user stories 
@Malcom : Finish US 4.3 before Saturday 23:59
@Joseph and @Owen : Take care of EPIC 6; Should be done before Saturday 23:59
@Max @Yanis @Hugo @Ali : Finish EPIC 5 ; Should be done before Saturday 23:59
@Sam : Continue with Usability Testing 
@Rim : Update Meeting Minutes, Code Review Report and Quality Measurement Reports + Fix UI section 



