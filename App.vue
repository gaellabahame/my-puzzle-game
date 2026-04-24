<template>
  <div class="game">
    <h1>🧩 Puzzle Game</h1>

    <div class="stats">
      <p>⏱ Time: {{ time }}s</p>
      <p>🎯 Moves: {{ moves }}</p>
    </div>

    <div class="board">
      <div
        v-for="(tile, index) in board"
        :key="index"
        class="tile"
        :class="{ empty: tile === null }"
        @click="move(index)"
      >
        {{ tile }}
      </div>
    </div>

    <div class="buttons">
      <button @click="shuffle">Shuffle</button>
      <button @click="restart">Restart</button>
    </div>

    <!-- 🏆 WIN MESSAGE -->
    <div v-if="won" class="win">
      🎉 Congratulations! You solved it!
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue";

const solved = [1,2,3,4,5,6,7,8,null];

const board = ref([]);
const time = ref(0);
const moves = ref(0);
const won = ref(false);

let timer = null;

/* ⏱ TIMER */
function startTimer() {
  stopTimer();
  timer = setInterval(() => {
    time.value++;
  }, 1000);
}

function stopTimer() {
  if (timer) clearInterval(timer);
}

/* 🎲 SAFE SHUFFLE */
function shuffleArray(arr) {
  return arr
    .map(v => ({ v, sort: Math.random() }))
    .sort((a, b) => a.sort - b.sort)
    .map(({ v }) => v);
}

/* 🏆 WIN CHECK */
function checkWin() {
  const isSolved = board.value.every(
    (val, i) => val === solved[i]
  );

  if (isSolved) {
    won.value = true;
    stopTimer();
  }
}

/* 🎮 MOVE LOGIC */
function move(index) {
  if (won.value) return;

  const emptyIndex = board.value.indexOf(null);

  const validMoves = [
    emptyIndex - 1,
    emptyIndex + 1,
    emptyIndex - 3,
    emptyIndex + 3
  ];

  if (validMoves.includes(index)) {
    [board.value[index], board.value[emptyIndex]] =
    [board.value[emptyIndex], board.value[index]];

    moves.value++;

    checkWin();
  }
}

/* 🔀 SHUFFLE */
function shuffle() {
  won.value = false;
  board.value = shuffleArray([...solved]);
  resetStats();
}

/* 🔄 RESTART */
function restart() {
  won.value = false;
  board.value = shuffleArray([...solved]);
  resetStats();
}

/* 📊 RESET */
function resetStats() {
  moves.value = 0;
  time.value = 0;
  startTimer();
}

/* 🚀 START GAME */
onMounted(() => {
  board.value = shuffleArray([...solved]); // 👈 starts UNSOLVED
  startTimer();
});

onBeforeUnmount(() => {
  stopTimer();
});
</script>

<style>
.game {
  text-align: center;
  font-family: Arial;
  background: #111;
  color: white;
  min-height: 100vh;
  padding: 20px;
}

.stats {
  display: flex;
  justify-content: center;
  gap: 20px;
  font-size: 18px;
  margin-bottom: 15px;
}

.board {
  width: min(90vw, 320px);
  margin: auto;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 5px;
}

.tile {
  aspect-ratio: 1;
  background: #3498db;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 22px;
  cursor: pointer;
  border-radius: 10px;
  transition: 0.2s;
}

.tile:hover {
  background: #2980b9;
  transform: scale(1.05);
}

.empty {
  background: transparent;
  cursor: default;
}

.buttons {
  margin-top: 20px;
  display: flex;
  justify-content: center;
  gap: 10px;
}

button {
  padding: 10px 15px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  background: #2ecc71;
  color: white;
  font-size: 16px;
  transition: 0.2s;
}

button:hover {
  background: #27ae60;
  transform: scale(1.05);
}

.win {
  margin-top: 20px;
  font-size: 22px;
  font-weight: bold;
  color: gold;
}
</style>