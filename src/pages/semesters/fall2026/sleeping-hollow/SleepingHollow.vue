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

const teamName = ref('Sleeping Hollow')
const repoUrl = ref('https://github.com/Roberto150-bit/SER225_HorrorGame')
const developerNames = ref<string[]>(['Griffin Labitt', 'Hernest Koroli', 'Lauren Lynch', 'Roberto Pollicino'])
const managerNames = ref<string[]>(['Abner Garza', 'Diya Patel'])
const heroScreenshotFilePath = ref(undefined)
const genre = ref('Horror')
const screenshots = ref<Screenshot[]>([])
const videos = ref<Video[]>([
  { filePath: new URL('./assets/game-video.mp4', import.meta.url).href, description: 'Full Game Playthrough' },
])
const downloads = ref<Download[]>([
  { url: 'https://drive.google.com/uc?export=download&id=16zG3YG7JzZm5K0pHG9AbY1WngKxYclL3', description: 'Download JAR File (must have Java 25 or greater installed)' }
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
      </template>

      <template #instructions>
      </template>

      <template #notes>
      </template>
    </Project>
  </div>
</template>
