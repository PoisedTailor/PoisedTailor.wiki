All topics related to Game Logic will be placed in this wiki page.

Using readline for testing on the fly;

# Game Logic Functions  
**constructor/initialize** *new Board([#rows], [#columns], [operation], [target], [difficulty]);*  
  
Creates an instance of *Board*, and takes in optional parameters of *#rows*(the number of rows in the board), *#columns*(the number of columns in the board), *operation*(the operation to be performed for matching number tiles), *target*(the target value needed for a match), and *difficulty*(the difficulty of the game, which potentially affects the values of number tiles on the board and the size of the board). Default values are *#rows* = 12, *#columns* = 6, *operation* = 'addition', *target* = 9, *difficulty* = 1.  

    var testboard = new Board;          //creates new board with default values  
    var testboard2 = new Board(10, 5);  //creates new board with set rows and columns  

**swap** *Board.swap([tuple1], [tuple2], [callback1], [callback2]);* or  
**makeSwap** *Board.makeSwap([tuple1], [tuple2], [callback1], [callback2]);*

Swaps two number tiles represented by tuples ([row, column]) on the board. Board.swap must be called with two tuples passed in to indicate the swap, but the callback functions are optional parameters. Tiles to be swapped must be neighbors and must be within the bounds of the board. Board.swap will check for valid tuples, swap the two number tiles, remove number tiles that equal the target value upon swap, and replace the removed tiles with newly generated numbers. Callbacks can be used to directly interact with the number tiles being swapped.  

    testboard.swap([0,0],[0,1]);        //swaps tile at [0,0] with tile at [0,1]  

**swapForce** *Board.swapForce([tuple1], [tuple2], [callback1], [callback2]);*  

**isInBounds** *Board.isInBounds([tuple], [board]);*  

**isValidSwap** *Board.isValidSwap([tuple1], [tuple2]);* or  
**isValid** *Board.isValid([tuple1], [tuple2]);*  