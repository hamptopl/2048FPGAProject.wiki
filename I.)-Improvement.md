There are a few different improvements that we would like to implement. 

The first improvement to our game would be displaying the actual numbers instead of different colors. This could be done through our blocks.v module where we would have to have the set design for each number and call the module to display the numbers when needed. 

Adding on to the first improvement, the next improvement would be for the game to go up to 2048. With our color code and how our code is implemented, there are only 8 total colors that can be used in the game. Because of this, we would have to overlap colors to be different numbers (red would have to be 2 or 256). Displaying numbers would easily fix this problem. 

The last improvement that we could think of is when you move a box, move it one by one. For example, say the top row has numbers [2, 2, 4, 8]. In our version of the game, a move to the right will produce [0, 0, 0, 16] for that row. In the actual game of 2048, the result would be [0, 4, 4, 8] making you have to do another right move. This is another thing that could be fixed in our project through complex logic and checks. 