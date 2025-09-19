# Global Functions
| Field                               | Description                                                                                                                   |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `push(r#move: impl Into<Move>)`     | Submit a move to be played at the end of the turn. This can be called multiple times, and will overwrite the last move played |
| `done()`                            | Finish the current move and wait until it is your turn again                                                                  |
| `get_time_millis() -> i64`          | Get the time remaining for this bot                                                                                           |
| `get_time_opponent_millis() -> i64` | Get the time remaining for the opponent's bot                                                                                 |
| `get_elapsed_time_millis() -> i64`  | Get the total time this match has been going on for                                                                           |

# `struct Board`
| Field                                                                               | Description                                                                                               |
| ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `Board::get() -> Board`                                                             | Gets the board currently being played                                                                     |
| `Board::get_legal_moves(&self) -> BoardMoves`                                       | Return all legal moves for a given position of the board                                                  |
| `Board::is_white_turn(&self) -> bool`                                               | Is it currently white's turn?                                                                             |
| `Board::skip_turn(&mut self)`                                                       | Skip a turn (not possible when actually playing chess, can be useful when searching)                      |
| `Board::in_check(&self) -> bool`                                                    | Is the board's player in check?                                                                           |
| `Board::in_checkmate(&self) -> bool`                                                | Is the board's player in checkmate?                                                                       |
| `Board::in_draw(&self) -> bool`                                                     | Is the board's position a draw?                                                                           |
| `Board::can_kingside_castle(&self, color: PlayerColor) -> bool`                     | Can `color` castle kingside?                                                                              |
| `Board::can_queenside_castle(&self, color: PlayerColor) -> bool`                    | Can `color` castle queenside?                                                                             |
| `Board::is_game_ended(&self) -> GameState`                                          | If not `GameState::Normal`, then the game has ended                                                       |
| `Board::zobrist_key(&self) -> u64`                                                  | Get a hash of the board                                                                                   |
| `Board::make_move(&mut self, r#move: Move)`                                         | Make a move on the board and update state                                                                 |
| `Board::undo_move(&mut self)`                                                       | Undo a move on the board. This can be called multiple times                                               |
| `Board::get_bitboard(&self, color: PlayerColor, piece_type: PieceType) -> BitBoard` | Get the bitboard for a given player color and piece type                                                  |
| `Board::get_piece_from_index(&self, index: i32) -> PieceType`                       | Get the type of a piece from its index (starting with zero in the top left of the board and moving right) |
| `Board::get_piece_from_bitboard(&self, bitboard: BitBoard) -> PieceType`            | Get a piece from a single point bitboard                                                                  |
| `Board::get_color_from_index(&self, index: i32) -> PlayerColor`                     | Get the color of a piece from its index                                                                   |
| `Board::get_color_from_bitboard(&self, bitboard: BitBoard) -> PlayerColor`          | Get the color of a piece from a single point bitboard                                                     |

# `struct BoardMoves`
| Field                                                   | Description                                                                                                                                                                        |
| ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `BoardMoves::as_slice(&self) -> &[chess_api_sys::Move]` | Access the moves reutrned by `Board::get_legal_moves(&self)`. Note: there is also a `Deref<Target = &[...]>` impl so you should not need to manually call this to access the slice |

# `struct Move`
| Field                                                             | Description                                                                                                                                      |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `from`                                                            | A `BitBoard` with a single bit set at the start square of this move                                                                              |
| `to`                                                              | A `BitBoard` with a single bit set at the end square of this move                                                                                |
| `promotion`                                                       | A `u8` representing what piece should be promoted to if this move causes a promotion. Note: use the helper methods instead of this in most cases |
| `castle`                                                          | `true` if this move is castling                                                                                                                  |
| `capture`                                                         | `true` if this move captures                                                                                                                     |
| `Board::set_promotion_piece(&mut self, piece: PieceType) -> bool` | Sets `promotion`                                                                                                                                 |
| `Board::get_promotion_piece(&self) -> PieceType`                  | Gets `promotion` as a `PieceType`                                                                                                                |

# `struct BitBoard`
| Field                                            | Description                                                                                                               |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| `BitBoard::from_index(index: i32) -> BitBoard`   | Create a new bitboard with a single bit a `index` set to one. Index starts from the top left of the board and moves right |
| `Bitboard::slide_{n, ne, e, se, s, sw, w, nw}`   | cool bitboard stuff idk                                                                                                   |
| `Bitboard::flood_{n, ne, e, se, s, sw, w, nw}`   | cool bitboard stuff idk                                                                                                   |
| `Bitboard::blocker_{n, ne, e, se, s, sw, w, nw}` | cool bitboard stuff idk                                                                                                   |

# `enum PlayerColor`
| Field                | Description |
| -------------------- | ----------- |
| `PlayerColor::White` | `0`         |
| `PlayerColor::Black` | `1`         |

# `enum PieceType`
| Field               | Description |
| ------------------- | ----------- |
| `PieceType::Pawn`   | `1`         |
| `PieceType::Bishop` | `2`         |
| `PieceType::Knight` | `3`         |
| `PieceType::Rook`   | `4`         |
| `PieceType::Queen`  | `5`         |
| `PieceType::King`   | `6`         |

# `enum GameState`
| Field                      | Description |
| -------------------------- | ----------- |
| `GameState::GameCheckmate` | `-1`        |
| `GameState::GameNormal`    | `0`         |
| `GameState::GameStalemate` | `1`         |

# `mod chess_api_sys`
The raw bindings to the chess API. You should not need this in most cases, but this is exposed due to some shenanegans with types