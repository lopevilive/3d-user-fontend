<template>
  <div class="view-tts">
    <div class="tts-card">
      <div class="tts-header">
        <div class="tts-title">
          日语文字转语音
          <span class="tts-tag">TTS</span>
        </div>
        <div class="tts-desc">输入日语文字，点击「生成语音」，接口直接返回 base64 音频（不存 COS）</div>
      </div>

      <div class="tts-input-wrap" @keydown="handleKeydown">
        <a-textarea
          v-model="text"
          class="tts-textarea"
          placeholder="请输入要转换的日语文字，例如：こんにちは、世界！"
          :auto-size="{ minRows: 6, maxRows: 14 }"
          :max-length="2000"
          show-word-limit
          allow-clear
        />
      </div>

      <div class="tts-actions">
        <a-button type="primary" size="large" :loading="loading" @click="generateHandle">
          {{ loading ? '合成中...' : '生成语音' }}
        </a-button>
        <span class="tts-tip">快捷键：Ctrl / ⌘ + Enter</span>
      </div>

      <div class="tts-result" v-if="audioUrl">
        <div class="result-title">合成结果</div>

        <audio ref="audioRef" class="tts-audio" controls :src="audioUrl"></audio>

        <div class="result-meta">
          <span>字符数：{{ charCount }}</span>
          <span>音频大小：约 {{ audioSizeText }}</span>
        </div>

        <div class="result-actions">
          <a-button type="primary" @click="downloadHandle">下载 MP3</a-button>
          <a-button @click="copyBase64Handle">复制 Base64</a-button>
          <a-button :disabled="loading" @click="generateHandle">重新生成</a-button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, nextTick, onMounted, onBeforeUnmount } from 'vue'
import { Message } from '@arco-design/web-vue'
import { Textarea as ATextarea, Button as AButton } from '@arco-design/web-vue'
import '@arco-design/web-vue/dist/arco.css'
import { ttsJapaneseByTRTC } from '@/http'
import { copyStr } from '@/util'

const text = ref('')
const loading = ref(false)
const audioBase64 = ref('')
const audioUrl = ref('')
const audioFileName = ref('')
const audioRef = ref()

const charCount = computed(() => text.value.trim().length)

// 去掉可能存在的 data:audio/...;base64, 前缀，拿纯 base64
const rawBase64 = computed(() => audioBase64.value.replace(/^data:.*?;base64,/, ''))

const audioSizeText = computed(() => {
  if (!rawBase64.value) return '0 KB'
  const bytes = Math.floor((rawBase64.value.length * 3) / 4)
  return `${(bytes / 1024).toFixed(1)} KB`
})

// 兼容后端返回结构：data 可能直接是 base64 字符串，也可能是对象（不同字段名）
const extractAudio = (data) => {
  if (!data) return ''
  if (typeof data === 'string') return data
  const keys = ['audio', 'audioBase64', 'base64', 'audioData', 'data', 'result', 'file']
  for (const key of keys) {
    const val = data[key]
    if (typeof val === 'string' && val) return val
  }
  return ''
}

const toAudioSrc = (base64) => {
  if (!base64) return ''
  if (/^data:/.test(base64)) return base64
  return `data:audio/mpeg;base64,${base64}`
}

// 取后端返回的文件名（用于下载时的 link.download）
const extractFileName = (res) => {
  const candidates = [
    res?.data?.fileName,
    res?.data?.filename,
    res?.data?.data?.fileName,
    res?.fileName
  ]
  for (const name of candidates) {
    if (typeof name === 'string' && name) return name
  }
  return ''
}

const getDownloadName = () => {
  const name = audioFileName.value
  if (!name) return `tts_${Date.now()}.mp3`
  // 后端文件名没有后缀时补上 .mp3
  return /\.\w+$/.test(name) ? name : `${name}.mp3`
}

const generateHandle = async () => {
  const content = text.value.trim()
  if (!content) {
    Message.warning('请输入要转换的文字')
    return
  }
  if (loading.value) return

  loading.value = true
  audioBase64.value = ''
  audioUrl.value = ''
  audioFileName.value = ''

  try {
    const res = await ttsJapaneseByTRTC({ text: content })
    const base64 = extractAudio(res?.data)
    if (!base64) throw new Error(res?.msg || '接口未返回音频数据')
    audioBase64.value = base64
    audioUrl.value = toAudioSrc(base64)
    audioFileName.value = extractFileName(res)
    await nextTick()
    // 尝试自动播放（失败则用户可手动点击播放器）
    // const playPromise = audioRef.value?.play?.()
    // if (playPromise?.catch) playPromise.catch(() => {})
    Message.success('语音合成成功')
  } catch (e) {
    console.error(e)
    Message.error(e?.msg || e?.message || '语音合成失败')
  } finally {
    loading.value = false
  }
}

const downloadHandle = () => {
  const base64 = rawBase64.value
  if (!base64) return
  try {
    const binary = atob(base64)
    const len = binary.length
    const bytes = new Uint8Array(len)
    for (let i = 0; i < len; i++) bytes[i] = binary.charCodeAt(i)
    const blob = new Blob([bytes], { type: 'audio/mpeg' })
    const url = URL.createObjectURL(blob)
    const link = document.createElement('a')
    link.href = url
    link.download = getDownloadName()
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)
    URL.revokeObjectURL(url)
  } catch (e) {
    console.error(e)
    Message.error('下载失败，音频数据异常')
  }
}

const copyBase64Handle = () => {
  if (!rawBase64.value) return
  copyStr(rawBase64.value)
}

const handleKeydown = (e) => {
  if ((e.ctrlKey || e.metaKey) && e.key === 'Enter') {
    e.preventDefault()
    generateHandle()
  }
}

onMounted(() => {
  document.title = '日语文字转语音'
})

onBeforeUnmount(() => {
  document.title = '小果图册'
})
</script>

<style lang="scss" scoped>
.view-tts {
  min-height: 100vh;
  padding: 48px 24px;
  box-sizing: border-box;
  background: linear-gradient(180deg, #eef3ff 0%, #f7f8fa 300px, #f7f8fa 100%);
  display: flex;
  justify-content: center;
  align-items: flex-start;

  .tts-card {
    width: 100%;
    max-width: 880px;
    padding: 32px 36px 28px;
    box-sizing: border-box;
    background: #ffffff;
    border-radius: 16px;
    box-shadow: 0 8px 30px rgba(29, 39, 69, 0.08);
  }

  .tts-header {
    .tts-title {
      display: flex;
      align-items: center;
      font-size: 22px;
      font-weight: 600;
      color: #1d2129;
    }

    .tts-tag {
      margin-left: 10px;
      padding: 1px 8px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 600;
      color: #2f5fe0;
      background: rgba(47, 95, 224, 0.1);
    }

    .tts-desc {
      margin-top: 8px;
      font-size: 13px;
      line-height: 1.6;
      color: #86909c;
    }
  }

  .tts-input-wrap {
    margin-top: 24px;

    .tts-textarea {
      border-radius: 10px;
      font-size: 15px;
      line-height: 1.7;
    }
  }

  .tts-actions {
    margin-top: 20px;
    display: flex;
    align-items: center;

    .tts-tip {
      margin-left: 14px;
      font-size: 12px;
      color: #86909c;
    }
  }

  .tts-result {
    margin-top: 28px;
    padding: 20px 22px;
    border-radius: 12px;
    background: #f7f9fc;

    .result-title {
      font-size: 15px;
      font-weight: 600;
      color: #1d2129;
    }

    .tts-audio {
      display: block;
      width: 100%;
      margin-top: 12px;
    }

    .result-meta {
      margin-top: 10px;
      display: flex;
      gap: 20px;
      font-size: 12px;
      color: #86909c;
    }

    .result-actions {
      margin-top: 16px;
      display: flex;
      gap: 12px;
    }
  }
}
</style>
