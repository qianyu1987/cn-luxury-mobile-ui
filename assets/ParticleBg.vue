<template>
  <canvas ref="canvas" class="particle-canvas" />
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const props = withDefaults(defineProps<{
  count?: number
  color?: string
  connectDistance?: number
  maxSize?: number
}>(), {
  count: 35,
  color: 'rgba(212,167,44,0.3)',
  connectDistance: 120,
  maxSize: 5
})

const canvas = ref<HTMLCanvasElement>()
let animId = 0
let particles: any[] = []
let w = 0, h = 0

onMounted(() => {
  if (!canvas.value) return
  const ctx = canvas.value.getContext('2d')!
  const el = canvas.value.parentElement!

  const init = () => {
    w = el.clientWidth
    h = el.clientHeight
    canvas.value!.width = w
    canvas.value!.height = h
    particles = Array.from({ length: props.count }, () => ({
      x: Math.random() * w,
      y: Math.random() * h,
      r: Math.random() * (props.maxSize - 2) + 2,
      vx: (Math.random() - 0.5) * 0.5,
      vy: (Math.random() - 0.5) * 0.5,
      opacity: Math.random() * 0.5 + 0.1
    }))
  }

  const draw = () => {
    ctx.clearRect(0, 0, w, h)
    particles.forEach((p, i) => {
      // Update
      p.x += p.vx
      p.y += p.vy
      if (p.x < 0) p.x = w
      if (p.x > w) p.x = 0
      if (p.y < 0) p.y = h
      if (p.y > h) p.y = 0

      // Draw particle
      ctx.beginPath()
      ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2)
      ctx.fillStyle = props.color.replace('0.3', String(p.opacity))
      ctx.fill()

      // Connect nearby
      for (let j = i + 1; j < particles.length; j++) {
        const q = particles[j]
        const dx = p.x - q.x
        const dy = p.y - q.y
        const dist = Math.sqrt(dx * dx + dy * dy)
        if (dist < props.connectDistance) {
          ctx.beginPath()
          ctx.moveTo(p.x, p.y)
          ctx.lineTo(q.x, q.y)
          const alpha = (1 - dist / props.connectDistance) * 0.15
          ctx.strokeStyle = props.color.replace('0.3', String(alpha))
          ctx.stroke()
        }
      }
    })
    animId = requestAnimationFrame(draw)
  }

  init()
  draw()
  window.addEventListener('resize', init)
})

onUnmounted(() => {
  cancelAnimationFrame(animId)
  window.removeEventListener('resize', () => {})
})
</script>

<style scoped>
.particle-canvas {
  position: absolute; top: 0; left: 0;
  width: 100%; height: 100%;
  pointer-events: none; z-index: 0;
}
</style>
