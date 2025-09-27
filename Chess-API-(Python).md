## `class Board`
| Field | Description |
| --- | --- |
| `get_legal_moves() -> list[Move]` | Returns a list containing all legal moves on the board that its player could play. |
| `is_white_turn() -> bool` | Returns true if it is white's turn. |
| `is_black_turn() -> bool` | Returns true if it is black's turn. |
| `skip_turn() -> None` | Skips the current player's turn. You can't skip moves in the actual game, but this can be helpful for some search strategies. |
| `in_check() -> bool` | Returns true if the board position places its player in check. |
| `in_checkmate() -> bool` | Returns true if the board position places its player in checkmate. |
| `in_draw() -> bool` | Returns true if the board position is a draw, the 50 moves limit has been reached, or a threefold repetition has occurred. |
| `can_castle_kingside(color: PlayerColor) -> bool` | Returns true if the player indicated by `color` has kingside castling rights. |
| `can_castle_queenside(color: PlayerColor) -> bool` | Returns true if the player indicated by `color` has queenside castling rights. |
| `get_game_state() -> GameState` | Returns a `GameState` indicating in which way the current board is the end of the game, or `GameState.GAME_NORMAL` if it hasn't. This is about the same cost as `in_check` and similar methods. |
| `zobrist_key() -> int` | Returns a hash of the current board. |
| `make_move(move: Move) -> None` | Plays the move on the board, updating the board state accordingly. |
| `undo_move() -> None` | Reverts the last move made on the board. This can be called multiple times to revert a sequence of moves. It is an error to call this method if a move has not been made. |
| `get_bitboard(color: PlayerColor, piece_type: PieceType) -> BitBoard` | Returns the `BitBoard` associated with the given player color and piece type. |
| `get_piece_from_index(self, index: int) -> Optional[PieceType]` | Returns the type of piece on the board square at the given index. Square index travels from 0 left-to-right, bottom-to-top from white's perspective. That is, index 0 is a1, index 7 is h1, index 63 is h8. May return `None` if square is empty. |
| `get_piece_from_bitboard(self, bitboard: BitBoard) -> Optional[PieceType]` | Returns the type of piece on the square set on the given bitboard. This function expects a bitboard with a single bit set, such as the kind you would get from a `Move`. May return `None` if square is empty. |
| `get_color_from_index(self, index: int) -> Optional[PlayerColor]` | Returns the color of piece on the square at the given index. Square index travels from 0 left-to-right, bottom-to-top from white's perspective. That is, index 0 is a1, index 7 is h1, index 63 is h8. May return `None` if square is empty. |
| `get_color_from_bitboard(self, bitboard: BitBoard) -> Optional[PlayerColor]` | Returns the color of piece on the square set on the given bitboard. This function expects a bitboard with a single bit set, such as the kind you would get from a `Move`. May return `None` if square is empty. |
| `clone(self) -> Board` | Returns a clone of the board. |
| `get_full_moves(self) -> int` | Returns the number of full moves elapsed on the board. This value begins at 1, and increments each time black makes a move. |
| `get_half_moves(self) -> int` | Returns the number of half moves elapsed on the board. This value begins at 0, increments each time either player makes a move, and resets to 0 upon pawn moves or captures. |

## `class Move`
| Field | Description |
| --- | --- |
| `origin: BitBoard` | A `BitBoard` with a single bit set at the start square of this move. |
| `target: BitBoard` | A `BitBoard` with a single bit set at the destination square of this move. |
| `promotion: PieceType` | A `PieceType` indicating the type of piece that would replace a pawn if this move caused a promotion. |
| `castle: bool` | True if this move is castling. |
| `capture: bool` | True if this move captures a piece. |

## `class API`
| Field | Description |
| --- | --- |
| `@classmethod get_board() -> Board` | Returns the `Board` currently being played. |
| `@classmethod push(move: Move) -> None` | Submits the move to be played at the end of the turn. This method may be called multiple times during a turn, in which case the latest move submitted will be played at the end of the turn. |
| `@classmethod done() -> None` | Ends the turn for this bot. The latest move submitted with `push()` will be played. |
| `@classmethod get_time_millis() -> int` | Returns the remaining time for this bot, in milliseconds. |
| `@classmethod get_opponent_time_millis() -> int` | Returns the remaining time for the opposing bot, in milliseconds. |
| `@classmethod get_elapsed_time_millis() -> int` | Returns the time that has passed since the start of the turn. |
| `@classmethod get_index_from_bitboard(bitboard: BitBoard) -> int` | Returns a square index equivalent to the square indicated by the given bitboard. This function expects a bitboard with a single bit set, such as the kind you would get from a Move struct. |
| `@classmethod get_bitboard_from_index(index: int) -> BitBoard` | Returns a bitboard equivalent to the square indicated by the given index. Square index travels from 0 left-to-right, bottom-to-top from white's perspective. That is, index 0 is a1, index 7 is h1, index 63 is h8. |
| `@classmethod get_opponent_move() -> Move` | Returns the most recent move made by the opponent. If no such move has been made (i.e. it is the first turn as white), this will return a move with all fields set to zero. |

## `class PieceType(Enum)`
| Field | Description |
| --- | --- |
| `PAWN` | 1|
| `BISHOP` | 2|
| `KNIGHT` | 3|
| `ROOK` | 4|
| `QUEEN` | 5|
| `KING` | 6|

## `class GameState(Enum)`
| Field | Description |
| --- | --- |
| `GAME_CHECKMATE` | -1|
| `GAME_NORMAL` | 0|
| `GAME_STALEMATE` | 1|

## `class PlayerColor(Enum)`
| Field | Description |
| --- | --- |
| `WHITE` | 0|
| `BLACK` | 1|
