# Sprint 3 - Establish wireless infrastructure

## Sprint Goals

|**Goal**| **Details** |
|-----------------------------------|-------------------------------|
|Establish wireless software access point | Add to the control application the ability to start **secured** software access point |
|Enable Wifi on the gun | Research and enable Wifi interface on the G-Scan gun **(Required capability is missing)** |
|Establish "tiny server" on the gun | Establish Android "tiny server" on the G-Scan application in order to query for data stored on the gun|
|Fix bugs | Fix bugs from previous sprint |

#----------------------------TODO----------------------------------

## Planned Points:

Points rate are assets by Fibonacci series between 1 and 8

- [ ] [#14 - Install XAMPP](https://github.com/aryeko/CommandAndControlSystem-LDS/issues/14) - 1 point.
- [ ] [#15 - Install MySQL connector](https://github.com/aryeko/CommandAndControlSystem-LDS/issues/15) - 1 point.
- [ ] [#17 - Learn Python for server side scripting](https://github.com/aryeko/CommandAndControlSystem-LDS/issues/17) - 5 points.
- [ ] [#18 - Establish basic server side](https://github.com/aryeko/CommandAndControlSystem-LDS/issues/18) - 5 points.
- [ ] [#19 - Expand server side capabilities](https://github.com/aryeko/CommandAndControlSystem-LDS/issues/19) -  5 points.
- [ ] [#20 - Create MySQL database](https://github.com/aryeko/CommandAndControlSystem-LDS/issues/20) - 5 points.

**Total Points: 22**

### Roles:

Master SCRUM, Team

## Sprint Result:
### [Link to server code](https://github.com/aryeko/CommandAndControlSystem-LDS/tree/master/Server%20Side)

## Issue Management:
* [Issue Board](https://waffle.io/aryeko/CommandAndControlSystem-LDS)
* [Sprint 2 Issues](https://github.com/aryeko/CommandAndControlSystem-LDS/milestone/2?closed=1)

## Team Meetings
* Planned points for this sprint:
 * Describe sprint plan to the client
 * Split tasks between team members
 * Build the wiki sprint structure <br/>

* Weekly meetings:
 * Work on mutual tasks
 * Push & merge private work

* Sprint summary:
 * Show to the client our product and get inputs
 * Open tasks\bugs relative to client inputs
 * Conclusion for the next sprint

### Tests:
In order to test our server, we developed client mock for basic interaction with the server.

|**Test**| **Expected result** | **Result** |
|-------------------------|---------------------|---------------------|
|Send JSON object | Server is receiving, parsing and storing the data in the database | **PASSED** - Server accepted the data as expected |
|Send file | Server is receiving the file and storing it in the database | **PASSED** - Server accepted the file as expected |
|Sent wrong data format | Server declines the data and responding with an error message | **FAILED** - Server crushed - opened a [bug](https://github.com/aryeko/CommandAndControlSystem-LDS/issues/32)  |

## Client Feedback:
On the end of this sprint we held a summary meeting with the client.<br/>
The client is very satisfied from the result until now and the out-coming tasks.

### Finished until now:

Until now we have finished 55 points. By now, the project is expected for be finish on time (9 sprint),  No expectations of delay for now, all risks are being taking in an account.

### Iteration Conclusion:
* All sprint goals were accomplished 
 * We had implemented a Python server from scratch.
 * We had established MySQL database.
* The sever is working with 1 bug - passing it to next sprint.
* The planning of the sprint was quite good and had implemented well. 

### Next iteration
* [Sprint 3 - Establish Wireless Infrastructure](https://github.com/aryeko/CommandAndControlSystem-LDS/wiki/Sprint-3)
