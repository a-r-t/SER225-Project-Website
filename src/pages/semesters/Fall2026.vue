<script setup lang="ts">
import { defineProps } from 'vue'

import FiveMusketeers from './fall2026/5-musketeers/FiveMusketeers.vue'
import SevenLevelStudios from './fall2026/7-level-studios/SevenLevelStudios.vue'
import AggroRange from './fall2026/aggro-range/AggroRange.vue'
import Company13 from './fall2026/company-13/Company13.vue'
import Descent from './fall2026/descent/Descent.vue'
import Empire from './fall2026/empire/Empire.vue'
import Ghostbusters from './fall2026/ghostbusters/Ghostbusters.vue'
import JAAMA from './fall2026/jaama/JAAMA.vue'
import NewMatrix from './fall2026/new-matrix/NewMatrix.vue'
import Noble from './fall2026/noble/Noble.vue'
import SleepingHollow from './fall2026/sleeping-hollow/SleepingHollow.vue'


const props = defineProps<{
  team: string
}>()
</script>

<template>
  <div class="root">
    <FiveMusketeers v-if="props.team === '5-musketeers'" />
    <SevenLevelStudios v-else-if="props.team === '7-level-studios'" />
    <AggroRange v-else-if="props.team === 'aggro-range'" />
    <Company13 v-else-if="props.team === 'company-13'" />
    <Descent v-else-if="props.team === 'descent'" />
    <Empire v-else-if="props.team === 'empire'" />
    <Ghostbusters v-else-if="props.team === 'ghostbusters'" />
    <JAAMA v-else-if="props.team === 'jaama'" />
    <NewMatrix v-else-if="props.team === 'new-matrix'" />
    <Noble v-else-if="props.team === 'noble'" />
    <SleepingHollow v-else-if="props.team === 'sleeping-hollow'" />
    <p v-else class="error-message">Invalid Team!</p>
  </div>
</template>

<style scoped>
.error-message {
  color: red;
  margin-left: 20px;
  font-size: 20px;
}
</style>
