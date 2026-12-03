<script setup lang="ts">
import Project from '../../../../components/Project.vue'
import { ref } from 'vue'

interface Screenshot {
  filePath: string
  description?: string
}

interface Video {
  filePath: string
  description: string
}

interface Download {
  url: string
  description: string
}

const teamName = ref('Empire')
const repoUrl = ref('https://github.com/tbrochu22/SER225_RPG')
const developerNames = ref<string[]>(['Jacob Fowler', 'Jared Solomon', 'Michael Murphy', 'Tyler Brochu'])
const managerNames = ref<string[]>(['Elias Hoxha', 'Jaiden Palazzo'])
const heroScreenshotFilePath = ref(new URL('./assets/titlescreen.png', import.meta.url).href)
const genre = ref('RPG')
const screenshots = ref<Screenshot[]>([  
  { filePath: new URL('./assets/gameplay1.png', import.meta.url).href, description: 'Explore different worlds and interact with different creatures!' },
  { filePath: new URL('./assets/gameplay2.png', import.meta.url).href, description: 'Defeat enemies to gain EXP!' },])
const videos = ref<Video[]>([
    { filePath: new URL('./assets/game-video.mp4', import.meta.url).href, description: 'Full Game Playthrough' },
])
const downloads = ref<Download[]>([
  { url: 'https://drive.google.com/uc?export=download&id=1x9IuHa6b6I4-6kaAcfo1n5G778ZF3FOP', description: 'Download JAR File (must have Java 25 or greater installed)'}
])
</script>

<template>
  <div class="root">
    <Project
      :teamName="teamName"
      :repoUrl="repoUrl"
      :developerNames="developerNames"
      :managerNames="managerNames"
      :heroScreenshotFilePath="heroScreenshotFilePath"
      :genre="genre"
      :screenshots="screenshots"
      :videos="videos"
      :downloads="downloads"
    >
      <template #about>
        <p>
          In this Turn Based RPG, you play as a knight that is trying to rid the world of invading slimes.
          There are 3 main maps, each with a slime boss at the end of them that will grant you access to the next area.
          In each area there are also roaming and random enemy encounters that you can use to gain experience and level up your character.
        </p>
      </template>

      <template #instructions>
        <h4>Overworld Controls:</h4>
        <ul>
          <li>WASD: Movement</li>
          <li>Shift: Move Faster</li>
          <li>Space: Interact/Select</li>
          <li>E: Open Menu/Close Menu</li>
        </ul>

        <h4>Battle Controls:</h4>
        <ul>
          <li>WASD: Move Selector</li>
          <li>Space: Select Move</li>
        </ul>
      </template>

      <template #notes>
        <ul>
          <li>Each map has 3 unlockable moves and a secret boss once you unlock all the moves in an area (although it sometimes spawns earlier than intended).</li>
          <li>The gate to the final boss can only be unlocked once you have collected at least 5 moves. Defeating the first 2 bosses each unlock a move so you must unlock at least 3 optional moves to finish the game.</li>
          <li>For the pyramid puzzle on the second map, if you push the blocks into a place where they can no longer be pushed into the correct spot, exit and re-enter the pyramid to reset the blocks that have not yet been put in the right place.</li>
          <li>If you beat the final boss and then return to the mage at the beginning of the game with every move unlocked, you unlock a secret boss with them.</li>
          <li>
            Each boss has a certain level threshold that if you are lower than, their stats dramatically increase, but so does their experience yield.
            <ul>
              <li>Slime Boss 1: 4</li>
              <li>Slime Boss 2: 7</li>
              <li>Slime Boss 3: 12</li>
              <li>Mage: 18</li>
            </ul>
          </li>
        </ul>

        <h4>Notes on Moves:</h4>
        <ul>
          <li>
            Each move's damage has a possible range of 10 that is calculated at random when it is selected.
            <ul>
              <li>Example: A 60 power move could potentially hit between 55 and 65 points of damage at Level 1.</li>
            </ul>
          </li>
          <li>Running out of uses causes that move to be unusable. If every move is unusable, selecting a move will cause you to attack with the move 'Struggle' which deals low damage.</li>
          <li>Sacred Flame: Using this move consecutively increases its effect (1 use the burn deals 5 damage a turn, 2 uses 10 damage a turn, etc).</li>
        </ul>
        <p>NOTE: Moves not listed here have their effects explicitly stated in the 'Swap Moves' menu.</p>
      </template>
    </Project>
  </div>
</template>
