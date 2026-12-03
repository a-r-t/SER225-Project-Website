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

const teamName = ref('JAAMA')
const repoUrl = ref('https://github.com/Jackslayerr/The-Magic-Touch')
const developerNames = ref<string[]>(['Adhira Arun', 'Alexander Montesano', 'Andrew Adamo', 'Jack Albano', 'Michael Thigpen'])
const managerNames = ref<string[]>(['Gwen Bradshaw'])
const heroScreenshotFilePath = ref(new URL('./assets/titlescreen.png', import.meta.url).href)
const genre = ref('Platformer')
const screenshots = ref<Screenshot[]>([
  { filePath: new URL('./assets/gameplay2.png', import.meta.url).href, description: 'Explore the Frostbite Caverns!' },
  { filePath: new URL('./assets/gameplay3.png', import.meta.url).href, description: 'Face powerful enemies in Thunderbolt Castle!' },
  { filePath: new URL('./assets/gameplay1.png', import.meta.url).href, description: 'Uncover the story of the legendary orb!' },
])
const videos = ref<Video[]>([
  { filePath: new URL('./assets/game-video.mp4', import.meta.url).href, description: 'Full Game Playthrough' },
])
const downloads = ref<Download[]>([
  { url: 'https://drive.google.com/uc?export=download&id=1M-8aIstKnIqKcuVdgiNeKeYv6FD4FTP-', description: 'Download JAR File (must have Java 25 or greater installed)' }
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
          The Magic Touch is a 2D fantasy pixel-art platformer where you play as a warrior on an adventure through dangerous dungeons, mysterious environments, and enemy-filled levels.
          Your objective is to navigate through each level, overcome obstacles, defeat enemies, and ultimately defeat the final boss.
        </p>
      </template>

      <template #instructions>
        <h4>Controls:</h4>
        <ul>
          <li>Arrow Keys: Move your character</li>
          <li>Up Arrow: Jump</li>
          <li>Spacebar: Interact with NPCs and objects</li>
          <li>Z: Cast Fire Magic</li>
          <li>X: Cast Water Magic</li>
          <li>C: Cast Lightning Magic</li>
          <li>V: Cast Earth Magic</li>
        </ul>

        <h4>Gameplay:</h4>
        <ul>
          <li>Explore each level and navigate platforms, obstacles, and environmental hazards.</li>
          <li>Use your elemental abilities to attack enemies and overcome challenges.</li>
          <li>Manage your health carefully. Your character starts with 100 HP, and enemy attacks and hazards can reduce it.</li>
          <li>Interact with NPCs using the Spacebar to learn more about the story.</li>
          <li>Progress through each dungeon and reach the end to advance to the next level.</li>
          <li>Prepare for increasingly difficult enemies and the final boss encounter.</li>
        </ul>
        <p>Complete all five levels, master your elemental abilities, survive the challenges, and defeat the final boss to complete your adventure!</p>
      </template>

      <template #notes>
        <p>Your character has four elemental abilities:</p>
        <ul>
          <li>Fire (Z): Cast fire magic to attack enemies and solve puzzles</li>
          <li>Water (X): Cast water magic to knock back enemies and solve puzzles</li>
          <li>Lightning (C): Cast lightning magic to attack enemies and solve puzzles</li>
          <li>Earth (V): Summon an earth platform to evade enemies or reach high places</li>
        </ul>

        <p>The game features five levels:</p>
        <ol>
          <li>Fire Dungeon</li>
          <li>Frostbite Caverns</li>
          <li>Thunderbolt Castle</li>
          <li>Emerald Wilds</li>
          <li>Final Level</li>
        </ol>
      </template>
    </Project>
  </div>
</template>
