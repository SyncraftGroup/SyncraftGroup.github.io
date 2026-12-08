<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'
import { withBase } from 'vitepress'

interface Line {
  text: string
  tone?: 'ok' | 'info' | 'log'
}

interface Scene {
  label: string
  command: string
  output: Line[]
}

/**
 * Real sessions captured from `~/Services/TestServer` against a live daemon.
 * Keep values realistic: they are shown verbatim so the demo mirrors the CLI.
 */
const scenes: Scene[] = [
  {
    label: '启动服务器',
    command: 'syncraft server run test --detach',
    output: [{ text: '[ OK ] 服务器状态：运行中 (39952)。', tone: 'ok' }],
  },
  {
    label: '查看日志',
    command: 'syncraft server logs test --lines 3',
    output: [
      {
        text: '[23:45:05] [Server thread/INFO]: Starting minecraft server version 1.21.1',
        tone: 'log',
      },
      {
        text: '[23:45:06] [Server thread/INFO]: Done (0.714s)! For help, type "help"',
        tone: 'log',
      },
      {
        text: '[23:45:06] [Server thread/INFO]: There are 0 of a max of 20 players online:',
        tone: 'log',
      },
    ],
  },
  {
    label: '停止服务器',
    command: 'syncraft server stop test',
    output: [{ text: '[INFO] 服务器状态：已停止。', tone: 'info' }],
  },
  {
    label: '重建清单',
    command: 'syncraft daemon rebuild test',
    output: [{ text: "[ OK ] 已重新生成服务器 'test' 的 manifest。", tone: 'ok' }],
  },
]

const typed = ref('')
const lines = ref<Line[]>([])
const label = ref(scenes[0].label)

let cancelled = false
const timers = new Set<number>()

function wait(ms: number): Promise<void> {
  return new Promise((resolve) => {
    const id = window.setTimeout(() => {
      timers.delete(id)
      resolve()
    }, ms)
    timers.add(id)
  })
}

async function play(): Promise<void> {
  const reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (reduce) {
    const scene = scenes[0]
    typed.value = scene.command
    lines.value = scene.output
    label.value = scene.label
    return
  }

  while (!cancelled) {
    for (const scene of scenes) {
      if (cancelled) return
      label.value = scene.label
      typed.value = ''
      lines.value = []
      await wait(450)

      for (const ch of Array.from(scene.command)) {
        if (cancelled) return
        typed.value += ch
        await wait(22 + Math.random() * 46)
      }

      await wait(320)

      for (const line of scene.output) {
        if (cancelled) return
        lines.value = [...lines.value, line]
        await wait(90)
      }

      await wait(1700)
      lines.value = []
      typed.value = ''
      await wait(260)
    }
  }
}

onMounted(() => {
  void play()
})

onUnmounted(() => {
  cancelled = true
  for (const id of timers) window.clearTimeout(id)
  timers.clear()
})
</script>

<template>
  <div class="sr-shell">
    <section class="sr-term" aria-label="syncraft 命令行演示（基于真实输出）">
      <div class="sr-term-bar">
        <span class="sr-dot sr-dot-r" aria-hidden="true"></span>
        <span class="sr-dot sr-dot-y" aria-hidden="true"></span>
        <span class="sr-dot sr-dot-g" aria-hidden="true"></span>
        <span class="sr-term-title">syncraft - {{ label }}</span>
      </div>
      <div class="sr-term-body">
        <div class="sr-line">
          <span class="sr-prompt" aria-hidden="true">$</span><span class="sr-cmd">{{ typed }}</span><span
            class="sr-cursor"
            aria-hidden="true"
          ></span>
        </div>
        <div
          v-for="(line, index) in lines"
          :key="label + index"
          class="sr-line sr-out"
          :class="line.tone ? 'sr-' + line.tone : ''"
        >{{ line.text }}</div>
      </div>
    </section>

    <section class="sr-section">
      <p class="sr-kicker">FEATURES</p>
      <h2 class="sr-heading">一台服务器，一个启动器</h2>
      <p class="sr-lead">从同步、账号到进程，Syncraft 把服务器管理需要的一切收进一个小小的二进制。</p>

      <div class="sr-grid">
        <a class="sr-card" :href="withBase('/features/file-sync.html')">
          <span class="sr-num">01</span>
          <h3>文件同步</h3>
          <p>增量同步与模组智能过滤，客户端永远受服务端约束。</p>
        </a>
        <a class="sr-card" :href="withBase('/features/account.html')">
          <span class="sr-num">02</span>
          <h3>账号管理</h3>
          <p>内置 Yggdrasil：邮箱注册、皮肤上传、账号安全一站式解决。</p>
        </a>
        <a class="sr-card" :href="withBase('/features/process.html')">
          <span class="sr-num">03</span>
          <h3>服务端进程</h3>
          <p>常驻 daemon 托管 Minecraft，自动重启、就绪检测与优雅启停。</p>
        </a>
        <a class="sr-card" :href="withBase('/features/minecraft-gateway.html')">
          <span class="sr-num">04</span>
          <h3>单端口网关</h3>
          <p>同一个端口同时承载 HTTP 与游戏流量，内网穿透尤其省心。</p>
        </a>
        <a class="sr-card" :href="withBase('/features/scripts.html')">
          <span class="sr-num">05</span>
          <h3>指令脚本</h3>
          <p>用 <code>.mcfunction</code> 或 <code>.py</code> 在服务器里批量、智能地执行命令。</p>
        </a>
        <a class="sr-card" :href="withBase('/features/theme.html')">
          <span class="sr-num">06</span>
          <h3>客户端主题</h3>
          <p>服务端下发主题包，客户端主页由你我赋予生命。</p>
        </a>
      </div>
    </section>

    <section class="sr-section sr-principles">
      <div class="sr-principle">
        <span class="sr-principle-key">一份心愿</span>
        <p>愿世上再没有腐竹为了重复的成员问题奔波劳累。</p>
      </div>
      <div class="sr-principle">
        <span class="sr-principle-key">一点创想</span>
        <p>走出新路，不随潮流，冷淡又体贴。</p>
      </div>
      <div class="sr-principle">
        <span class="sr-principle-key">一个二进制</span>
        <p>一切的一切，凝聚成一个小小工具，一触即至。</p>
      </div>
    </section>

    <section class="sr-cta">
      <p class="sr-cta-title">看看它能不能帮上你的忙！</p>
      <p class="sr-cta-sub">良好的文档是 Syncraft 温柔的双臂</p>
      <div class="sr-cta-actions">
        <a class="sr-btn sr-btn-primary" :href="withBase('/quick-start/installation.html')">
          开始安装 <span aria-hidden="true">→</span>
        </a>
        <a class="sr-btn sr-btn-ghost" :href="withBase('/intro/overview.html')">先看看全貌</a>
      </div>
    </section>
  </div>
</template>

<style scoped>
.sr-shell {
  --sr-accent: var(--vp-c-brand-1);
  --sr-accent-soft: var(--vp-c-brand-soft);
  --sr-mono: ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace;
  max-width: 1152px;
  margin: 0 auto;
  padding: 8px 0 24px;
}

/* ── 终端卡片 ─────────────────────────────── */
.sr-term {
  max-width: 760px;
  margin: 0 auto 64px;
  border: 1px solid var(--vp-c-divider);
  border-radius: 12px;
  background: var(--vp-code-block-bg);
  overflow: hidden;
  box-shadow: 0 24px 60px -40px rgba(0, 0, 0, 0.6);
}

.sr-term-bar {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 14px;
  border-bottom: 1px solid var(--vp-c-divider);
  background: var(--vp-c-bg-soft);
}

.sr-dot {
  width: 11px;
  height: 11px;
  border-radius: 50%;
  display: inline-block;
}

.sr-dot-r { background: #ff5f57; }
.sr-dot-y { background: #febc2e; }
.sr-dot-g { background: #28c840; }

.sr-term-title {
  margin-left: 6px;
  font-family: var(--sr-mono);
  font-size: 12px;
  letter-spacing: 0.04em;
  color: var(--vp-c-text-3);
}

.sr-term-body {
  padding: 18px 20px;
  min-height: 168px;
  font-family: var(--sr-mono);
  font-size: 13.5px;
  line-height: 2;
  overflow-x: auto;
}

.sr-line {
  white-space: pre-wrap;
  word-break: break-word;
  color: var(--vp-c-text-1);
}

.sr-prompt {
  margin-right: 8px;
  color: var(--sr-accent);
  user-select: none;
}

.sr-cmd {
  color: var(--vp-c-text-1);
}

.sr-ok { color: var(--sr-accent); }
.sr-info { color: var(--vp-c-text-2); }
.sr-log { color: var(--vp-c-text-2); }

.sr-cursor {
  display: inline-block;
  width: 8px;
  height: 1em;
  margin-left: 4px;
  vertical-align: -2px;
  background: var(--sr-accent);
  animation: sr-blink 1.1s steps(1) infinite;
}

.sr-out {
  animation: sr-pop 0.24s ease both;
}

@keyframes sr-blink {
  50% { opacity: 0; }
}

@keyframes sr-pop {
  from { opacity: 0; transform: translateY(3px); }
  to { opacity: 1; transform: none; }
}

/* ── 分节标题 ─────────────────────────────── */
.sr-section {
  max-width: 1080px;
  margin: 0 auto;
}

.sr-kicker {
  margin: 0 0 8px;
  font-family: var(--sr-mono);
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.18em;
  color: var(--sr-accent);
}

.sr-shell h2.sr-heading {
  margin: 0 0 10px;
  padding-top: 0;
  border-top: 0;
  font-size: clamp(24px, 4vw, 34px);
  letter-spacing: -0.02em;
}

.sr-lead {
  max-width: 640px;
  margin: 0 0 8px;
  color: var(--vp-c-text-2);
  line-height: 1.7;
}

/* ── 功能卡片 ─────────────────────────────── */
.sr-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 14px;
  margin-top: 26px;
}

.sr-shell a.sr-card {
  position: relative;
  display: block;
  padding: 20px;
  border: 1px solid var(--vp-c-divider);
  border-radius: 12px;
  background: var(--vp-c-bg-soft);
  color: inherit;
  text-decoration: none;
  transition: transform 0.18s ease, border-color 0.18s ease, box-shadow 0.18s ease;
}

.sr-shell a.sr-card:hover {
  transform: translateY(-3px);
  border-color: var(--sr-accent);
  box-shadow: 0 18px 40px -28px var(--sr-accent);
}

.sr-card h3 {
  margin: 10px 0 6px;
  font-size: 16px;
  color: var(--vp-c-text-1);
}

.sr-card p {
  margin: 0;
  font-size: 13.5px;
  line-height: 1.65;
  color: var(--vp-c-text-2);
}

.sr-card code {
  font-size: 0.92em;
}

.sr-num {
  font-family: var(--sr-mono);
  font-size: 12px;
  letter-spacing: 0.08em;
  color: var(--sr-accent);
}

/* ── 理念条 ───────────────────────────────── */
.sr-principles {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 14px;
  margin-top: 48px;
}

.sr-principle {
  padding: 4px 0 4px 16px;
  border-left: 2px solid var(--sr-accent);
}

.sr-principle-key {
  display: block;
  margin-bottom: 4px;
  font-family: var(--sr-mono);
  font-size: 14px;
  font-weight: 600;
  color: var(--vp-c-text-1);
}

.sr-principle p {
  margin: 0;
  font-size: 13.5px;
  line-height: 1.6;
  color: var(--vp-c-text-2);
}

/* ── 结尾 CTA ─────────────────────────────── */
.sr-cta {
  max-width: 1080px;
  margin: 56px auto 0;
  padding: 40px 24px;
  text-align: center;
  border: 1px dashed var(--vp-c-divider);
  border-radius: 16px;
  background: var(--vp-c-bg-soft);
}

.sr-cta-title {
  margin: 0 0 6px;
  font-size: clamp(20px, 3vw, 26px);
  font-weight: 700;
  letter-spacing: -0.01em;
  color: var(--vp-c-text-1);
}

.sr-cta-sub {
  margin: 0 0 22px;
  font-size: 14px;
  color: var(--vp-c-text-2);
}

.sr-cta-actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 12px;
}

.sr-shell a.sr-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 10px 20px;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  text-decoration: none;
  transition: transform 0.15s ease, background-color 0.15s ease, border-color 0.15s ease;
}

.sr-shell a.sr-btn:hover {
  transform: translateY(-1px);
}

.sr-shell a.sr-btn-primary {
  background: var(--vp-c-brand-1);
  color: #fff;
  border: 1px solid var(--vp-c-brand-1);
}

.sr-shell a.sr-btn-primary:hover {
  background: var(--vp-c-brand-2);
  border-color: var(--vp-c-brand-2);
}

.sr-shell a.sr-btn-ghost {
  color: var(--vp-c-text-1);
  border: 1px solid var(--vp-c-divider);
  background: transparent;
}

.sr-shell a.sr-btn-ghost:hover {
  border-color: var(--sr-accent);
  color: var(--sr-accent);
}

/* ── 响应式与降级 ─────────────────────────── */
@media (max-width: 860px) {
  .sr-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .sr-principles { grid-template-columns: 1fr; }
}

@media (max-width: 560px) {
  .sr-term-body { font-size: 12.5px; }
  .sr-grid { grid-template-columns: 1fr; }
}

@media (prefers-reduced-motion: reduce) {
  .sr-cursor { animation: none; }
  .sr-out { animation: none; }
  .sr-shell a.sr-card,
  .sr-shell a.sr-btn { transition: none; }
  .sr-shell a.sr-card:hover,
  .sr-shell a.sr-btn:hover { transform: none; }
}
</style>
