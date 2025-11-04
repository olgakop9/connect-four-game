<template>
  <div id="app">
    <div class="game-container">
      <h1>🎮 4 в ряд 🎮</h1>
      
      <!-- Статус игры -->
      <div class="game-info">
        <div v-if="winner" class="winner">🎉 Победил Игрок {{ winner }}! 🎉</div>
        <div v-else-if="isDraw" class="draw">🤝 Ничья! 🤝</div>
        <div v-else class="turn">
          Сейчас ходит: <span :class="`player-${currentPlayer}`">Игрок {{ currentPlayer }}</span>
        </div>
      </div>

      <!-- Стрелки для ходов -->
      <div class="column-buttons">
        <button 
          v-for="col in 7" 
          :key="col"
          @click="makeMove(col-1)"
          :disabled="isColumnFull(col-1) || winner || isDraw"
          class="col-btn"
        >
          ↓
        </button>
      </div>

      <!-- Игровое поле -->
      <div class="board" v-if="board.length > 0">
        <div v-for="(row, rowIndex) in board" :key="rowIndex" class="row">
          <div 
            v-for="(cell, colIndex) in row" 
            :key="colIndex"
            class="cell"
            :class="{
              'empty': cell === 0,
              'player1': cell === 1,
              'player2': cell === 2
            }"
          ></div>
        </div>
      </div>

      <button @click="resetGame" class="reset-btn">🔄 Новая игра</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      board: [], // Начинаем с пустого массива
      currentPlayer: 1,
      winner: null,
      isDraw: false
    }
  },
  methods: {
    // Инициализация доски
    initializeBoard() {
      // Создаем массив 6x7 и заполняем нулями
      const newBoard = []
      for (let row = 0; row < 6; row++) {
        newBoard[row] = [] // Создаем ряд
        for (let col = 0; col < 7; col++) {
          newBoard[row][col] = 0 // Заполняем нулями
        }
      }
      this.board = newBoard
    },
    
    // Проверка, заполнена ли колонка
    isColumnFull(colIndex) {
      // Проверяем, что board существует и не пустой
      if (!this.board || this.board.length === 0) {
        return true
      }
      return this.board[0][colIndex] !== 0
    },
    
    // Сделать ход
    makeMove(colIndex) {
      // Проверяем условия для хода
      if (this.winner || this.isDraw || this.isColumnFull(colIndex)) {
        return
      }
      
      // Ищем самую нижнюю свободную ячейку
      for (let row = 5; row >= 0; row--) {
        if (this.board[row][colIndex] === 0) {
          // Создаем копию доски для обновления
          const newBoard = [...this.board]
          newBoard[row] = [...this.board[row]] // Копируем ряд
          newBoard[row][colIndex] = this.currentPlayer
          
          this.board = newBoard
          this.checkWinner(row, colIndex)
          
          if (!this.winner) {
            this.checkDraw()
            this.currentPlayer = this.currentPlayer === 1 ? 2 : 1
          }
          break
        }
      }
    },
    
    // Проверка победы
    checkWinner(row, col) {
      const player = this.board[row][col]
      const directions = [
        [0, 1],   // горизонталь →
        [1, 0],   // вертикаль ↓
        [1, 1],   // диагональ ↘
        [1, -1]   // диагональ ↙
      ]
      
      for (let [dx, dy] of directions) {
        let count = 1 // Начинаем с текущей фишки
        
        // Проверяем в одном направлении
        for (let i = 1; i < 4; i++) {
          const newRow = row + dx * i
          const newCol = col + dy * i
          
          if (newRow >= 0 && newRow < 6 && 
              newCol >= 0 && newCol < 7 && 
              this.board[newRow][newCol] === player) {
            count++
          } else {
            break
          }
        }
        
        // Проверяем в противоположном направлении
        for (let i = 1; i < 4; i++) {
          const newRow = row - dx * i
          const newCol = col - dy * i
          
          if (newRow >= 0 && newRow < 6 && 
              newCol >= 0 && newCol < 7 && 
              this.board[newRow][newCol] === player) {
            count++
          } else {
            break
          }
        }
        
        // Если нашли 4 в ряд
        if (count >= 4) {
          this.winner = player
          return
        }
      }
    },
    
    // Проверка ничьи
    checkDraw() {
      // Если все верхние ячейки заполнены
      this.isDraw = this.board[0].every(cell => cell !== 0)
    },
    
    // Сброс игры
    resetGame() {
      this.initializeBoard()
      this.currentPlayer = 1
      this.winner = null
      this.isDraw = false
    }
  },
  
  // Инициализируем игру при загрузке
  mounted() {
    this.initializeBoard()
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  padding: 20px;
  font-family: 'Arial', sans-serif;
}

#app {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}

.game-container {
  background: white;
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0 8px 25px rgba(0,0,0,0.2);
  text-align: center;
  max-width: 500px;
  width: 100%;
}

h1 {
  color: #2c3e50;
  margin-bottom: 20px;
  font-size: 2.2em;
}

.game-info {
  margin: 20px 0;
  min-height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2em;
  font-weight: bold;
}

.winner {
  color: #27ae60;
  font-size: 1.5em;
}

.draw {
  color: #e67e22;
  font-size: 1.5em;
}

.turn {
  color: #34495e;
}

.player-1 {
  color: #e74c3c;
}

.player-2 {
  color: #3498db;
}

.column-buttons {
  display: flex;
  gap: 4px;
  margin-bottom: 10px;
  justify-content: center;
}

.col-btn {
  flex: 1;
  padding: 12px 5px;
  font-size: 1.3em;
  font-weight: bold;
  background: #ecf0f1;
  color: #2c3e50;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  max-width: 50px;
  transition: all 0.3s;
}

.col-btn:hover:not(:disabled) {
  background: #bdc3c7;
  transform: translateY(-2px);
}

.col-btn:disabled {
  background: #95a5a6;
  color: #7f8c8d;
  cursor: not-allowed;
  transform: none;
}

.board {
  background: #2980b9;
  padding: 15px;
  border-radius: 10px;
  display: inline-block;
  margin: 15px 0;
  border: 4px solid #1c5a7d;
}

.row {
  display: flex;
}

.cell {
  width: 50px;
  height: 50px;
  margin: 3px;
  border-radius: 50%;
  border: 2px solid #1c5a7d;
  transition: all 0.3s;
}

.empty {
  background: white;
}

.empty:hover {
  background: #f8f9fa;
}

.player1 {
  background: #e74c3c;
  animation: drop 0.3s ease-out;
}

.player2 {
  background: #3498db;
  animation: drop 0.3s ease-out;
}

.reset-btn {
  background: linear-gradient(145deg, #2ecc71, #27ae60);
  color: white;
  border: none;
  padding: 12px 30px;
  font-size: 1.1em;
  border-radius: 8px;
  cursor: pointer;
  margin-top: 15px;
  transition: all 0.3s;
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}

.reset-btn:hover {
  background: linear-gradient(145deg, #27ae60, #229954);
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(0,0,0,0.3);
}

/* Анимация падения фишки */
@keyframes drop {
  0% {
    transform: translateY(-100px);
    opacity: 0;
  }
  100% {
    transform: translateY(0);
    opacity: 1;
  }
}

/* Адаптивность */
@media (max-width: 500px) {
  .game-container {
    padding: 20px;
    margin: 10px;
  }
  
  .cell {
    width: 40px;
    height: 40px;
  }
  
  h1 {
    font-size: 1.8em;
  }
}
</style>