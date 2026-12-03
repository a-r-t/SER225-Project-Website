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

const teamName = ref('7 Level Studios')
const repoUrl = ref('https://github.com/Tammy-Pham/Severed-Grace')
const developerNames = ref<string[]>(['Alyssa Marie Amorando', 'Parker Adam Bruso', 'Reyhan Bensadok', 'Tammy Pham'])
const managerNames = ref<string[]>(['Ryan Davis', 'Zachary Nedell'])
const heroScreenshotFilePath = ref(undefined)
const genre = ref('Action')
const screenshots = ref<Screenshot[]>([])
const videos = ref<Video[]>([])
const downloads = ref<Download[]>([
  { url: 'https://drive.google.com/uc?export=download&id=1oly-3tNCywFEANYT65qSEXXXz2MSjtz7', description: 'Download JAR File (must have Java 25 or greater installed)' }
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
          In Severed Grace, you play as the Fallen Angel, fighting through 7 levels of enemies and bosses.
          The weapons you choose affect your karma, and after Level 7 you will see the ending that matches it.
        </p>
      </template>

      <template #instructions>
        <h4>Controls:</h4>
        <ul>
          <li>Up/Down Arrow Keys: Move menu cursor</li>
          <li>Space: Select menu option</li>
          <li>Space: Advance cutscene dialogue</li>
          <li>WASD: Move the Fallen Angel</li>
          <li>Mouse: Aim/face a direction (your character faces toward the cursor)</li>
          <li>R: Roll</li>
          <li>Left Click: Attack (click directly on the enemy, see below)</li>
          <li>Left Click: Open the boss's chest (stand right up against the chest)</li>
          <li>Q, then click a location: Wall of Fire</li>
          <li>E, then click a location: God Light</li>
          <li>Walk over a weapon: Pick it up</li>
          <li>Space: Return to menu from the ending</li>
        </ul>

        <h4>How to Play:</h4>
        <ul>
          <li>On the main menu, highlight PLAY GAME and press Space.</li>
          <li>A short cutscene plays. Press Space to read through each line of dialogue. A "Level 1" screen appears briefly, then the level begins.</li>
          <li>Your health bar is in the top-left corner. On Level 1, a wave of enemies attacks right away. Enemies chase you and deal damage on contact, and ranged enemies shoot fireballs at you. Keep moving!</li>
          <li>Defeat every regular enemy. Once they are all gone, the boss appears in the middle of the screen.</li>
          <li>Attacking: walk close to an enemy (roughly two character-widths away), put your mouse cursor on top of it, and left click. Clicking empty space or clicking from too far away does nothing. Attacks have a short cooldown (about half a second), so holding or spam-clicking will not attack faster.</li>
          <li>The boss takes a different number of hits to defeat depending on the weapon. When it dies, a chest appears and the exit door opens.</li>
          <li>The Wall of Fire ability creates a wall of fire between the player and the location clicked after pressing Q. It does 12 damage to anything hit.</li>
          <li>God Light creates a beam of light at the location clicked after pressing E. It does 70 damage to anything hit.</li>
          <li>Walk into the chest so you are touching it and left click to open it. A sword or a battle axe drops at random. Walk over it to pick it up. The sword changes your character's appearance and gives +5 karma; the axe gives &minus;5 karma.</li>
          <li>Walk into the open exit door to go to the next level. After Level 7 you see the ending that matches your karma.</li>
        </ul>
      </template>

      <template #notes>
        <h4>Abilities:</h4>
        <ul>
          <li>You will gain abilities at certain points in the game.</li>
          <li>Line of Fire: lets you use your mouse to drag a line from your position to where you want it to end. You will get this when you enter Level 6.</li>
          <li>Lightning: an area-of-effect ability that deals damage in a circle.</li>
          <li>Both abilities have a cooldown of 1 second.</li>
        </ul>

        <h4>Items:</h4>
        <ul>
          <li>Players will gain a health potion at Levels 2, 4, and 6.</li>
        </ul>

        <h4>Endings:</h4>
        <ul>
          <li>There are two endings that you can reach.</li>
        </ul>
      </template>
    </Project>
  </div>
</template>
