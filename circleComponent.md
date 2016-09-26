## Circles 
   * a circle is a logical group which can be of any type .it is a group of people   

### Functionality

1. Create a circle:- a circle can be created by system admin,officer ,or coordinator or it can be created by system to provide grouping.     
2. Add the people to the circle:-
   * system admin can add the manager to the circle
   * officer can add the coordinator to the circle.
   * coordinator can add the candidate and jobs to the circle (this circle should be dynamic). 
3. People can join the circle.
4. people can exit from the circle.
   *  people can exit by them selves.
   *  any superior person can remove the by the group.   

### views of Functionality

1. In System admin starting page there will we one link or tab for circles.
   inside it.
    * create circle button.
2. Add participant button :- it will be inside the circle or group.
3. Join the circle 
   * it will come inside the coordinator profile page.
   * it will come inside the candidate profile page.
4. exit from the circle
   * officer ,coordinator, candidate will get the exit from the circle button in circle they are already added.  
   * superior person will get the remove from the circle button to remove the officer ,coordinator, candidate.

### Roles 
 1. P.C. will be using it.
 2. System Admin use it. 
 3. candidate will use it

### Json for Circle
	[
	     circle:{
	            id:index,
	            name:text,
	            personAdded:[{Person1},{Person2},{Person3}],
	            circleDiscription:text,
                    circleType:["forGroup","public","onlyMe"],
                    picture:'url'
	     }

	]
         
        (or)

        [
		     circle:{
		            id:index,
		            name:text,
		            personAdded:[{Person1},{Person2},{Person3}],
		            circleDiscription:text,
                            circleType:["forGroup","public","onlyMe"],
                            picture:'url'
		            circle:{
		                  id:index,
		                  name:text,
		                  personAdded:[{Person1},{Person2},{Person3}],
		                  circleDiscription:text,
                                  circleType:["forGroup","public","onlyMe"],
                                  picture:'url'
		             }
		     }

		]

### examples 
- Location can be a circle :- 
  * System admin can create circle Add coordinator or officer to the circle.
  * coordinator can create circle and add candidate or jobs to that circle.
- Industrious can be a circle :- 
  * System admin can create circle Add coordinator or officer to the circle.
  * coordinator can create circle and add candidate or jobs to that circle.

### wire Frames of circles
- https://samarth-stackroute.slack.com/messages/wave-9/details/