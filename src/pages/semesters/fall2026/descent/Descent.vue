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

const teamName = ref('Descent')
const repoUrl = ref('https://github.com/emersonmedici/SER225-Team-Descent')
const developerNames = ref<string[]>(['Emmy Medici', 'Jesika Dragoj', 'Patrick Wood', 'Rich Zheng', 'Santiago Mora-Parmalee'])
const managerNames = ref<string[]>(['MD Fayed Salim', 'Nicky Desai'])
const heroScreenshotFilePath = ref(new URL('./assets/titlescreen.jpg', import.meta.url).href)
const genre = ref('Horror, Puzzle')
const screenshots = ref<Screenshot[]>([
  { filePath: new URL('./assets/gameplay1.jpg', import.meta.url).href, description: 'Light the way with your flashlight!' },
  { filePath: new URL('./assets/gameplay2.jpg', import.meta.url).href, description: 'Find notes to uncover what happened!' },
  { filePath: new URL('./assets/gameplay3.jpg', import.meta.url).href, description: 'Explore the dark halls of the hospital!' },
  { filePath: new URL('./assets/color-match.png', import.meta.url).href, description: 'Solve the Color Match puzzle!' },
  { filePath: new URL('./assets/simon-says.png', import.meta.url).href, description: 'Test your memory with Simon Says!' },
  { filePath: new URL('./assets/gameplay4.jpg', import.meta.url).href, description: 'Watch out for what lurks in the dark!' },
  { filePath: new URL('./assets/gameplay5.jpg', import.meta.url).href, description: 'Find your way to the elevator to reach the next floor!' },
])
const videos = ref<Video[]>([
  { filePath: new URL('./assets/game-video.mp4', import.meta.url).href, description: 'Full Game Playthrough' },
])
const downloads = ref<Download[]>([
  { url: 'https://drive.google.com/uc?export=download&id=1DMZ_prAVX3rZ-mBaZeuFb-OvVdHk60Nn', description: 'Download JAR File (must have Java 25 or greater installed)' }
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
          The goal of Descension is to complete each floor of a hospital facility without dying.
          There will be puzzles in the levels that the player must complete to access the elevator at the end.
        </p>
      </template>

      <template #instructions>
        <h4>Controls (also located in the game):</h4>
        <ul>
          <li>Arrow Keys: Move around</li>
          <li>Space: Interact with puzzles and pick up objects</li>
          <li>E: Interact with note cards</li>
          <li>Left Click: Use an item (e.g. flashlight or keycard)</li>
          <li>1&ndash;9: Select an inventory item</li>
          <li>0: Select an empty slot</li>
          <li>Shift: Sprint</li>
          <li>P (on the title screen): View controls</li>
        </ul>

        <h4>Levels:</h4>
        <p>
          There are 2 main levels in the game. When clicking Play Game on the title screen, you will be taken to the prologue level.
          Continue through the prologue and you will reach Level 1. The music will change to indicate this.
          Level 2 will happen right after the completion of Level 1.
        </p>
      </template>

      <template #notes>
        <ul>
          <li>Wear headphones! It makes the gameplay more immersive.</li>
          <li>The game may contain flashy lights and effects. If you have any issues with epilepsy or seizures, please take caution.</li>
          <li>When trying to pick something up or interact with something, you must have an empty inventory slot.</li>
          <li>Dying in the game will take you back to Level 1.</li>
        </ul>
      </template>
    </Project>
  </div>
</template>
