# Sprint 1 - Minimum Viable Product

## Sprint Goals

|**Goal**| **Details** |
|-----------------------------------|-------------------------------|
|Establish development environment | Download the relevant tools for .NET GUI applications |
|Embed map | Find a map provider that will support our requirements and embed it in the application |
|Create non-functional GUI | Implement MVP as described in the [MVP presentation](https://github.com/aryeko/CommandAndControlSystem-LDS/blob/master/Documents/Presentations/MVP.pptx) that has been designed with the client |
|Add basic map functionality | Implement some basic functionality in order to demonstrate basic user interaction on the MVP |

## Planned Points:

Points rate are assets by Fibonacci series between 1 and 8

- [ ] [#1 - Research for external map](https://github.com/aryeko/CommandAndControlSystem-LDS/issues/1) - 3 points.
- [ ] [#3 - Open client control application solution](https://github.com/aryeko/CommandAndControlSystem-LDS/issues/3) - 2 Points.
- [ ] [#5 - Embed map in client side control application](https://github.com/aryeko/CommandAndControlSystem-LDS/issues/5) - 5 Points.
- [ ] [#6 - Add objects to the map - complete the MVP](https://github.com/aryeko/CommandAndControlSystem-LDS/issues/6) - 5 Points.
- [ ] [#7 - Download visual studio](https://github.com/aryeko/CommandAndControlSystem-LDS/issues/7) -  1 Point.
- [ ] [#8 - Add zoom to the map](https://github.com/aryeko/CommandAndControlSystem-LDS/issues/8) - 3 points.
- [ ] [#9 - Markers functionality - Add marker](https://github.com/aryeko/CommandAndControlSystem-LDS/issues/9) - 3 points.
- [ ] [#10 - Add detection control](https://github.com/aryeko/CommandAndControlSystem-LDS/issues/10) - 3 points.
- [ ] [#11 - View detections control](https://github.com/aryeko/CommandAndControlSystem-LDS/issues/11) - 3 Points.

**Total Points: 33**


### Roles:

Master SCRUM, Team

## Sprint Result:
### [Link to Release](https://github.com/aryeko/CommandAndControlSystem-LDS/releases/tag/MvpWithSoftAp)

## Control application Overview
* Control application - GUI <br/>

![Loading...](https://github.com/aryeko/CommandAndControlSystem-LDS/blob/MvpWithSoftAp/Documents/Pictures/App/MVP%20GUI.PNG)

* Control application - Add detection form <br/>

![Loading...](https://github.com/aryeko/CommandAndControlSystem-LDS/blob/master/Documents/Pictures/App/Add%20detection%20form.PNG)

* Control application - Map with detection marker <br/>

![Loading...](https://github.com/aryeko/CommandAndControlSystem-LDS/blob/master/Documents/Pictures/App/Map%20with%20pin.PNG)

* Control application - Marker detection view <br/>

![Loading...](https://github.com/aryeko/CommandAndControlSystem-LDS/blob/master/Documents/Pictures/App/Marker%20ditection%20form.PNG)

## Issue Management:
* [Issue Board](https://waffle.io/aryeko/CommandAndControlSystem-LDS)
* [Sprint 1 Issues](https://github.com/aryeko/CommandAndControlSystem-LDS/milestone/1?closed=1)

## Team Meetings
* Planned points for this sprint:
 * Describe sprint plan to the client
 * Split tasks between team members
 * Build the wiki sprint structure <br/>

* Weekly meetings:
 * Work on mutual tasks
 * Push & merge private work

* Sprint summary:
 * Show the client our product and get inputs
 * Open tasks\bugs relative to client inputs
 * Conclusion for the next sprint

### Tests:
At this stage all tests was based on GUI testing:

|**Test**| **Expected result** | **Result** |
|-------------------------|---------------------|---------------------|
|Open control application | Application starts with map and buttons | **PASSED** - Application started as expected |
|Drag map | Map is dragged and all the other GUI objects stays at their place | **PASSED** - Map dragged as expected |
|Add detection | Double click on map will open "Add detection" form, after submitting the form marker will be added to the clicked location | **PASSED** - Form opened  and marker added as expected |
|Open marker detections form | Right click on the map will open "Marker detections" form | **PASSED** - Form opened as expected |

## Client Feedback:
On the end of this sprint we held a summary meeting with the client.<br/>
The client is very satisfied from the result until now and the out-coming tasks.

### Finished until now:

Until now we have finished 33 points. By now, the project is expected for be finish on time (9 sprint),  No expectations of delay for now, all risks are being taking in an account.

### Iteration Conclusion:

* The MVP is exactly match our client needs
* The planning of the sprint was quite good and had implemented well. 

### Next iteration
* [Sprint 2 - Server side establishment](https://github.com/aryeko/CommandAndControlSystem-LDS/wiki/Sprint-2)
