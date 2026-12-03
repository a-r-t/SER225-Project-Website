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

const teamName = ref('Ghostbusters')
const repoUrl = ref('https://github.com/CaseyClausen33/Haunted_Housekeeping')
const developerNames = ref<string[]>(['Casey Clausen', 'Danielle Healy', 'Raffaele Valentino', 'Tiffany Miller'])
const managerNames = ref<string[]>(['Anne McCullagh'])
const heroScreenshotFilePath = ref(new URL('./assets/titlescreen.png', import.meta.url).href)
const genre = ref('RPG, Puzzle')
const screenshots = ref<Screenshot[]>([
  { filePath: new URL('./assets/PPSS2-1.png', import.meta.url).href, description: 'Meet the ghosts haunting the hotel!' },
  { filePath: new URL('./assets/PPSS3-1.png', import.meta.url).href, description: 'Rotate the pipes to fix the bathroom!' },
  { filePath: new URL('./assets/PPSS4-1.png', import.meta.url).href, description: 'Turn off every burner to cool down the kitchen!' },
])
const videos = ref<Video[]>([
  { filePath: new URL('./assets/game-video.mp4', import.meta.url).href, description: 'Full Game Playthrough' },
])
const downloads = ref<Download[]>([
  { url: 'https://drive.google.com/uc?export=download&id=1V-ZO4LE-1zAupbG8r73T0QEwR4nX-ijC', description: 'Download JAR File (must have Java 25 or greater installed)' }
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
          Haunted Housekeeping is a 2D family-friendly RPG puzzle game, designed for all ages.
          The game follows the protagonist after they inherit a hotel from their late grandfather.
          While exploring the hotel, they find out that the place is haunted and need to complete tasks (puzzles) to get the hotel restored and ready to open again!
        </p>
      </template>

      <template #instructions>
        <h4>Main Menu:</h4>
        <ul>
          <li>Use the up and down arrows on your keyboard to toggle between options.</li>
          <li>Press the spacebar to make your selection.</li>
        </ul>

        <h4>Gameplay:</h4>
        <ul>
          <li>Once the opening credits begin, use the spacebar to progress through dialogue. This is true when speaking to NPCs as well.</li>
          <li>Use the spacebar to speak to NPCs, open doors, and interact with the environment. When interacting this way, make sure the character is right up against the character/thing that you are trying to interact with.</li>
          <li>If the NPC dialogue is interactive, use the up and down arrow keys to select your dialogue choice and press space on the one you want to choose.</li>
          <li>Use the up, down, left, and right arrows to move the character in the corresponding direction.</li>
          <li>Press C after you have gotten through the opening cutscene to bring up a list of rooms left to complete.</li>
          <li>Once you have completed the last puzzle, you can press ESC to exit to the main menu.</li>
        </ul>

        <h4>Puzzles:</h4>
        <ul>
          <li>After you press the spacebar next to the correct piece of furniture to pull up a puzzle, use your mouse to interact with the puzzle.</li>
          <li>Make sure you pay attention to move or time limits. If you exceed the limit, simply start the puzzle over again.</li>
        </ul>
      </template>

      <template #notes>
        <h4>Bugs:</h4>
        <ul>
          <li>After completing the puzzles, the player may become stuck moving in the direction that they were moving when starting the puzzle. The easiest way to fix this is to press the arrow in that direction again and then release, and the character will stop.</li>
          <li>After completing the library puzzle, the player will be transported to the left of the desk. This doesn't affect gameplay at all; it is just a small bug.</li>
          <li>Sometimes, if you walk up to ghosts, they will walk in the other direction, and it will be difficult to talk to them. The easiest way to remedy this is to approach them from below.</li>
        </ul>

        <h4>Other:</h4>
        <ul>
          <li>There are some map items you can interact with that just make the game more immersive, but that are not essential to the storyline or game progression.</li>
          <li>After completing the final room and returning to the lobby, the gate is unlocked, so you can press the spacebar to open it and go through.</li>
        </ul>
      </template>
    </Project>
  </div>
</template>
