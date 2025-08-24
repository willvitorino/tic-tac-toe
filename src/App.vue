<script setup>
import { ref, computed } from 'vue'

// Estado do jogo
const board = ref(Array(9).fill(null))
const currentPlayer = ref('X')
const gameStatus = ref('playing') // 'playing', 'won', 'draw'
const winner = ref(null)
const score = ref({ X: 0, O: 0, draws: 0 })
const winningCombination = ref(null)
const gameMode = ref('pvp') // 'pvp' (Player vs Player) ou 'pvc' (Player vs Computer)
const isThinking = ref(false)

// Combinações vencedoras
const winningCombinations = [
  [0, 1, 2], [3, 4, 5], [6, 7, 8], // linhas
  [0, 3, 6], [1, 4, 7], [2, 5, 8], // colunas
  [0, 4, 8], [2, 4, 6] // diagonais
]

// Verificar vitória
const checkWinner = () => {
  for (const combination of winningCombinations) {
    const [a, b, c] = combination
    if (board.value[a] && 
        board.value[a] === board.value[b] && 
        board.value[a] === board.value[c]) {
      return { winner: board.value[a], combination }
    }
  }
  return null
}

// Estratégias de IA
const getAIMove = () => {
  // 1. Tentar vencer
  for (const combination of winningCombinations) {
    const [a, b, c] = combination
    const line = [board.value[a], board.value[b], board.value[c]]
    if (line.filter(cell => cell === 'O').length === 2 && line.includes(null)) {
      return combination[line.indexOf(null)]
    }
  }
  
  // 2. Bloquear vitória do oponente
  for (const combination of winningCombinations) {
    const [a, b, c] = combination
    const line = [board.value[a], board.value[b], board.value[c]]
    if (line.filter(cell => cell === 'X').length === 2 && line.includes(null)) {
      return combination[line.indexOf(null)]
    }
  }
  
  // 3. Ocupar o centro se disponível
  if (board.value[4] === null) {
    return 4
  }
  
  // 4. Ocupar cantos
  const corners = [0, 2, 6, 8]
  const availableCorners = corners.filter(index => board.value[index] === null)
  if (availableCorners.length > 0) {
    return availableCorners[Math.floor(Math.random() * availableCorners.length)]
  }
  
  // 5. Ocupar bordas
  const edges = [1, 3, 5, 7]
  const availableEdges = edges.filter(index => board.value[index] === null)
  if (availableEdges.length > 0) {
    return availableEdges[Math.floor(Math.random() * availableEdges.length)]
  }
  
  // 6. Qualquer posição disponível
  const available = board.value.map((cell, index) => cell === null ? index : null).filter(x => x !== null)
  return available[Math.floor(Math.random() * available.length)]
}

// Status do jogo computado
const gameMessage = computed(() => {
  if (isThinking.value) {
    return '🤖 Computador pensando...'
  }
  if (gameStatus.value === 'won') {
    if (gameMode.value === 'pvc') {
      return winner.value === 'X' ? '🎉 Você venceu!' : '🤖 Computador venceu!'
    }
    return `🎉 Jogador ${winner.value} venceu!`
  }
  if (gameStatus.value === 'draw') {
    return '🤝 Empate!'
  }
  if (gameMode.value === 'pvc') {
    return currentPlayer.value === 'X' ? '👤 Sua vez' : '🤖 Vez do computador'
  }
  return `Turno do jogador ${currentPlayer.value}`
})

// Fazer jogada
const makeMove = async (index) => {
  if (board.value[index] || gameStatus.value !== 'playing' || isThinking.value) return
  
  // Jogada do jogador humano
  if (gameMode.value === 'pvp' || currentPlayer.value === 'X') {
    board.value[index] = currentPlayer.value
    
    const result = checkWinner()
    if (result) {
      gameStatus.value = 'won'
      winner.value = result.winner
      winningCombination.value = result.combination
      score.value[result.winner]++
    } else if (board.value.every(cell => cell !== null)) {
      gameStatus.value = 'draw'
      score.value.draws++
    } else {
      currentPlayer.value = currentPlayer.value === 'X' ? 'O' : 'X'
      
      // Se for modo PvC e agora é a vez do computador
      if (gameMode.value === 'pvc' && currentPlayer.value === 'O') {
        makeAIMove()
      }
    }
  }
}

// Jogada da IA
const makeAIMove = async () => {
  if (gameStatus.value !== 'playing') return
  
  isThinking.value = true
  
  // Simular tempo de "pensamento" para melhor UX
  await new Promise(resolve => setTimeout(resolve, 800))
  
  const aiMoveIndex = getAIMove()
  if (aiMoveIndex !== undefined) {
    board.value[aiMoveIndex] = 'O'
    
    const result = checkWinner()
    if (result) {
      gameStatus.value = 'won'
      winner.value = result.winner
      winningCombination.value = result.combination
      score.value[result.winner]++
    } else if (board.value.every(cell => cell !== null)) {
      gameStatus.value = 'draw'
      score.value.draws++
    } else {
      currentPlayer.value = 'X'
    }
  }
  
  isThinking.value = false
}

// Reiniciar jogo
const resetGame = () => {
  board.value = Array(9).fill(null)
  currentPlayer.value = 'X'
  gameStatus.value = 'playing'
  winner.value = null
  winningCombination.value = null
  isThinking.value = false
}

// Zerar placar
const resetScore = () => {
  score.value = { X: 0, O: 0, draws: 0 }
}

// Alternar modo de jogo
const toggleGameMode = () => {
  gameMode.value = gameMode.value === 'pvp' ? 'pvc' : 'pvp'
  resetGame()
}

// Verificar se a célula está na combinação vencedora
const isWinningCell = (index) => {
  return winningCombination.value?.includes(index)
}

// Obter classes da célula
const getCellClass = (index) => {
  const baseClasses = 'w-20 h-20 border-2 border-gray-400 flex items-center justify-center text-3xl font-bold cursor-pointer transition-all duration-200 hover:bg-gray-100'
  
  if (board.value[index]) {
    const playerColor = board.value[index] === 'X' ? 'text-blue-600' : 'text-red-600'
    const winningClass = isWinningCell(index) ? 'bg-green-200 animate-pulse' : ''
    return `${baseClasses} ${playerColor} ${winningClass}`
  }
  
  return baseClasses
}
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-50 to-purple-50 flex items-center justify-center py-4">
    <div class="bg-white rounded-xl shadow-2xl p-8 max-w-md w-full">
      <!-- Header -->
      <div class="text-center mb-8">
        <h1 class="text-4xl font-bold text-gray-800 mb-2">Tic Tac Toe</h1>
        <p class="text-gray-600">Jogo da Velha Clássico</p>
      </div>

      <!-- Modo de jogo -->
      <div class="text-center mb-4">
        <div class="inline-flex bg-gray-100 rounded-lg p-1">
          <button
            @click="toggleGameMode"
            :class="gameMode === 'pvp' ? 'bg-white shadow-sm text-blue-600' : 'text-gray-600'"
            class="px-4 py-2 rounded-md text-sm font-medium transition-all duration-200"
          >
            👥 Jogador vs Jogador
          </button>
          <button
            @click="toggleGameMode"
            :class="gameMode === 'pvc' ? 'bg-white shadow-sm text-blue-600' : 'text-gray-600'"
            class="px-4 py-2 rounded-md text-sm font-medium transition-all duration-200"
          >
            🤖 vs Computador
          </button>
        </div>
      </div>

      <!-- Status do jogo -->
      <div class="text-center mb-6">
        <p class="text-xl font-semibold text-gray-700 mb-4">{{ gameMessage }}</p>
        
        <!-- Indicador de turno visual -->
        <div v-if="gameStatus === 'playing' && !isThinking" class="flex justify-center items-center space-x-4">
          <div class="flex items-center space-x-2">
            <span class="text-2xl font-bold text-blue-600">{{ gameMode === 'pvc' ? '👤' : 'X' }}</span>
            <div class="w-3 h-3 rounded-full transition-all duration-300"
                 :class="currentPlayer === 'X' ? 'bg-blue-600 animate-pulse' : 'bg-gray-300'"></div>
          </div>
          <div class="text-gray-400">VS</div>
          <div class="flex items-center space-x-2">
            <div class="w-3 h-3 rounded-full transition-all duration-300"
                 :class="currentPlayer === 'O' ? 'bg-red-600 animate-pulse' : 'bg-gray-300'"></div>
            <span class="text-2xl font-bold text-red-600">{{ gameMode === 'pvc' ? '🤖' : 'O' }}</span>
          </div>
        </div>
        
        <!-- Loading da IA -->
        <div v-if="isThinking" class="flex justify-center items-center space-x-2">
          <div class="animate-spin rounded-full h-6 w-6 border-b-2 border-blue-600"></div>
          <span class="text-gray-600">Computador pensando...</span>
        </div>
      </div>

      <!-- Tabuleiro -->
      <div class="grid grid-cols-3 gap-2 mb-6 bg-gray-200 p-2 rounded-lg">
        <button
          v-for="(cell, index) in board"
          :key="index"
          @click="makeMove(index)"
          :class="getCellClass(index)"
          :disabled="cell || gameStatus !== 'playing'"
          class="disabled:cursor-not-allowed"
        >
          {{ cell }}
        </button>
      </div>

      <!-- Placar -->
      <div class="bg-gray-50 rounded-lg p-4 mb-6">
        <h3 class="text-lg font-semibold text-gray-800 mb-3 text-center">Placar</h3>
        <div class="flex justify-between text-sm">
          <div class="text-center">
            <div class="text-2xl font-bold text-blue-600">{{ score.X }}</div>
            <div class="text-gray-600">{{ gameMode === 'pvc' ? 'Você' : 'Jogador X' }}</div>
          </div>
          <div class="text-center">
            <div class="text-2xl font-bold text-gray-600">{{ score.draws }}</div>
            <div class="text-gray-600">Empates</div>
          </div>
          <div class="text-center">
            <div class="text-2xl font-bold text-red-600">{{ score.O }}</div>
            <div class="text-gray-600">{{ gameMode === 'pvc' ? 'Computador' : 'Jogador O' }}</div>
          </div>
        </div>
      </div>

      <!-- Botões de controle -->
      <div class="flex space-x-3">
        <button
          @click="resetGame"
          class="flex-1 bg-blue-600 hover:bg-blue-700 text-white font-semibold py-3 px-6 rounded-lg transition-colors duration-200 shadow-md hover:shadow-lg"
        >
          🔄 Novo Jogo
        </button>
        <button
          @click="resetScore"
          class="flex-1 bg-gray-600 hover:bg-gray-700 text-white font-semibold py-3 px-6 rounded-lg transition-colors duration-200 shadow-md hover:shadow-lg"
        >
          🧹 Zerar Placar
        </button>
      </div>

      <!-- Dicas de estratégia -->
      <div class="mt-6 text-xs text-gray-500 text-center">
        <p v-if="gameMode === 'pvp'">💡 <strong>Dica:</strong> Sempre tente ocupar o centro primeiro!</p>
        <p v-else>💡 <strong>Dica:</strong> A IA usa estratégias baseadas nas regras clássicas do Tic Tac Toe!</p>
      </div>
    </div>
  </div>
</template>

<style>
body {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  overflow-y: auto !important;
  overflow-x: hidden !important;
}
</style>