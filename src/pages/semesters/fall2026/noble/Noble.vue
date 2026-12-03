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

const teamName = ref('Noble')
const repoUrl = ref('https://github.com/owengcottingham-pixel/NobleQuest')
const developerNames = ref<string[]>(['Hayden Kwon', 'Jeffrey Savage', 'Lucas Supey', 'Michael Perrotta', 'Owen Cottingham'])
const managerNames = ref<string[]>(['Andrew Ozimek'])
const heroScreenshotFilePath = ref(new URL('./assets/titlescreen.png', import.meta.url).href)
const genre = ref('Platformer')
const screenshots = ref<Screenshot[]>([
  { filePath: new URL('./assets/gameplay1.png', import.meta.url).href, description: 'Fight your way through the mountains with your sword and crossbow!' },
  { filePath: new URL('./assets/gameplay2.png', import.meta.url).href, description: 'Battle Gourdzilla in the dark forest!' },
  { filePath: new URL('./assets/gameplay3.png', import.meta.url).href, description: 'Take on the Lava Boss deep in the volcanic caverns!' },
  { filePath: new URL('./assets/gameplay4.png', import.meta.url).href, description: 'Face the Cloud God high above the world!' },
])
const videos = ref<Video[]>([
  { filePath: new URL('./assets/game-video.mp4', import.meta.url).href, description: 'Full Game Playthrough' },
])
const downloads = ref<Download[]>([
  { url: 'https://drive.google.com/uc?export=download&id=1h10Qaadzpl4Ajzw2d9EfGf46__H6Kd_k', description: 'Download JAR File (must have Java 25 or greater installed)' }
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
          You play as a person who has spent their entire life hearing the same strange story: somewhere beyond the mountains, hidden deep within the most dangerous parts of the world, there is a village inhabited by magical monks.
          According to the story, these monks possess infinite wisdom. They are said to know the answer to every question, understand every mystery, and have lived for thousands of years.
          As a child, you believed every word. As you grew older, however, you began to realize that almost everyone considered the story nothing more than an old folk tale.
        </p>
        <p>
          Years later, you decide to prove that the story is true. With an old map passed down through your family and a few supplies, you begin your journey.
          The path takes you farther from civilization than you have ever been. You travel through forests where the trees seem to move when you aren't looking, across frozen mountains, and through dark caves filled with strange glowing crystals.
          Eventually, you descend into enormous volcanic caverns where rivers of lava block your path. Every obstacle makes you question whether the village was ever real, but something keeps pushing you forward.
        </p>
        <p>
          After weeks of traveling, you finally reach the location marked on the map. Hidden between towering mountains is a small village unlike anything you have ever seen.
          Stone buildings are covered in glowing symbols, waterfalls flow upward into the sky, and hundreds of monks quietly move through the streets. The story was true.
          But the monks don't seem surprised to see you. Instead, they immediately ask for your help.
        </p>
        <p>
          You learn that the village's source of wisdom is beginning to disappear. Beneath the village is an ancient temple containing a mysterious artifact known as the Heart of Knowledge.
          For thousands of years, the monks have protected it. The artifact gives the village its incredible wisdom, but something has recently awakened beneath the temple and is draining its power.
          The monks cannot stop it themselves. Their ancient rules prevent them from leaving the village, and only someone who has not been trained in their ways can enter the deepest part of the temple.
          That is why they waited for you.
        </p>
        <p>
          You descend beneath the village and discover that the temple is far older than the monks themselves. Along the way, you uncover carvings that tell a different version of the folk tale.
          The monks were never given infinite wisdom. Instead, they were tasked with guarding a terrible source of knowledge&mdash;one capable of answering any question, including questions that were never meant to be answered.
        </p>
        <p>
          At the bottom of the temple, you finally discover what has been draining the Heart of Knowledge. It isn't a monster. It is the knowledge itself.
          The artifact has become corrupted, and it has begun consuming the memories and wisdom of the monks to make itself stronger.
          Now you must decide whether to destroy the Heart of Knowledge and save the village, or preserve it and gain access to the infinite wisdom everyone has spent centuries searching for.
        </p>
        <p>
          For the first time, you realize the old story was never really about finding a village with all the answers. It was about discovering whether having every answer is worth the cost.
        </p>
      </template>

      <template #instructions>
        <p>This game is made to be played with a mouse and keyboard; there is no controller support.</p>
        <h4>Controls:</h4>
        <ul>
          <li>WASD: Move</li>
          <li>W or Space: Jump</li>
          <li>J: Attack with your sword</li>
          <li>Left Click: Shoot your crossbow</li>
        </ul>
        <p>The controls can be changed in the settings.</p>
      </template>

      <template #notes>
        <h4>Goal:</h4>
        <p>
          The goal of the game is to progress through the 3 main stages (levels) of the game. You do this to reach the monk village that you have heard about since you were a kid.
          When you reach this place, you will be asked to help retrieve a powerful book of knowledge.
          Each level has its own unique theme and play style that you will have to master. Within these levels you will face 3 different bosses that will also present their own challenges.
        </p>
      </template>
    </Project>
  </div>
</template>
