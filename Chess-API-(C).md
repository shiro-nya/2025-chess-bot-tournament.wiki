## Global functions
| Field | Description |
| --- | --- |
| `Board *chess_get_board()` | Returns the `Board` currently being played. Caller is responsible for freeing the returned board using `chess_free_board()`. |
| `void chess_free_board(Board *board)` | Free function for Board objects. Releases memory in used by the board. |
| `Board *chess_clone_board(Board *board)` | Returns a clone of the given board. The clone is not a deep clone, but uses reference counting to ensure reused shallow objects are not freed early. Caller must free the board with `free_board`. |
| `Move *chess_get_legal_moves(Board *board, int *len_moves)` | Returns an array containing all legal moves on the board that its player could play. The array's length is stored in `len_moves`. Caller is responsible for freeing the array. |
| `void chess_free_moves_array(Move *moves)` | Free function for Move arrays, such as the one returned from `get_legal_moves`. This is exactly identical to stdlib `free` under the hood and they can be used interchangeably, it mostly exists so people making bindings to this API don't need to depend on `stdlib.h`. |
| `bool chess_is_white_turn(Board *board)` | Returns true if it is white's turn. |
| `bool chess_is_black_turn(Board *board)` | Returns true if it is black's turn. |
| `void chess_skip_turn(Board *board)` | Skips the current player's turn. You can't skip moves in the actual game, but this can be helpful for some search strategies. |
| `bool chess_in_check(Board *board)` | Returns true if the board position places its player in check. |
| `bool chess_in_checkmate(Board *board)` | Returns true if the board position places its player in checkmate. |
| `bool chess_in_draw(Board *board)` | Returns true if the board position is a draw, the 50 moves limit has been reached, or a threefold repetition has occurred. |
| `bool chess_can_castle_kingside(Board *board, PlayerColor color)` | Returns true if the player indicated by `color` has kingside castling rights. |
| `bool chess_can_castle_queenside(Board *board, PlayerColor color)` | Returns true if the player indicated by `color` has queenside castling rights. |
| `GameState chess_get_game_state(Board *board)` | Returns a `GameState` indicating in which way the current board is the end of the game, or `GameState.GAME_NORMAL` if it hasn't. This is about the same cost as `chess_in_check` and similar methods. |
| `uint64_t chess_zobrist_key(Board *board)` | Returns a hash of the board. |
| `void chess_make_move(Board *board, Move move)` | Plays the move on the board, updating the board state accordingly. |
| `void chess_undo_move()` | Reverts the last move made on the board. This can be called multiple times to revert a sequence of moves. It is an error to call this method if a move has not been made. |
| `BitBoard chess_get_bitboard(Board *board, PlayerColor color, PieceType piece_type)` | Returns the `BitBoard` associated with the given player color and piece type. |
| `int chess_get_full_moves(Board *board)` | Returns the full move counter for the board. This number starts at 1, and increments each time black moves. |
| `int chess_get_half_moves(Board *board)` | Returns the half move counter for the board. This number starts at 0, and increments each time black or white move. It resets to zero each time a pawn is moved or a capture occurs. |
| `void chess_push(Move move)` | Submits the move to be played at the end of the turn. This method may be called multiple times during a turn, in which case the latest move submitted will be played at the end of the turn. |
| `void chess_done()` | Ends the turn for this bot. The latest move submitted with `chess_push()` will be played. |
| `uint64_t chess_get_time_millis()` | Returns the remaining time for this bot, in milliseconds. |
| `uint64_t chess_get_opponent_time_millis()` | Returns the remaining time for the opposing bot, in milliseconds. |
| `uint64_t chess_get_elapsed_time_millis()` | Returns the time that has passed since the start of the turn. |
| `PieceType chess_get_piece_from_index(Board *board, int index)` | Returns the type of piece on the board square at the given index. Square index travels from 0 left-to-right, bottom-to-top from white's perspective. That is, index 0 is a1, index 7 is h1, index 63 is h8. |
| `PieceType chess_get_piece_from_bitboard(Board *board, BitBoard bitboard)` | Returns the type of piece on the square set on the given bitboard. This function expects a bitboard with a single bit set, such as the kind you would get from a Move struct. |
| `PlayerColor chess_get_color_from_index(Board *board, int index)` | Returns the color of piece on the square at the given index. Square index travels from 0 left-to-right, bottom-to-top from white's perspective. That is, index 0 is a1, index 7 is h1, index 63 is h8. |
| `PieceType chess_get_color_from_bitboard(Board *board, BitBoard bitboard)` | Returns the color of piece on the square set on the given bitboard. This function expects a bitboard with a single bit set, such as the kind you would get from a Move struct. |
| `int chess_get_index_from_bitboard(BitBoard bitboard)` | Returns a square index equivalent to the square indicated by the given bitboard. This function expects a bitboard with a single bit set, such as the kind you would get from a Move struct. |
| `BitBoard chess_get_bitboard_from_index(int index)` | Returns a bitboard equivalent to the square indicated by the given index. Square index travels from 0 left-to-right, bottom-to-top from white's perspective. That is, index 0 is a1, index 7 is h1, index 63 is h8. |
| `Move chess_get_opponent_move()` | Returns the last move made by the opponent. If no such move has been made (i.e. it is the first turn as white), all fields in the returned move will be zero. |

## `typedef Move`
| Field | Description |
| --- | --- |
| `BitBoard from` | A `BitBoard` with a single bit set at the start square of this move. |
| `BitBoard to` | A `BitBoard` with a single bit set at the destination square of this move. |
| `PieceType promotion` | A `PieceType` indicating the type of piece that would replace a pawn if this move caused a promotion. |
| `bool castle` | True if this move is castling. |
| `bool capture` | True if this move captures a piece. |

## `enum PieceType`
| Field | Description |
| --- | --- |
| `PAWN` | 1|
| `BISHOP` | 2|
| `KNIGHT` | 3|
| `ROOK` | 4|
| `QUEEN` | 5|
| `KING` | 6|

## `enum GameState`
| Field | Description |
| --- | --- |
| `GAME_CHECKMATE` | -1|
| `GAME_NORMAL` | 0|
| `GAME_STALEMATE` | 1|

## `enum PlayerColor`
| Field | Description |
| --- | --- |
| `WHITE` | 0|
| `BLACK` | 1|
