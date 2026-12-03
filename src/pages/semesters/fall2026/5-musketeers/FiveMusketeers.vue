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

const teamName = ref('5 Musketeers')
const repoUrl = ref('https://github.com/JohnDBlandford/5_Musketeers')
const developerNames = ref<string[]>(['Derek Homel', 'John Blandford', 'Nicholas Obando', 'Ronan Sheehan', 'Spencer Horowitz'])
const managerNames = ref<string[]>(['Evan Alves', 'Hunter Pageau'])
const heroScreenshotFilePath = ref(new URL('./assets/titlescreen.png', import.meta.url).href)
const genre = ref('RPG')
const screenshots = ref<Screenshot[]>([
  { filePath: new URL('./assets/guild-hall.png', import.meta.url).href, description: 'Visit the Guild Hall to find the Merchant and Blacksmith!' },
  { filePath: new URL('./assets/merchant-menu.png', import.meta.url).href, description: 'Spend your gold on new gear at the Merchant!' },
  { filePath: new URL('./assets/battle.png', import.meta.url).href, description: 'Battle enemies in turn-based combat!' },
  { filePath: new URL('./assets/inventory.png', import.meta.url).href, description: 'Equip your gear from the inventory before heading into battle!' },
])
const videos = ref<Video[]>([
  { filePath: new URL('./assets/game-video.mp4', import.meta.url).href, description: 'Full Game Playthrough' },
])
const downloads = ref<Download[]>([
  { url: 'https://drive.google.com/uc?export=download&id=1irp5mF-F4Jen2TpXoesIrWuzCIbaPK8K', description: 'Download JAR File (must have Java 25 or greater installed)' }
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
          Explore a world falling apart, uncover the story behind what went wrong, and battle enemies in turn-based combat as you collect gear and grow stronger along the way.
        </p>
      </template>

      <template #instructions>
        <h4>Menu Navigation:</h4>
        <ul>
          <li>Use W/S or the Up/Down Arrow Keys to move through the menu.</li>
          <li>Press Enter or Space to select an option.</li>
          <li>Begin starts the game, Credits shows who made it, and Exit closes the game.</li>
        </ul>

        <h4>Controls:</h4>
        <ul>
          <li>
            Exploring:
            <ul>
              <li>WASD or Arrow Keys: Move</li>
              <li>Enter: Interact with signs and NPCs, and continue dialogue</li>
              <li>I: Open inventory</li>
              <li>Mouse click: Click a JUMP button to fast travel</li>
              <li>K: Save game</li>
              <li>L: Load game</li>
            </ul>
          </li>

          <li>
            Map:
            <ul>
              <li>M: Open/Close map</li>
              <li>Esc: Close map</li>
              <li>Q/E: Cycle between the different world maps</li>
              <li>B: Open/Close the Bestiary</li>
              <li>Arrow Keys or Mouse: Cycle through the areas within a world</li>
              <li>Mouse click: Click an area to fast travel</li>
              <li>Z/X: Zoom in and out</li>
            </ul>
          </li>

          <li>
            Inventory:
            <ul>
              <li>Arrow Keys: Move between items</li>
              <li>Enter: Equip or unequip an item</li>
              <li>Esc: Close</li>
            </ul>
          </li>

          <li>
            Battles:
            <ul>
              <li>WASD or Arrow Keys: Move through the menu</li>
              <li>Enter or Space: Select</li>
              <li>1 to 4: Jump straight to a menu option</li>
              <li>B or X: Go back</li>
              <li>Y: See info about an ability</li>
              <li>T: Open the turn history</li>
            </ul>
          </li>

          <li>
            Merchant:
            <ul>
              <li>Left and Right Arrows: Scroll through the items</li>
              <li>Up and Down Arrows: Increase/Decrease quantity of item to buy</li>
              <li>Enter: Buy item</li>
              <li>Esc: Close screen</li>
            </ul>
          </li>

          <li>
            Blacksmith:
            <ul>
              <li>Up and Down Arrows: Scroll through the available items to upgrade. Only the items that meet the duplicate criteria are shown</li>
              <li>Enter: Combine the duplicates</li>
              <li>Esc: Close screen</li>
            </ul>
          </li>

          <li>
            Enchant:
            <ul>
              <li>Up and Down Arrows: Scroll through the list of enchantable gear</li>
              <li>Left and Right Arrows: Scroll through the available enchant books</li>
              <li>Space: Changes the mode from apply enchant to combine enchant</li>
              <li>Enter: Applies changes</li>
              <li>Esc: Close screen</li>
            </ul>
          </li>
        </ul>

        <h4>Combat:</h4>
        <ul>
          <li>Battles start at random as you walk outside of town.</li>
          <li>Battles are turn-based: you pick an action, then the enemy takes its turn.</li>
          <li>
            On your turn you choose one of five actions:
            <ul>
              <li>Melee: Attack with your sword</li>
              <li>Shield: Block with your shield</li>
              <li>Ranged: Attack with your bow or sling</li>
              <li>Heal: Restore HP (once per battle)</li>
              <li>Run: Try to escape</li>
            </ul>
          </li>
          <li>Winning a battle earns you XP and gold.</li>
          <li>If your HP drops to 0, you wake up at the last place you visited.</li>
        </ul>
      </template>

      <template #notes>
        <p>
          Accept quests and defeat enemies to progress and get stronger, so you can move on to the next world and free the world from Dabbah's influence.
          Explore the worlds, encountering enemies, leveling up, fulfilling quests from NPCs, and defeating the Mini-Bosses to move on to the next world.
        </p>
        <ul>
          <li>Visit the Merchant first. When you start the game, head to the Merchant's shop and buy a weapon.</li>
          <li>Buy duplicates, then upgrade. Buy multiple of the same weapon, then take them to the Blacksmith (the Blacksmith is in the same building where you buy the weapons). You can upgrade a weapon once you own more than one of it.</li>
          <li>Make sure to equip items by going into your inventory (pressing I). You must do this before entering a battle.</li>
          <li>You are only able to move on to the next world once you complete a certain amount of quests and defeat that world's Mini-Boss.</li>
          <li>Facing enemies gives you gold and experience to level up and upgrade the gear you use.</li>
          <li>The portals to move from world to world are the black squares.</li>
          <li>Enter the Guild Hall (the dark red building) to find and interact with the Merchant and Blacksmith to use your gold to buy more gear and upgrade your existing gear. The Merchant is the green guy at the top left and the Blacksmith is the red guy on the right.</li>
          <li>Remember to save the game frequently so you don't lose any progress!</li>
          <li>Open chests when you find them to get extra goodies.</li>
          <li>You can enchant your items by buying books from the Merchant and then taking them to the top left of the Guild Hall, diagonal from the Merchant, to complete the enchant process.</li>
          <li>Interacting with NPCs around the map is sometimes a bit finicky. Make sure you are right in front of the NPC to interact with them. You may need to hit Enter a few times.</li>
        </ul>
      </template>
    </Project>
  </div>
</template>
