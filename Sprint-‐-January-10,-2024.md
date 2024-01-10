THINGS TO DO:

Functions:
CanSelectPiece(int square[2], int player_turn)
/* Take an array square that contains the index of the square on the board selected,
   which returns a boolean value for if the current player can select and move this piece */

FindLegalMoves(IDK)
/* Returns a list of all legal moves the player can make */

FindLegalMovesSelectedPiece(IDK)
/* Returns a list of all legal moves for the selected Piece */

UpdateBoard(idk)
/* updates the board when a move is made */


Updates:

Update DrawBoard:
	- Include selected piece and whatever FindLegalMovesSelectedPiece returns as parameters
	- Update functionality so that if a piece is selected, make it highlight the selected spaces that are legal moves
	- Update functionality so that the space of the previous move is highlighted