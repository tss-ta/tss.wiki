Here I posted questions about some uncertainty in functional requirements.
There are plenty of them but fill free to add some more.
* What is Taxi Order? Is special services included or it's just a point-to-point transportation?
> Taxi Order is a contract between the Customer User and Taxi Service to provide transportation services from point A to point B. 
> From low-level design side Taxi Order is plain object which have some mandatory fields and lifecycle.

* What is Resource Inventory? It's cars, or cars and drivers?
> cars and drivers
* (REG 1) Isn't there a fourth role in the system - unregistered user?

> No. Only registered user can has a role.

* (REG 4) Is there any restrictions on taxi ordering for unregistered users? 
 
> Yes, NC.KYIV.KPI.2015.TDS.ROL.6

* (REG 5) Are there any mandatory fields in user info or we can implement anything we want?

> There are no any mandatory fields in user info. It is logigal to make mandatory fields like "first name", "last name", "email" etc.

* (ROL 2, ACK 11) Is there any specific tariffing policy, i.e. some services add a value to total price and other services multiply overall price by some coefficient?

> No. Only according to NC.KYIV.KPI.2015.TDS.ACK.11, NC.KYIV.KPI.2015.TDS.RI.4, NC.KYIV.KPI.2015.TDS.PRQ.18

* (ROL 4) Can one user be in many groups or only in one?

> User can be in many groups according to ROL 4. Also role can be assigned to group or user according to ROL 5   

* (ROL 6) User needs to have some interface to add his points of interest or they should automatically be added after TO?

> As you wish. 

* (ROL 8, ACK 5, EML 6) Who sets Complete state for TO, customer or driver? 

> Driver

* (ROL 9) Is there any means for customer to contact driver for some order details or explanations?
* (PRQ 5-10) Additional services are processed like ordinary TOs or it's a completely separate functionality?

> Yes, like ordinary TO from db-level and separatly (it is not required) from ui-level.

* (PRQ 16, INT 1) Route map should be a picture or interactive object?

> According to NC.KYIV.KPI.2015.TDS.INT.2 map should be interactive object.

* (PRQ 18) Can price somehow return to its initial value? How can user be removed from blacklist?

> Out of scope.

* (PRQ 20) Existing TOs' maps should be stored as pictures or as coordinates? Map service can build different routes for the same coordinates over time.

> It would be nice stored as coordinates. Try to google (http://stackoverflow.com/questions/9296407/storing-complete-google-maps-route)

* (ACK 8) Price  for TO should dynamically change while user selects his TO options?

> Yes, in case when current and destination addresses already filled in.

* (RI 2,3) Should connection between car and driver be stored for every TO? (What If either car or driver is deleted?)

> Let set these fields as null.

* (RI 7) Only number of driver license should be stored? Or allowed vehicle types for a driver too?

> Vehicle types and expired date should be stored

* (TRK 1, DHS 6) Is tracking number supposed to be known only by respective customer? Can user be identified by this number?

> No, tracking number is for identification TO only.

* (DHS 1) Do special services need to be presented on dashboards? Or only ordinary TOs? 
* (DHS 2, EML 3-5) Updated TOs become queued or assigned? What if customer changes some critical parameters and currently assigned driver does not comply with them?
* (EML 1) Is there any implicit conditions for sending emails (not stated in other EML requirements)?

> No.

* (EML 5) Can driver refuse a TO and what system should do with it?
* (INT 2) What kind of operation should be performed from map window? Can it be start and destination points selection? 
* (REP 2) Every group has to obtain rights to view some kind of report from admin?  

> Yes
 
* (REP 3) Only admin user has access to all TOs, drivers and cars? Any user can get access to other user’s data through reports (assuming he was granted with view report rights by admin)?
* (DP 2) Any special services have to be presented in those 10000 TOs?
* (OOS 1) No means for addition of another language should be provided?
* (OOS 2) What is meant by location management? Is it translation of addresses into coordinates and vice versa?

Some new questions
* Does any mechanic for TO matching or assigning to drivers need to be implemented? Especially for Celebration taxi service.
* There is nothing said in requirements about some interface for driver to view queued TOs. can he view all queued TOs or only suitable for him?
* Can one registered user have many roles or only one? I.e. can admin order a taxi?