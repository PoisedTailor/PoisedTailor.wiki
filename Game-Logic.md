All topics related to Game Logic will be placed in this wiki page.

Using readline for testing on the fly;

# Game Logic Functions  
**constructor/initialize** *new Board([#rows], [#columns], [operation], [target], [difficulty]);*  
  
Creates an instance of *Board*, and takes in optional parameters of *#rows*(the number of rows in the board), *#columns*(the number of columns in the board), *operation*(the operation to be performed for matching number tiles), *target*(the target quantity needed for a match), and *difficulty*(the difficulty of the game, which potentially affects the values of number tiles on the board and the size of the board). Default values are *#rows* = 12, *#columns* = 6, *operation* = 'addition', *target* = 9, *difficulty* = 1.  

    var testboard = new Board;          //creates new board with default values  
    var testboard2 = new Board(10, 5);  //creates new board with set rows and columns  

**swap** *Board.swap([tuple], [tuple], [callback], [callback]);*  

Swaps two number tiles on the board. Tiles to be swapped must be neighbors and must be within the bounds of the board.