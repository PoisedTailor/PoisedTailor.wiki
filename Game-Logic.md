All topics related to Game Logic will be placed in this wiki page.

Using readline for testing on the fly;

# Game Logic Functions  
**constructor/initialize** *new Board([#rows], [#columns], [operation], [target], [difficulty]);*  
  
> Creates an instance of *Board*, and takes in optional parameters of *#rows*(the number of rows in the board), *#columns*(the number of columns in the board), *operation*(the operation to be performed for matching number tiles), *target*(the target value needed for a match), and *difficulty*(the difficulty of the game, which potentially affects the values of number tiles on the board and the size of the board).  
Default values are *#rows* = 12, *#columns* = 6, *operation* = 'addition', *target* = 9, *difficulty* = 1.  

    var testboard = new Board;            //creates new board with default values  
    var testboard2 = new Board(10, 5);    //creates new board with set rows and columns  

**swap** *Board.swap(tuple1, tuple2, [callback1], [callback2]);* or  
**makeSwap** *Board.makeSwap(tuple1, tuple2, [callback1], [callback2]);*

> Swaps two number tiles represented by tuples ([row, column]) on the board. **swap** must be called with two tuples passed in to indicate the swap, but the callback functions are optional parameters. Tiles to be swapped must be neighbors and must be within the bounds of the board. **swap** will check for valid tuples by calling **isValidSwap/isValid**, swap the two number tiles, remove number tiles that equal the target value upon swap, and replace the removed tiles with newly generated numbers. Callbacks can be used to directly interact with the number tiles being swapped. Returns board object.  

    testboard.swap([0,0],[0,1]);          //swaps tile at [0,0] with tile at [0,1]  

**get** *Board.get(attribute);*  

> Takes a string or array as a parameter and returns that property from the board object.  

    testboard.get('board');               //returns the board of number values


**isValidSwap** *Board.isValidSwap(tuple1, tuple2);* or  
**isValid** *Board.isValid(tuple1, tuple2);*  

> Checks to make sure that the two tuples passed in are able to be swapped, in that it first calls **isInBounds** to verify that the tuple is within the bounds of the board, verifies that the two tuples are neighboring tuples, and then calls **operatesToTarget/operates** to check for a match on target. Returns true if swap is valid and false if not.  

    testboard.isValidSwap([0,0],[0,1]);   //returns true
    testboard2.isValidSwap([0,0],[0,2]);  //returns false  

**isInBounds** *Board.isInBounds(tuple, [board]);*  

> Checks to make sure that the tuple passed in is within the bounds of the board. Called by **isValidSwap/isValid** as verification. Returns true if tuple is in bounds of board and false if not.  

    testboard.isInBounds([0,0]);          //returns true
    testboard2.isInBounds([12,8]);        //returns false

**operatesToTarget** *Board.operatesToTarget(tuple1, tuple2, [target], [operation], [board]);* or  
**operates** *Board.operates(tuple1, tuple2, [target], [operation], [board]);*  

> Checks to make sure that that a match on target exists upon swapping of the two tuples. Called by **isValidSwap/isValid** as verification. Returns true if swap leads to match on target and false if not.  

    testboard.operates([0,0],[0,1])       //returns true if swap leads to match on target  
