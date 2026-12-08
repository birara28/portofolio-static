<script setup>
const props = defineProps({
  work: {
    type: Object,
    required: true,
  },
})

const colors = computed(() => {
  const palette = props.work.palette ?? []

  return [
    palette[0] ?? '#789CF5',
    palette[1] ?? '#F6DFA0',
    palette[2] ?? '#F3BCCB',
    palette[3] ?? '#1C2B49',
  ]
})
</script>

<template>
  <img v-if="props.work.image" :src="props.work.image" :alt="props.work.title">
  <svg
    v-else
    viewBox="0 0 400 300"
    role="img"
    :aria-label="props.work.title"
    xmlns="http://www.w3.org/2000/svg"
  >
    <rect width="400" height="300" :fill="colors[0]" />

    <template v-if="props.work.shape === 'dashboard'">
      <rect x="28" y="28" width="344" height="244" rx="18" fill="#fff" />
      <rect x="28" y="28" width="82" height="244" rx="18" :fill="colors[3]" />
      <circle cx="69" cy="58" r="13" :fill="colors[1]" />
      <rect x="48" y="91" width="42" height="8" rx="4" fill="#fff" opacity=".8" />
      <rect x="48" y="114" width="32" height="7" rx="3.5" fill="#fff" opacity=".45" />
      <rect x="48" y="137" width="38" height="7" rx="3.5" fill="#fff" opacity=".45" />
      <rect x="130" y="48" width="145" height="13" rx="6.5" :fill="colors[3]" />
      <rect x="130" y="74" width="85" height="7" rx="3.5" :fill="colors[0]" opacity=".45" />
      <rect x="130" y="102" width="103" height="57" rx="10" :fill="colors[1]" />
      <rect x="246" y="102" width="103" height="57" rx="10" :fill="colors[2]" />
      <rect x="130" y="177" width="219" height="72" rx="10" fill="#eaf3ff" />
      <path d="M146 229 Q177 216 201 224 T253 203 T332 191" fill="none" :stroke="colors[0]" stroke-width="7" stroke-linecap="round" />
    </template>

    <template v-else-if="props.work.shape === 'mobile'">
      <rect x="138" y="14" width="124" height="272" rx="22" fill="#fff" />
      <rect x="148" y="27" width="104" height="246" rx="14" fill="#eaf3ff" />
      <rect x="183" y="34" width="34" height="5" rx="2.5" :fill="colors[3]" opacity=".55" />
      <circle cx="200" cy="91" r="33" :fill="colors[1]" />
      <path d="M177 96 Q200 59 223 96" fill="none" :stroke="colors[0]" stroke-width="7" stroke-linecap="round" />
      <rect x="161" y="139" width="78" height="11" rx="5.5" :fill="colors[3]" />
      <rect x="161" y="158" width="57" height="6" rx="3" :fill="colors[3]" opacity=".35" />
      <rect x="161" y="181" width="78" height="31" rx="9" :fill="colors[2]" />
      <rect x="161" y="222" width="78" height="31" rx="9" :fill="colors[0]" />
      <circle cx="174" cy="196" r="6" fill="#fff" opacity=".9" />
      <circle cx="174" cy="237" r="6" fill="#fff" opacity=".9" />
    </template>

    <template v-else-if="props.work.shape === 'sun'">
      <circle cx="200" cy="142" r="90" :fill="colors[1]" />
      <path d="M0 225 Q100 160 200 225 T400 225 V300 H0Z" :fill="colors[2]" />
      <path d="M0 260 Q100 205 200 260 T400 260 V300 H0Z" :fill="colors[3]" />
    </template>

    <template v-else-if="props.work.shape === 'wave'">
      <path d="M0 95 Q100 20 200 95 T400 95 V300 H0Z" :fill="colors[1]" />
      <path d="M0 165 Q100 90 200 165 T400 165 V300 H0Z" :fill="colors[2]" />
      <path d="M0 235 Q100 160 200 235 T400 235 V300 H0Z" :fill="colors[3]" />
    </template>

    <template v-else-if="props.work.shape === 'bloom'">
      <g transform="translate(200 150)">
        <ellipse
          v-for="petal in 12"
          :key="petal"
          cy="-66"
          rx="27"
          ry="62"
          :fill="colors[2]"
          :transform="`rotate(${petal * 30})`"
        />
        <circle r="38" :fill="colors[1]" />
      </g>
    </template>

    <template v-else-if="props.work.shape === 'grid'">
      <g v-for="row in 4" :key="row">
        <circle
          v-for="column in 6"
          :key="column"
          :cx="35 + (column - 1) * 66"
          :cy="35 + (row - 1) * 76"
          r="23"
          :fill="colors[(row + column) % colors.length]"
        />
      </g>
    </template>

    <template v-else>
      <rect x="45" y="45" width="130" height="105" rx="8" :fill="colors[1]" />
      <rect x="195" y="45" width="160" height="55" rx="8" :fill="colors[2]" />
      <rect x="195" y="115" width="75" height="125" rx="8" :fill="colors[3]" />
      <rect x="290" y="115" width="65" height="125" rx="8" :fill="colors[1]" />
      <circle cx="110" cy="210" r="45" :fill="colors[2]" />
    </template>
  </svg>
</template>
