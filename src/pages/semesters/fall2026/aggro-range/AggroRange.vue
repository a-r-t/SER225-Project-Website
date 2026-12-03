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

const teamName = ref('Aggro Range')
const repoUrl = ref('https://github.com/MatteoSaponara/blitzgoblin')
const developerNames = ref<string[]>(['Aiden Buckley', 'Declan Angle', 'Liam Rua', 'Matteo Saponara', 'Sawyer Enchura'])
const managerNames = ref<string[]>(['Isaias Barreto', 'Luke Petrocelli'])
const heroScreenshotFilePath = ref(new URL('./assets/titlescreen.png', import.meta.url).href)
const genre = ref('Platformer, Shooter')
const screenshots = ref<Screenshot[]>([
  { filePath: new URL('./assets/cave-platforming.png', import.meta.url).href, description: 'Navigate the caves and collect coins!' },
  { filePath: new URL('./assets/cave-combat.png', import.meta.url).href, description: 'Blast your way through anything standing in your way!' },
  { filePath: new URL('./assets/deeper-caves.png', import.meta.url).href, description: 'The deeper you go, the greater the risks and the bigger the rewards!' },
  { filePath: new URL('./assets/gambling-room.png', import.meta.url).href, description: 'Try your luck at the Slot Machine in the Gambling Room!' },
])
const videos = ref<Video[]>([])
const downloads = ref<Download[]>([
  { url: 'https://drive.google.com/uc?export=download&id=1eQISsW9-V3YPqRnbZJ6gZ7XmHg3lGm1l', description: 'Download JAR File (must have Java 25 or greater installed)' }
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
          In Blitz Goblin, your goal is to make your way through each level, defeat anything standing in your way, collect ammunition, and gather as much loot as possible.
          The deeper you go, the greater the risks and the bigger the rewards.
          Your greed will eventually lead you to the Final Boss, standing between you and whatever riches lie beyond.
        </p>
      </template>

      <template #instructions>
        <h4>Controls:</h4>
        <ul>
          <li>A/D: Move left and right</li>
          <li>W or Spacebar: Jump</li>
          <li>S: Crouch</li>
          <li>E: Interact with objects such as signs</li>
          <li>
            Switch weapons (each weapon has its own firing style and recoil):
            <ul>
              <li>1: Single Shot</li>
              <li>2: Twelve Shot</li>
              <li>3: Cannon</li>
            </ul>
          </li>
        </ul>

        <h4>Gambling Room:</h4>
        <p>
          You can visit the Gambling Room at the end of each level and try your luck with the Slot Machine.
          Possible rewards include permanent health, temporary hearts, increased weapon damage, and more coins to gamble away.
          Of course, there's always a chance you walk away with nothing.
        </p>
      </template>

      <template #notes>
        <ul>
          <li>Select How to Play on the title screen to see the controls.</li>
          <li>Press E when next to signs to read them for tips.</li>
          <li>There are debug controls you can find.</li>
        </ul>
      </template>
    </Project>
  </div>
</template>
