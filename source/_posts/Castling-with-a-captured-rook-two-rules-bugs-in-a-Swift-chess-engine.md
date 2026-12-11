---
title: "Castling with a captured rook: two rules bugs in a Swift chess engine"
date: 2026-09-28 19:40:00
tags: [swift, open-source, testing, game-logic]
categories:
---
[Chess](https://github.com/nicklockwood/Chess) is Nick Lockwood's small Swift chess game for iPhone and iPad. Its rules live in one file, `Game.swift`. I found two places where the rules were wrong: you could castle with a rook that was no longer there, and the game could announce checkmate while a legal move still existed. [The fix](https://github.com/nicklockwood/Chess/pull/12) changed four lines and was merged seven hours after I opened it. <!-- more -->

Both bugs come from the same kind of shortcut: the code checked something close to the rule instead of the rule.

## Bug one: the rook that was not there

To castle, the king and the rook must not have moved. The engine checked that like this:

~~~swift
let rookPosition = Position(x: isKingSide ? 7 : 0, y: kingsRow)
if pieceHasMoved(at: rookPosition) {
    return false
}
~~~

And `pieceHasMoved` looks at the move history:

~~~swift
func pieceHasMoved(at position: Position) -> Bool {
    history.contains(where: { $0.from == position })
}
~~~

So the question the code asks is "has any piece ever moved away from the corner square?" The rule asks "is my unmoved rook standing on the corner square?" Most of the time the answers are the same. They differ when the rook is captured at home.

Say a black bishop takes the white rook on h1. No move in the history starts from h1, because the rook never left and the bishop arrived. `pieceHasMoved` returns false, and castling is still offered. If the player takes the offer, the code that performs castling moves whatever stands in the corner next to the king. In this case that is the enemy bishop.

The fix asks the actual question:

~~~swift
guard let rook = board.piece(at: rookPosition), rook.type == .rook,
      rook.color == this.color, !pieceHasMoved(at: rookPosition)
else {
    return false
}
~~~

There must be a piece, it must be a rook, it must be mine, and nothing may have moved from that square.

## Bug two: checkmate with a move left

The game state is computed by trying every move the player has and asking whether any of them leaves the king safe:

~~~swift
let canMove = allMoves(for: color).contains(where: { move in
    var newBoard = self
    newBoard.board.movePiece(from: move.from, to: move.to)
    return !newBoard.kingIsInCheck(for: color)
})
~~~

If the king is in check and `canMove` is false, that is checkmate.

`Board.movePiece` does exactly what its name says. It picks a piece up and puts it down somewhere else. For almost every chess move that is the whole move. En passant is the exception: the capturing pawn lands on an empty square, and the pawn it captures is on a different square, beside where it started.

So when the simulation tried an en passant capture, the attacking pawn stayed on the board. If that pawn was the piece giving check, the king was still in check after the "capture", the move was counted as useless, and the game ended in a checkmate that was not one.

The fix is one line. `Game` already has a method that performs a real move, including the en passant capture and the rook's half of castling:

~~~swift
newBoard.makeMove(move)
~~~

`Game` is a struct, so `var newBoard = self` is a full copy and the simulation cannot touch the real game. That is why swapping a board-level move for a game-level move is safe here. With a class it would have needed a clone method first.

## The tests

The engine accepts a board as an 8×8 array, so each bug gets a position built for it.

For castling, the board has a white king on e1, a black king, and a black bishop on h1 where the rook should be. The test asserts the king cannot move two squares to g1. On main it could.

For en passant I needed a position where that capture is the only way out of check. The white king is on a4, boxed in by its own pawns, and the checking pawn is protected by a rook. White plays a quiet pawn move, Black answers b7-b5, and the pawn that just advanced two squares gives check. The white pawn on c5 can take it en passant, and nothing else helps:

~~~swift
XCTAssertTrue(game.kingIsInCheck(for: .white))
XCTAssertTrue(game.canMove(from: .init(x: 2, y: 3), to: .init(x: 1, y: 2)))
XCTAssertEqual(game.state, .check)
~~~

On main the last line fails: the state is checkmate. The test then makes the capture and checks that the black pawn is gone and the king is safe.

I also added a third test for the ordinary case, castling with a real rook, which asserts that the rook ends up on f1 and the corner is empty. It passes before and after. It is there because I had just changed the condition that guards castling, and I wanted a test that would fail if I had made castling impossible.

## Why these two survived

Both bugs need a position that almost never comes up in casual play. A rook captured on its home square while the king has not moved and the squares between are empty. A check that can only be answered by en passant. A person testing the app by playing it will not hit either one in a hundred games.

The code review version of the same lesson: both conditions looked right when read. "The rook has not moved" reads like the castling rule. "Move the piece and see if the king is safe" reads like a legal-move test. Each one is the rule minus one case.

What I do now with rules code is write the rule out in a sentence and compare it word by word with the condition. "An unmoved rook of the same colour on the corner square" has four parts. The old condition checked one of them.

## Review

The whole review was "Thanks!" and a merge. The description listed the two bugs, one paragraph each, named the tests that fail on main, and said which Xcode and simulator the suite ran on. For a four-line change with tests that fail without it, there was not much else to discuss.
