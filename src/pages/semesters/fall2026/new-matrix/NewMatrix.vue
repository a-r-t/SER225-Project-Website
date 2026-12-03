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

const teamName = ref('New Matrix')
const repoUrl = ref('https://github.com/al3xwarrior/SER-Cat-Game')
const developerNames = ref<string[]>(['Alex McCammon', 'Daniel Rodriguez', 'Flavio Di Palma', 'Jack Wickenheisser'])
const managerNames = ref<string[]>(['Slater Von Stetten'])
const heroScreenshotFilePath = ref(new URL('./assets/titlescreen.png', import.meta.url).href)
const genre = ref('Platformer')
const screenshots = ref<Screenshot[]>([
  { filePath: new URL('./assets/level1-time-warp-hint.png', import.meta.url).href, description: 'Slow down time to get through tricky sections!' },
  { filePath: new URL('./assets/level1-bear.png', import.meta.url).href, description: 'Some enemies, like the bear, take more than one pounce to defeat!' },
  { filePath: new URL('./assets/level2-rooftops.png', import.meta.url).href, description: 'Run across the rooftops of Whitney Ave!' },
  { filePath: new URL('./assets/level2-lake-whitney.png', import.meta.url).href, description: 'Take a dive into Lake Whitney!' },
])
const videos = ref<Video[]>([
  { filePath: new URL('./assets/game-video.mp4', import.meta.url).href, description: 'Full Game Playthrough' },
])
const downloads = ref<Download[]>([
  { url: 'https://drive.google.com/uc?export=download&id=1bf5_tk13WLnQUr58EJ5vK0pW5HgIv5vt', description: 'Download JAR File (must have Java 25 or greater installed)' }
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
          In Battle of Whitney Ave, you play as Boomer the Bobcat. Make your way from the Sleeping Giant down Whitney Ave to stop Handsome Dan.
          Reach the end of each level before the timer runs out. Level 1 ends with a fight against Handsome Dan, then Level 2 takes you down Whitney Ave.
        </p>
      </template>

      <template #instructions>
        <h4>Controls (keys can be changed in the CONTROLS menu):</h4>
        <ul>
          <li>W: Jump (press again in the air to double jump)</li>
          <li>A/D: Move left/right</li>
          <li>S: Crouch</li>
          <li>J: Dash</li>
          <li>K: Pounce (your attack; pounce into enemies to defeat them)</li>
          <li>L: Dive</li>
          <li>Shift: Slow down time</li>
          <li>P: Pause</li>
          <li>Esc: Return to the main menu</li>
        </ul>

        <h4>Gameplay:</h4>
        <ul>
          <li>Dash, pounce, dive and slowing down time use stamina (the blue bar). Stamina refills on its own after a moment.</li>
          <li>Touching an enemy without pouncing hurts you (the red bar). Defeating enemies gives some health back.</li>
          <li>The menus can be used with the mouse or with W/S and Enter.</li>
        </ul>
      </template>

      <template #notes>
        <ul>
          <li>Defeated enemies sometimes drop a hockey stick. Grab it to become invincible for 4 seconds; while it lasts you knock out any enemy you touch.</li>
          <li>Some enemies, like the bear, take more than one pounce to defeat.</li>
          <li>You can double jump. Combine it with dash and dive to reach the rooftops in Level 2.</li>
          <li>Slowing down time (Shift) makes tricky sections much easier. Level 1 shows you where it helps.</li>
          <li>Each level has a timer. If it reaches 0 you lose the level and can try again.</li>
          <li>Pressing Esc during a level returns to the main menu and your progress in that level is lost.</li>
          <li>Music and sound volume can be changed in the SETTINGS menu.</li>
        </ul>
      </template>
    </Project>
  </div>
</template>
