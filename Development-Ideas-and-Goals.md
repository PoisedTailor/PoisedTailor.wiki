Page to store ideas that we want to implement for the project

1. basic arithmetic +,-,*,/ (operations) - implement a decision tree based on the number of points accrued>=max number of points allowed to progress to next more difficult board, new more difficult board will appear and next level will be indicated by 'success!', etc.

2. more boards will increase in difficulty by including more operations, size of board, and indicating the number of elements needed to equal the value chosen

3. transitions between boards will look and feel a lot like candy crush


### Technologies Used  
React.js  
Angular.js  
Express.js  
Node.js  
MongoDB  

### Team roles  
Front-End (Integration and Graphics): Adrian and Philip  
Game Logic: Pranay and Alex

### MVP Goals  
Front-End  
* Display the Game Board  
* Display value of tile  
* Display the score/highscore  
* Display changing tiles  
* Display time  
* Accept user input to play the game  
* User login page  

Back-End  
* User login system  
* DB to track scores  

Game Logic  
* Create a new board  
* User input for swapping  
* 1 level of difficulty  
* Operation: addition  
* Detect matches  
* 1-off check/possible moves  
* Board check  
* Keep track of score  
* Update board  
* Point system  
* Timer
* To Win: Score x number of points within y amount of time

### Solo Week Expectations  
By Tuesday January 27  
Alex: Get TravisCI implemented, tests written for gameboard service  
Pranay: Work on API  
Adrian: Get all display stuff(timer, score) working and wired  
Philip: Work with Adrian on front-end. TBD  

### Status Updates
Friday, Jan 23  
Front-End  
Worked with React, spent time figuring out how to render page with React. Set up different software, worked with ng-React, set up environment. Plan to set up continuous deployment with Azure  
Game-Logic  
Built out most of game logic, plan to be finished or almost finished by lunchtime. All logic is contained in one file, functions will be called to get state of the board.  Can create the board, set board, calculate for in-bounds.

###Sunday, Jan 25 (by Pranay)
####Game-Logic 
Built out most of the necessary game logic. 
Personal Wishlist: 
+ refactor to use graphs (array of arrays is turning out to be more of a headache than its worth; in    part due to neighbor and neighbor-of-neighbor recognition)
+ start using react to render


