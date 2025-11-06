<script setup>
import { ref, onMounted } from 'vue'
import ProteinNetwork from 'vue-protein-network-visualizer'

const nodes = ref(null)
const edges = ref(null)
const loading = ref(true)
const error = ref(null)

async function loadData() {
  try {
    const [nRes, eRes] = await Promise.all([
      fetch('https://ys-portfolio-site.s3.eu-west-1.amazonaws.com/sample_residue_data.json'),
      fetch('https://ys-portfolio-site.s3.eu-west-1.amazonaws.com/sample_protein_data.json'),
    ])

    if (!nRes.ok) throw new Error(`Nodes fetch failed: ${nRes.status}`)
    if (!eRes.ok) throw new Error(`Edges fetch failed: ${eRes.status}`)

    nodes.value = await nRes.json()
    edges.value = await eRes.json()
  } catch (err) {
    error.value = err && err.message ? err.message : String(err)
  } finally {
    loading.value = false
  }
}

onMounted(loadData)
</script>

<template>
  <div>
    <h1>You did it!</h1>
    <p>
      Visit <a href="https://vuejs.org/" target="_blank" rel="noopener">vuejs.org</a> to read the
      documentation
    </p>

    <section>
      <div v-if="loading">Loading network data…</div>
      <div v-else-if="error">Error loading data: {{ error }}</div>
      <div v-else>
        <!-- Pass fetched nodes and edges into the component. -->
        <ProteinNetwork :nodeData="nodes" :edgeData="edges" />
      </div>
    </section>
  </div>
</template>

<style scoped></style>
