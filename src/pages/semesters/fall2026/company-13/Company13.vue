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

const teamName = ref('Company 13')
const repoUrl = ref('https://github.com/enderkiller73/Company13')
const developerNames = ref<string[]>(['Kenneth Pappert', 'Michael Marino', 'Robert Yawson', 'William Merwin'])
const managerNames = ref<string[]>(['Lucas Deutsch'])
const heroScreenshotFilePath = ref(new URL('./assets/surface.png', import.meta.url).href)
const genre = ref('Platformer, Speedrunning')
const screenshots = ref<Screenshot[]>([
  { filePath: new URL('./assets/cliff-edge.png', import.meta.url).href, description: 'Dash, float, and place platforms to cross the gaps!' },
  { filePath: new URL('./assets/dark-cave.png', import.meta.url).href, description: 'Find your way through the dark caves!' },
  { filePath: new URL('./assets/cave-enemies.png', import.meta.url).href, description: 'Watch out for the dangers lurking underground!' },
])
const videos = ref<Video[]>([
  { filePath: new URL('./assets/game-video.mp4', import.meta.url).href, description: 'Full Game Playthrough' },
])
const downloads = ref<Download[]>([
  { url: 'https://drive.google.com/uc?export=download&id=1G_KjN49oxSLKPkuaRnY7Q7f-ioTZF-0e', description: 'Download JAR File (must have Java 25 or greater installed)' }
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
          Grim Rose is a 2D platformer where the objective is simple: beat the levels!
          Use dashes, floating, and temporary platforms to make your way across the map, and keep an eye out for hidden pathways and secret levels along the way.
        </p>
      </template>

      <template #instructions>
        <h4>Basic Movement:</h4>
        <ul>
          <li>A: Move left</li>
          <li>D: Move right</li>
          <li>W or Space: Jump</li>
        </ul>

        <h4>Advanced Movement:</h4>
        <ul>
          <li>J: Dash. The dash is like a mini jump in the direction you are facing so that you can get a needed boost.</li>
          <li>K: Place a platform. Platforms are used to traverse the map and disappear 3 seconds after being placed. Hold S or W while placing a platform to place it under or above the player, respectively.</li>
          <li>L: Float</li>
        </ul>
      </template>

      <template #notes>
        <ul>
          <li>Keep in mind that EVERY level is possible to beat; some are harder than others, but they are all beatable.</li>
          <li>There are hidden pathways across the map; some help you progress further while others lead to secret levels. Each secret level has a collectable in it, and something will happen if you collect all of them.</li>
          <li>The game has its own speedrun timer, where secret levels take 30 seconds of time.</li>
        </ul>
      </template>
    </Project>
  </div>
</template>
