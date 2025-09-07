<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Tic Tac Toe - Neon Dark Theme</title>
<style>
  body {
    background-color: #121212;
    color: white;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    display: flex;
    flex-direction: column;
    align-items: center;
    margin: 0; padding: 20px;
    height: 100vh;
    justify-content: center;
  }

  h1 {
    margin-bottom: 10px;
  }

  .board {
    display: grid;
    grid-template-columns: repeat(3, 100px);
    grid-template-rows: repeat(3, 100px);
    gap: 10px;
    border: 3px solid #9b59b6; /* neon purple */
    padding: 10px;
    box-shadow: 0 0 15px #9b59b6;
    margin-bottom: 20px;
  }

  .cell {
    background: #222;
    border: 2px solid #9b59b6;
    box-shadow: 0 0 8px #9b59b6 inset;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 60px;
    cursor: pointer;
    color: white;
    user-select: none;
  }

  .cell:hover {
    background: #2a2a2a;
  }

  .scoreboard {
    display: flex;
    gap: 30px;
    font-size: 18px;
  }

  .score {
    border: 2px solid #9b59b6;
    padding: 15px 25px;
    border-radius: 8px;
    box-shadow: 0 0 10px #9b59b6;
    min-width: 100px;
    text-align: center;
  }

  button {
    margin-top: 20px;
    padding: 10px 25px;
    font-size: 18px;
    cursor: pointer;
    color: white;
    background: #9b59b6;
    border: none;
    border-radius: 6px;
    box-shadow: 0 0 12px #9b59b6;
  }
</style>
</head>
<body>

<h1>Tic Tac Toe</h1>
<div class="board" id="board">
  <div class="cell" data-index="0"></div>
  <div class="cell" data-index="1"></div>
  <div class="cell" data-index="2"></div>
  <div class="cell" data-index="3"></div>
  <div class="cell" data-index="4"></div>
  <div class="cell" data-index="5"></div>
  <div class="cell" data-index="6"></div>
  <div class="cell" data-index="7"></div>
  <div class="cell" data-index="8"></div>
</div>

<div class="scoreboard">
  <div class="score">X Wins: <span id="xScore">0</span></div>
  <div class="score">O Wins: <span id="oScore">0</span></div>
  <div class="score">Ties: <span id="tieScore">0</span></div>
</div>

<button id="resetBtn">Reset Game</button>

<script>
  const board = Array(9).fill(null);
  let currentPlayer = 'X';
  let gameActive = true;

  let xWins = 0;
  let oWins = 0;
  let ties = 0;

  const winningConditions = [
    [0,1,2],[3,4,5],[6,7,8], // rows
    [0,3,6],[1,4,7],[2,5,8], // columns
    [0,4,8],[2,4,6]          // diagonals
  ];

  const cells = document.querySelectorAll('.cell');
  const xScoreDisplay = document.getElementById('xScore');
  const oScoreDisplay = document.getElementById('oScore');
  const tieScoreDisplay = document.getElementById('tieScore');
  const resetBtn = document.getElementById('resetBtn');

  function handleCellClick(e) {
    const idx = e.target.dataset.index;
    if (!gameActive || board[idx]) return;

    board[idx] = currentPlayer;
    e.target.textContent = currentPlayer;

    if (checkWinner()) {
      gameActive = false;
      updateScore(currentPlayer);
      alert(currentPlayer + ' wins!');
    } else if (board.every(cell => cell !== null)) {
      gameActive = false;
      ties++;
      tieScoreDisplay.textContent = ties;
      alert("It's a tie!");
    } else {
      currentPlayer = currentPlayer === 'X' ? 'O' : 'X';
    }
  }

  function checkWinner() {
    return winningConditions.some(condition => {
      const [a,b,c] = condition;
      return board[a] && board[a] === board[b] && board[a] === board[c];
    });
  }

  function updateScore(winner) {
    if (winner === 'X') {
      xWins++;
      xScoreDisplay.textContent = xWins;
    } else if (winner === 'O') {
      oWins++;
      oScoreDisplay.textContent = oWins;
    }
  }

  function resetGame() {
    board.fill(null);
    cells.forEach(cell => cell.textContent = '');
    currentPlayer = 'X';
    gameActive = true;
  }

  cells.forEach(cell => cell.addEventListener('click', handleCellClick));
  resetBtn.addEventListener('click', resetGame);
</script>

</body>
</html>
## Hi there 👋

<!--
**samaelust/Samaelust** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
