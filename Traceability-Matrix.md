| Req ID | Functional Requirement | M/O | Status  | DD Section ID | Software Module(s) | Use Case | Test Case | Tested In | Implemented In | Additional Comments |
| --------------------|:------------------------------:|:-----:|:-----:|:-------------:|:-------------:| :-------------:|:--------:|:---------:|:---------:|:---------|
| REG.1 | Next user roles exist in the system: Administrator, Driver, Customer User | M | - | - | None | - | - | - | - | - |
| REG.2 | Customer can register in system himself | M | - | - | None | - | - | - | - | - |
| REG.3 | Administrator can create, delete or edit driver accounts | M | - | - | None | - | - | - | - | - |
| REG.4 | It is possible to perform taxi ordering without registration | M | - | - | None | - | - | - | - | - |
| REG.5 | System should validate all fields in place for correct entry | M | - | - | None | - | - | - | - | - |
| REG.6 | When user registers, confirmation letter with confirmation link should be sent to user’s e-mail address. | O | - | - | None | - | - | - | - | - |
| REG.7 | Account blocking is performed by an Administrator | O | - | - | None | - | - | - | - | - |
| ROL.1 | The system should provide possibility to any user from Internet to register as Customer User | M | - | - | None | - | - | - | - | - |
| ROL.2 | Administrator is able to change tariffs and review reports. | M | - | - | None | - | - | - | - | - |
| ROL.3 | Administrator is able to assign driver to a particular car | M | - | - | None | - | - | - | - | - |
| ROL.4 | Administrator can create, delete and edit groups and assign any number of users to groups | M | - | - | None | - | - | - | - | - |
| ROL.5 | Administrator can assign role per user or per groups | M | - | - | None | - | - | - | - | - |
| ROL.6 | Customer User can choose the address from his personal list to order a taxi (home address, office address, café address) | M | - | - | None | - | - | - | - | - |
| ROL.7 | Customer User can edit his TO - change the destination address or ordered time | M | - | - | None | - | - | - | - | - |
| ROL.8 | Customer User can leave a comment about his trip after TO was completed | O | - | - | None | - | - | - | - | - |
| ROL.9 | Driver is able to accept and conduct taxi order | M | - | - | None | - | - | - | - | - |
| PRQ.1 | The system should allow any user from Internet to access its taxi order placement functionality. | M | - | - | None | - | - | - | - | - |
| PRQ.2 | The system should provide an ability for users to order a taxi asap | M | - | - | None | - | - | - | - | - |
| PRQ.3 | The system should provide an ability for users to order a taxi in advance | M | - | - | None | - | - | - | - | - |
| PRQ.4 | The system should provide an ability for users to order a “Sober driver” service   | M | - | - | None | - | - | - | - | - |
| PRQ.5 | The system should provide an ability for users to order “Convey corporation employees” service (in this case drivers should take people at several places and deliver them to the corporation) | M | - | - | None | - | - | - | - | - |
| PRQ.6 | The system should provide an ability for users to order “Guest delivery” service | O | - | - | None | - | - | - | - | - |
| PRQ.7 | The system should provide an ability for users to a cargo taxi (in case user needs a truck for his removal) | O | - | - | None | - | - | - | - | - |
| PRQ.8 | The system should provide an ability for users to a taxi for long term : one car for 4+ hours (in this case user may not specify his destination address) | O | - | - | None | - | - | - | - | - |
| PRQ.9 | The system should provide an ability for users to order “Meet my guest”  service (in this case the driver will wait for user’s guest in the airport, railway/bus station with guest’s name placing on the table) | M | - | - | None | - | - | - | - | - |
| PRQ.10 | The system should provide an ability for users to order “Celebration taxi” service: 5+  cars for a 8+ hours (in this case user may not specify his destination address)  | O | - | - | None | - | - | - | - | - |
| PRQ.11 | The system should provide an ability for users to order foodstuff delivery | O | - | - | None | - | - | - | - | - |
| PRQ.12 | The system should provide an ability for users not to specify their current address (it will be calculated automatically - geolocation). | M | - | - | None | - | - | - | - | - |
| PRQ.13 | The system should provide an ability for users to specify their current address if they want | M | - | - | None | - | - | - | - | - |
| PRQ.14 | The system should provide an ability for users to select additional options while ordering taxi. | M | - | - | None | - | - | - | - | - |
| PRQ.15 | The system should provide an ability for users to specify few destination addresses | O | - | - | None | - | - | - | - | - |
| PRQ.16 | The system should indicate TO destination on map. | M | - | - | None | - | - | - | - | - |
| PRQ.17 | Registered and authorized Customer User is able to review own Taxi Orders (taxi order history) | O | - | - | None | - | - | - | - | - |
| PRQ.18 | Registered and authorized Customer User may not use the ordered taxi. In this case TO status will change to “Refused” and user’s phone will be included into “black list”. Next time the TO price for this user will be higher. If user orders taxi and then ignores it for 3 times –the user should be notified about his sending to “black list” and next time  user’s order will not be proceeded by taxi system.  | M | - | - | None | - | - | - | - | - |
| PRQ.19 | The system should indicate taxi route on map.  | M | - | - | None | - | - | - | - | - |
| PRQ.20 | Users are able to review existing TOs that correspond to their Customer Account on the map. | O | - | - | None | - | - | - | - | - |
| ACK.1 | The system should provide ability to create a new Taxi Order with Status “Queued” for a Customer User  | M | - | - | None | - | - | - | - | - |
| ACK.2 | The system shall provide ability to send to processing the created Taxi Order. Driver can accept this TO. Once accepted, order is in state “Assigned”  | M | - | - | None | - | - | - | - | - |
| ACK.3 | When Driver picks up Customer User TO changes its state to “In Progress”  | M | - | - | None | - | - | - | - | - |
| ACK.4 | As long as driver and customer are getting to destination, TO has status “In progress”.    | M | - | - | None | - | - | - | - | - |
| ACK.5 | When Customer User gets his destination, TO changes its state from “In progress” to “Completed”  | M | - | - | None | - | - | - | - | - |
| ACK.6 | TO with status “Completed” are displayed as history on Customer and Driver dashboards  | M | - | - | None | - | - | - | - | - |
| ACK.7 | User is able to review existing TOs in own dashboard  | M | - | - | None | - | - | - | - | - |
| ACK.8 | System should calculate price for each TO immediately after current and destination addresses were filled  | M | - | - | None | - | - | - | - | - |
| ACK.9 | System should mark TO path on map  | M | - | - | None | - | - | - | - | - |
| ACK.10 | The system should allow Customer User to enter the Location for each Taxi Order   | M | - | - | None | - | - | - | - | - |
| ACK.11 | The system should provide to set different Taxi Price on one route for different car category, time, day of week.  | M | - | - | None | - | - | - | - | - |
| RI.1 | The system should document Cars and provide ability to create one.   | M | - | - | None | - | - | - | - | - |
| RI.2 | The system should document Drivers as entities linked with Cars.   | M | - | - | None | - | - | - | - | - |
| RI.3 | The system should allow deleting of Cars and Drivers.   | M | - | - | None | - | - | - | - | - |
| RI.4 | The system should take into account dependencies between cars category and taxi order price.   | M | - | - | None | - | - | - | - | - |
| RI.5 | The system should allow creating Cars only by Admin.   | M | - | - | None | - | - | - | - | - |
| RI.6 | The system should allow creating Drivers and linking it to Cars by Admin.   | M | - | - | None | - | - | - | - | - |
| RI.7 | The system should store available driver license for each Driver   | O | - | - | None | - | - | - | - | - |
| TRK.1 | System provides tracking number for user when placing taxi order is completed.   | M | - | - | None | - | - | - | - | - |
| TRK.2 | Tracking number is unique. Only one tracking number per TO exists.   | M | - | - | None | - | - | - | - | - |
| TRK.3 | TO that was entered by user, is placed into queue.  | M | - | - | None | - | - | - | - | - |
| DSH.1 | Driver, Administrator, Customer User are operating their own dashboards.  | M | - | - | None | - | - | - | - | - |
| DSH.2 | Dashboard for Driver consists of TOs that are in “Queued”, “Updated”, “Assigned” to this particular driver, “In progress” - conducted by this particular driver.  | M | - | - | None | - | - | - | - | - |
| DSH.3 | Driver Dashboard also displays TO history - it allows driver to view his “Completed” TO.  | O | - | - | None | - | - | - | - | - |
| DSH.4 | Dashboard for Customer User consists of TOs  that were created by this user.  | M | - | - | None | - | - | - | - | - |
| DSH.5 | Registered and logged in customer user can review their past and ongoing TO on user dashboard.  | M | - | - | None | - | - | - | - | - |
| DSH.6 | For non-logged in users it should be possible to review TO by specifying tracking number. In this case user dashboard is displayed with 1 TO.  | M | - | - | None | - | - | - | - | - |
| DSH.7 | Admin user can view dashboard of any user.  | O | - | - | None | - | - | - | - | - |
| DSH.8 | It should be possible to add comments to TOs (positive or negative feedback). Comments are visible to all users who can see this TO.  | O | - | - | None | - | - | - | - | - |
| EML.1 | The system should send e-mails to users, based on business rules.  | M | - | - | None | - | - | - | - | - |
| EML.2 | The system should notify users via personal e-mails, and via e-mails sent to user groups.  | M | - | - | None | - | - | - | - | - |
| EML.3 | The system should notify users when TO changes its state from “Queued” to “In progress” with corresponding information  | M | - | - | None | - | - | - | - | - |
| EML.4 | The system should notify driver when TO changes its state from “Queued” to “Updated” with corresponding information  | M | - | - | None | - | - | - | - | - |
| EML.5 | The system should notify users when TO changes its state from “Assigned” to “Refused” with corresponding information  | M | - | - | None | - | - | - | - | - |
| EML.6 | The system should notify users when TO changes its state from “In progress” to “Completed” with corresponding information  | M | - | - | None | - | - | - | - | - |
| EML.7 | The system should notify users when his account is included to “black list”  | M | - | - | None | - | - | - | - | - |
| INT.1 | The system should integrate with map service  | M | - | - | None | - | - | - | - | - |
| INT.2 | At least 1 business operation can be performed directly from map window.  | M | - | - | None | - | - | - | - | - |
| REP.1 | The system should generate reports and apply filters.  | M | - | - | None | - | - | - | - | - |
| REP.2 | The system should provide report functionality to user groups based on access rules.  | M | - | - | None | - | - | - | - | - |
| REP.3 | The system should create RI reports  | M | - | - | None | - | - | - | - | - |
| REP.4 | The system should provide TO reports  | M | - | - | None | - | - | - | - | - |
| REP.5 | System should provide an ability to export any prepared report into Excel format.  | M | - | - | None | - | - | - | - | - |
| DP.1 | At least 100 cars exist in system  | M | - | - | None | - | - | - | - | - |
| DP.2 | At least 10000 TOs exist in system  | M | - | - | None | - | - | - | - | - |
| DP.3 | At least 1000 users exist in system  | M | - | - | None | - | - | - | - | - |