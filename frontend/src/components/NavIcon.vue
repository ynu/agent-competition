<script setup lang="ts">
// 导航菜单动画图标：name 对应各菜单项；`aitool-cat:分类名` 按名称散列取色
import { computed } from 'vue'

const props = defineProps<{ name?: string }>()

const CAT_COLORS = ['#0090ff', '#6a5cff', '#00c6ff', '#ff5ca8', '#30d158', '#fbbf24', '#f97316', '#0d9488']

// 按分类名稳定散列，同一分类始终取同一组颜色
const catColors = computed(() => {
  const key = (props.name || '').split(':')[1] || ''
  let h = 0
  for (let i = 0; i < key.length; i++) h = (h * 31 + key.charCodeAt(i)) >>> 0
  return [0, 1, 2, 3].map((i) => CAT_COLORS[(h + i) % CAT_COLORS.length])
})
</script>

<template>
  <svg v-if="name" class="ni" viewBox="0 0 24 24" fill="none" aria-hidden="true">
    <!-- 首页:小屋 + 呼吸门 + 亮窗 -->
    <template v-if="name === 'home'">
      <path d="M4 11.2 12 4.6l8 6.6" stroke="url(#ni-home)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      <path d="M6.4 10.4V19a1 1 0 0 0 1 1h9.2a1 1 0 0 0 1-1v-8.6" stroke="url(#ni-home)" stroke-width="2" stroke-linecap="round"/>
      <rect x="10.6" y="14" width="2.8" height="6" rx="1" fill="#0090ff" class="ni-pulse"/>
      <circle cx="9.2" cy="13.2" r="1" fill="#fbbf24" class="ni-blink"/>
      <circle cx="14.8" cy="13.2" r="1" fill="#00c6ff" class="ni-blink ni-d2"/>
      <defs>
        <linearGradient id="ni-home" x1="4" y1="5" x2="20" y2="20" gradientUnits="userSpaceOnUse">
          <stop stop-color="#0090ff"/><stop offset="1" stop-color="#6a5cff"/>
        </linearGradient>
      </defs>
    </template>

    <!-- 大模型服务:神经网络节点 -->
    <template v-else-if="name === 'llm'">
      <path d="M6.2 7.2 9.4 9.9M17.8 7.2 14.6 9.9M6.2 16.8 9.4 14.1M17.8 16.8 14.6 14.1" stroke="#0090ff" stroke-width="1.4" stroke-linecap="round" opacity=".5" class="ni-flow"/>
      <circle cx="4.5" cy="6" r="1.9" fill="#0090ff" class="ni-blink"/>
      <circle cx="19.5" cy="6" r="1.9" fill="#00c6ff" class="ni-blink ni-d2"/>
      <circle cx="4.5" cy="18" r="1.9" fill="#00c6ff" class="ni-blink ni-d3"/>
      <circle cx="19.5" cy="18" r="1.9" fill="#6a5cff" class="ni-blink ni-d2"/>
      <circle cx="12" cy="12" r="3.4" fill="url(#ni-llm)" class="ni-pulse"/>
      <defs>
        <linearGradient id="ni-llm" x1="8.6" y1="8.6" x2="15.4" y2="15.4" gradientUnits="userSpaceOnUse">
          <stop stop-color="#0090ff"/><stop offset="1" stop-color="#6a5cff"/>
        </linearGradient>
      </defs>
    </template>

    <!-- 算力服务:芯片矩阵 -->
    <template v-else-if="name === 'compute'">
      <g stroke="#0090ff" stroke-width="1.6" stroke-linecap="round" opacity=".65">
        <path d="M9 3.4v2M15 3.4v2M9 18.6v2M15 18.6v2M3.4 9h2M3.4 15h2M18.6 9h2M18.6 15h2"/>
      </g>
      <rect x="6" y="6" width="12" height="12" rx="2.6" fill="url(#ni-comp)" class="ni-breathe"/>
      <rect x="9.6" y="9.6" width="4.8" height="4.8" rx="1.2" fill="#fff" opacity=".92" class="ni-pulse"/>
      <circle cx="20.4" cy="4" r="1.3" fill="#fbbf24" class="ni-tw"/>
      <defs>
        <linearGradient id="ni-comp" x1="6" y1="6" x2="18" y2="18" gradientUnits="userSpaceOnUse">
          <stop stop-color="#0090ff"/><stop offset="1" stop-color="#00c6ff"/>
        </linearGradient>
      </defs>
    </template>

    <!-- 智能体服务:机器人头像 -->
    <template v-else-if="name === 'agent'">
      <path d="M12 4.4v2" stroke="#6a5cff" stroke-width="1.8" stroke-linecap="round"/>
      <circle cx="12" cy="3.2" r="1.4" fill="#ff5ca8" class="ni-blink"/>
      <rect x="5" y="6.4" width="14" height="11" rx="4.2" fill="url(#ni-agent)" class="ni-float"/>
      <circle cx="9.6" cy="11.6" r="1.5" fill="#fff" class="ni-eye"/>
      <circle cx="14.4" cy="11.6" r="1.5" fill="#fff" class="ni-eye ni-d2"/>
      <path d="M10 14.8h4" stroke="#fff" stroke-width="1.4" stroke-linecap="round" opacity=".85" class="ni-smile"/>
      <path d="M2.8 11v3M21.2 11v3" stroke="#6a5cff" stroke-width="1.8" stroke-linecap="round" opacity=".7"/>
      <defs>
        <linearGradient id="ni-agent" x1="5" y1="6.4" x2="19" y2="17.4" gradientUnits="userSpaceOnUse">
          <stop stop-color="#818cf8"/><stop offset="1" stop-color="#6a5cff"/>
        </linearGradient>
      </defs>
    </template>

    <!-- AI工具:魔法棒星光 -->
    <template v-else-if="name === 'aitool'">
      <path d="M5 19 15.2 8.8" stroke="url(#ni-aitool)" stroke-width="2.6" stroke-linecap="round"/>
      <path d="M17.6 3.2l.9 2.2 2.2.9-2.2.9-.9 2.2-.9-2.2-2.2-.9 2.2-.9z" fill="#fbbf24" class="ni-tw"/>
      <path d="M5.6 3.8l.6 1.5 1.5.6-1.5.6-.6 1.5-.6-1.5-1.5-.6 1.5-.6z" fill="#ff5ca8" class="ni-tw ni-d2"/>
      <path d="M19.6 14.6l.5 1.3 1.3.5-1.3.5-.5 1.3-.5-1.3-1.3-.5 1.3-.5z" fill="#00c6ff" class="ni-tw ni-d3"/>
      <defs>
        <linearGradient id="ni-aitool" x1="5" y1="19" x2="15.5" y2="8.5" gradientUnits="userSpaceOnUse">
          <stop stop-color="#0090ff"/><stop offset="1" stop-color="#22d3ee"/>
        </linearGradient>
      </defs>
    </template>

    <!-- 联系我们:信封 + 飞出的信号点 -->
    <template v-else-if="name === 'contact'">
      <rect x="3.6" y="6.2" width="16.8" height="11.6" rx="2.4" fill="#fff" stroke="url(#ni-contact)" stroke-width="2"/>
      <path d="M4.4 7.6 12 13l7.6-5.4" stroke="url(#ni-contact)" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
      <circle cx="21" cy="4.6" r="1.5" fill="#ff5ca8" class="ni-ping"/>
      <circle cx="21" cy="4.6" r="2.8" stroke="#ff5ca8" stroke-width="1" opacity=".5" class="ni-ping"/>
      <defs>
        <linearGradient id="ni-contact" x1="3.6" y1="6" x2="20.4" y2="18" gradientUnits="userSpaceOnUse">
          <stop stop-color="#0090ff"/><stop offset="1" stop-color="#6a5cff"/>
        </linearGradient>
      </defs>
    </template>

    <!-- 本地大模型服务:服务器机架 -->
    <template v-else-if="name === 'llm-local'">
      <rect x="4.5" y="4" width="15" height="7" rx="2" fill="url(#ni-lloc)" opacity=".92"/>
      <rect x="4.5" y="13" width="15" height="7" rx="2" fill="url(#ni-lloc)" opacity=".62" class="ni-breathe"/>
      <circle cx="7.8" cy="7.5" r="1.1" fill="#30d158" class="ni-blink"/>
      <circle cx="10.6" cy="7.5" r="1.1" fill="#fff" opacity=".7"/>
      <circle cx="7.8" cy="16.5" r="1.1" fill="#fbbf24" class="ni-blink ni-d2"/>
      <path d="M14 7.5h3.2M14 16.5h3.2" stroke="#fff" stroke-width="1.4" stroke-linecap="round" class="ni-flow"/>
      <defs>
        <linearGradient id="ni-lloc" x1="4.5" y1="4" x2="19.5" y2="20" gradientUnits="userSpaceOnUse">
          <stop stop-color="#0090ff"/><stop offset="1" stop-color="#0891b2"/>
        </linearGradient>
      </defs>
    </template>

    <!-- 阿里大模型服务:云朵 + 上升箭头 -->
    <template v-else-if="name === 'llm-ali'">
      <path d="M7.2 17.6h9.6a3.6 3.6 0 0 0 .7-7.13 5.4 5.4 0 0 0-10.5-1.1A3.9 3.9 0 0 0 7.2 17.6Z" fill="url(#ni-lali)" class="ni-float"/>
      <g class="ni-up">
        <path d="M12 15.4v-4.8M9.8 12.4 12 10.2l2.2 2.2" stroke="#fff" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
      </g>
      <circle cx="20.6" cy="5" r="1.3" fill="#fbbf24" class="ni-tw"/>
      <defs>
        <linearGradient id="ni-lali" x1="4.6" y1="5.6" x2="19.4" y2="17.6" gradientUnits="userSpaceOnUse">
          <stop stop-color="#ff9f1c"/><stop offset="1" stop-color="#ff5ca8"/>
        </linearGradient>
      </defs>
    </template>

    <!-- 创建智能体:机器人 + 加号 -->
    <template v-else-if="name === 'agent-create'">
      <path d="M9.5 5.6v1.8" stroke="#6a5cff" stroke-width="1.6" stroke-linecap="round"/>
      <rect x="3.6" y="7.4" width="12" height="9.6" rx="3.4" fill="url(#ni-agc)" class="ni-float"/>
      <circle cx="7.4" cy="11.8" r="1.3" fill="#fff" class="ni-eye"/>
      <circle cx="11.8" cy="11.8" r="1.3" fill="#fff" class="ni-eye ni-d2"/>
      <path d="M7.8 14.6h3.6" stroke="#fff" stroke-width="1.3" stroke-linecap="round" opacity=".85"/>
      <circle cx="19" cy="5.4" r="3.4" fill="#30d158" class="ni-pulse"/>
      <path d="M19 3.8v3.2M17.4 5.4h3.2" stroke="#fff" stroke-width="1.5" stroke-linecap="round"/>
      <defs>
        <linearGradient id="ni-agc" x1="3.6" y1="7.4" x2="15.6" y2="17" gradientUnits="userSpaceOnUse">
          <stop stop-color="#818cf8"/><stop offset="1" stop-color="#6a5cff"/>
        </linearGradient>
      </defs>
    </template>

    <!-- 智能体大赛:奖杯闪耀 -->
    <template v-else-if="name === 'agent-comp'">
      <path d="M8.2 4.4h7.6v4.8a3.8 3.8 0 0 1-7.6 0Z" fill="url(#ni-agt)" class="ni-breathe"/>
      <path d="M8.2 5.6H5.8a2.6 2.6 0 0 0 0 5.2h.7M15.8 5.6h2.4a2.6 2.6 0 0 1 0 5.2h-.7" stroke="#f97316" stroke-width="1.8" stroke-linecap="round"/>
      <path d="M12 13v2.6M8.8 19h6.4M10 15.6h4l.8 3.4H9.2Z" stroke="#f97316" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
      <rect x="10" y="5" width="1.8" height="6.4" rx="0.9" fill="#fff" opacity=".55" class="ni-glint"/>
      <circle cx="20.4" cy="3.6" r="1.2" fill="#fbbf24" class="ni-tw"/>
      <defs>
        <linearGradient id="ni-agt" x1="8.2" y1="4.4" x2="15.8" y2="13" gradientUnits="userSpaceOnUse">
          <stop stop-color="#fbbf24"/><stop offset="1" stop-color="#f97316"/>
        </linearGradient>
      </defs>
    </template>

    <!-- 智能体广场:四宫格 -->
    <template v-else-if="name === 'agent-plaza'">
      <rect x="4" y="4" width="7.2" height="7.2" rx="1.8" fill="url(#ni-agp)" opacity=".85"/>
      <rect x="12.8" y="4" width="7.2" height="7.2" rx="1.8" fill="url(#ni-agp)" opacity=".45" class="ni-blink"/>
      <rect x="4" y="12.8" width="7.2" height="7.2" rx="1.8" fill="url(#ni-agp)" opacity=".45" class="ni-blink ni-d2"/>
      <rect x="12.8" y="12.8" width="7.2" height="7.2" rx="1.8" fill="url(#ni-agp)" class="ni-pulse"/>
      <defs>
        <linearGradient id="ni-agp" x1="4" y1="4" x2="20" y2="20" gradientUnits="userSpaceOnUse">
          <stop stop-color="#00c6ff"/><stop offset="1" stop-color="#6a5cff"/>
        </linearGradient>
      </defs>
    </template>

    <!-- 大赛方案:文档书写 -->
    <template v-else-if="name === 'comp-plan'">
      <path d="M6.5 3.8h7.4L18.5 8.4V19a1.6 1.6 0 0 1-1.6 1.6H6.5A1.6 1.6 0 0 1 4.9 19V5.4A1.6 1.6 0 0 1 6.5 3.8Z" fill="#fff" stroke="url(#ni-cp)" stroke-width="1.8"/>
      <path d="M13.6 3.8V8.4h4.6" stroke="url(#ni-cp)" stroke-width="1.8" stroke-linejoin="round"/>
      <path d="M8 12.6h8M8 15.8h5.4" stroke="#0090ff" stroke-width="1.7" stroke-linecap="round" class="ni-ink"/>
      <circle cx="19.6" cy="4.4" r="1.2" fill="#fbbf24" class="ni-tw"/>
      <defs>
        <linearGradient id="ni-cp" x1="4.9" y1="3.8" x2="18.5" y2="20.6" gradientUnits="userSpaceOnUse">
          <stop stop-color="#0090ff"/><stop offset="1" stop-color="#6a5cff"/>
        </linearGradient>
      </defs>
    </template>

    <!-- 作品提交:托盘上传 -->
    <template v-else-if="name === 'comp-submit'">
      <path d="M4.4 14.8v3.6A1.6 1.6 0 0 0 6 20h12a1.6 1.6 0 0 0 1.6-1.6v-3.6" stroke="url(#ni-cs)" stroke-width="2" stroke-linecap="round"/>
      <g class="ni-up">
        <path d="M12 14.4V4.8M8.4 8.2 12 4.6l3.6 3.6" stroke="#30d158" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
      </g>
      <circle cx="20.2" cy="4.6" r="1.2" fill="#fbbf24" class="ni-tw"/>
      <defs>
        <linearGradient id="ni-cs" x1="4.4" y1="14.8" x2="19.6" y2="20" gradientUnits="userSpaceOnUse">
          <stop stop-color="#0090ff"/><stop offset="1" stop-color="#6a5cff"/>
        </linearGradient>
      </defs>
    </template>

    <!-- 参赛作品:奖章之星 -->
    <template v-else-if="name === 'comp-works'">
      <circle cx="12" cy="9.4" r="5.4" fill="url(#ni-cw)" class="ni-breathe"/>
      <path d="m12 6.6 1 2 2.2.3-1.6 1.5.4 2.2-2-1.1-2 1.1.4-2.2-1.6-1.5 2.2-.3z" fill="#fff"/>
      <path d="M9.2 13.8 7.6 20l4.4-2.3 4.4 2.3-1.6-6.2" stroke="#ff5ca8" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
      <circle cx="20.4" cy="4.4" r="1.2" fill="#fbbf24" class="ni-tw"/>
      <defs>
        <linearGradient id="ni-cw" x1="6.6" y1="4" x2="17.4" y2="14.8" gradientUnits="userSpaceOnUse">
          <stop stop-color="#fbbf24"/><stop offset="1" stop-color="#f97316"/>
        </linearGradient>
      </defs>
    </template>

    <!-- 课程资料:翻开的书 -->
    <template v-else-if="name === 'comp-materials'">
      <path d="M4.5 5.6A1.8 1.8 0 0 1 6.3 3.8H19v13.8H6.3a1.8 1.8 0 0 0-1.8 1.8Z" fill="url(#ni-cm)" class="ni-breathe"/>
      <path d="M19 17.6H8.6l3.2-3.8H19" fill="#fff" opacity=".85"/>
      <path d="M8.4 7.6h7M8.4 10.8h5" stroke="#fff" stroke-width="1.5" stroke-linecap="round" opacity=".8" class="ni-flow"/>
      <path d="M4.5 19.4A1.8 1.8 0 0 1 6.3 17.6H19v2.6H6.3" stroke="#0d9488" stroke-width="1.6" stroke-linecap="round"/>
      <defs>
        <linearGradient id="ni-cm" x1="4.5" y1="3.8" x2="19" y2="17.6" gradientUnits="userSpaceOnUse">
          <stop stop-color="#34d399"/><stop offset="1" stop-color="#0d9488"/>
        </linearGradient>
      </defs>
    </template>

    <!-- AI工具分类:按分类名取色的星光点阵 -->
    <template v-else-if="name.startsWith('aitool-cat:')">
      <circle cx="7.5" cy="7.5" r="2.7" :fill="catColors[0]" class="ni-pulse"/>
      <circle cx="16.5" cy="7.5" r="2.7" :fill="catColors[1]" class="ni-pulse ni-d2"/>
      <circle cx="7.5" cy="16.5" r="2.7" :fill="catColors[2]" class="ni-pulse ni-d3"/>
      <circle cx="16.5" cy="16.5" r="2.7" :fill="catColors[3]" class="ni-pulse ni-d2"/>
    </template>

    <!-- 兜底:星光点阵 -->
    <template v-else>
      <circle cx="7.5" cy="7.5" r="2.7" fill="#0090ff" class="ni-pulse"/>
      <circle cx="16.5" cy="7.5" r="2.7" fill="#6a5cff" class="ni-pulse ni-d2"/>
      <circle cx="7.5" cy="16.5" r="2.7" fill="#00c6ff" class="ni-pulse ni-d3"/>
      <circle cx="16.5" cy="16.5" r="2.7" fill="#ff5ca8" class="ni-pulse ni-d2"/>
    </template>
  </svg>
</template>

<style scoped>
/* 默认随文字大小缩放（1.15em ≈ 17px @15px 文字），可通过外部 class 覆盖 */
.ni {
  width: 1.15em;
  height: 1.15em;
  flex-shrink: 0;
  display: inline-block;
  vertical-align: -0.18em;
}

.ni [class^='ni-'],
.ni [class*=' ni-'] {
  transform-box: fill-box;
  transform-origin: center;
}

.ni-blink {
  animation: ni-blink 1.6s ease-in-out infinite;
}
.ni-d2 {
  animation-delay: 0.3s;
}
.ni-d3 {
  animation-delay: 0.6s;
}
.ni-pulse {
  animation: ni-pulse 1.8s ease-in-out infinite;
}
.ni-breathe {
  animation: ni-breathe 2.2s ease-in-out infinite;
}
.ni-flow {
  animation: ni-flow 1.8s ease-in-out infinite;
}
.ni-float {
  animation: ni-float 2.2s ease-in-out infinite;
}
.ni-eye {
  animation: ni-eye 2.6s ease-in-out infinite;
}
.ni-smile {
  stroke-dasharray: 6;
  animation: ni-smile 2.6s ease-in-out infinite;
}
.ni-tw {
  animation: ni-tw 1.4s cubic-bezier(0.34, 1.56, 0.64, 1) infinite;
}
.ni-up {
  animation: ni-up 1.4s ease-in-out infinite;
}
.ni-glint {
  animation: ni-glint 1.9s ease-in-out infinite;
}
.ni-ping {
  animation: ni-ping 1.6s ease-out infinite;
}
.ni-ink {
  stroke-dasharray: 10;
  animation: ni-ink 2s ease-in-out infinite;
}

@keyframes ni-blink {
  0%, 100% { opacity: 0.35; }
  50% { opacity: 1; }
}
@keyframes ni-pulse {
  0%, 100% { transform: scale(0.88); opacity: 0.85; }
  50% { transform: scale(1.08); opacity: 1; }
}
@keyframes ni-breathe {
  0%, 100% { opacity: 0.85; transform: scale(0.96); }
  50% { opacity: 1; transform: scale(1.03); }
}
@keyframes ni-flow {
  0%, 100% { opacity: 0.25; }
  50% { opacity: 0.9; }
}
@keyframes ni-float {
  0%, 100% { transform: translateY(0.5px); }
  50% { transform: translateY(-1px); }
}
@keyframes ni-eye {
  0%, 88%, 100% { transform: scaleY(1); }
  92%, 96% { transform: scaleY(0.12); }
}
@keyframes ni-smile {
  0%, 45% { stroke-dashoffset: 6; }
  65%, 90% { stroke-dashoffset: 0; }
  100% { stroke-dashoffset: 6; }
}
@keyframes ni-tw {
  0%, 100% { opacity: 0.15; transform: scale(0.5) rotate(-25deg); }
  50% { opacity: 1; transform: scale(1.1) rotate(0deg); }
}
@keyframes ni-up {
  0%, 100% { transform: translateY(1px); }
  50% { transform: translateY(-1.5px); }
}
@keyframes ni-glint {
  0%, 100% { opacity: 0.15; transform: scaleX(0.5); }
  50% { opacity: 0.7; transform: scaleX(1); }
}
@keyframes ni-ping {
  0% { transform: scale(0.6); opacity: 1; }
  80%, 100% { transform: scale(1.4); opacity: 0.2; }
}
@keyframes ni-ink {
  0% { stroke-dashoffset: 10; }
  45%, 70% { stroke-dashoffset: 0; }
  100% { stroke-dashoffset: 10; }
}

@media (prefers-reduced-motion: reduce) {
  .ni [class^='ni-'],
  .ni [class*=' ni-'] {
    animation: none !important;
  }
}
</style>
