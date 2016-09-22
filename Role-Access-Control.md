<<<<<<< HEAD
##  Role based Access Control (Authorization)

### Functionality 
- <Functionality 1> A person should be redirected to the home page.

### Views of Functionality
- <View 1> A left sidenav with the functionalities for the type of login - Placement Officer or Coordinator.
- <View 2> A right sidenav showing Activity list for the type of login - Placement Officer or Coordinator.
- <View 3> A footer common to both types of login. 

### Roles using the Functionality
- <Role 1> Placement Officer or Coordinator - They should use the page to carry out all their functionalities. 

### Json Structure for SideNav
- {
-    "sidenav": [
-      {  
-            "state": "officerprofile.home",
-            "title": "Officer Functions",
-            "icon":"Home",
-            "seq": 1
-        }, {
-            "state": "coordinatorprofile.home",
-            "title": "Coordinator Functions",
-            "icon":"Home",
-            "seq": 5       
-        }
-     ]
- }
=======
##  Role based Access Control (Authorization)

### Functionality 
- <Functionality 1> : A person should be redirected to the view depending upon whether he is Admin,PC,Candidate or Employer.

### Views of <Functionality>
- <View 1> : Different view based on the role of the person logged in.

### Roles using the <Functionality>
- <Role 1> : Admin, Placement-Coordinator, Candidate and Employer 
>>>>>>> 7b05a4d838fb0a4799337f1ac2c180df8d406430
