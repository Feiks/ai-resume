<template>
  <div class="container">
    <h1 class="title">AI Resume Parser</h1>

    <!-- Форма -->
    <form @submit.prevent="uploadResume" class="upload-form">
      <input type="file" @change="onFileChange" />
      <button type="submit" :disabled="loading">
        <span v-if="loading">⏳ Загрузка...</span>
        <span v-else>Загрузить и проанализировать</span>
      </button>
    </form>

    <!-- Возможности бота -->
    <div class="card">
      <h2>Что умеет бот?</h2>
      <ul class="features">
        <li>📄 Извлекает имя, контакты и LinkedIn из резюме</li>
        <li>🛠 Анализирует навыки и превращает их в удобные чипсы</li>
        <li>❓ Автоматически формирует screening questions</li>
        <li>📊 В будущем: вычисление Match% (совпадение с вакансией)</li>
      </ul>
    </div>

    <!-- Результат -->
    <div v-if="result" class="results">

      <!-- Карточка профиля -->
      <div class="card">
        <h2 class="name">{{ result.name }}</h2>
        <p><strong>Email:</strong> {{ result.contacts?.email }}</p>
        <p><strong>Телефон:</strong> {{ result.contacts?.phone }}</p>
        <p>
          <strong>LinkedIn:</strong>
          <a :href="result.contacts?.linkedin" target="_blank">
            {{ result.contacts?.linkedin }}
          </a>
        </p>
      </div>

      <!-- Навыки -->
      <div class="card">
        <h3>Навыки</h3>
        <div class="chips">
          <span v-for="s in result.skills" :key="s" class="chip">{{ s }}</span>
        </div>
      </div>

      <!-- Вопросы -->
      <div class="card">
        <h3>Screening Questions</h3>
        <ol>
          <li v-for="(q, i) in result.screeningQuestions" :key="i">{{ q }}</li>
        </ol>
      </div>

      <!-- Match % -->
      <div class="card">
        <h3>Match%:</h3>
        <div v-if="result.matchPercent && result.matchPercent > 0">
          <p>{{ result.matchPercent }}%</p>
          <div class="progress-bar">
            <div class="progress" :style="{ width: result.matchPercent + '%' }"></div>
          </div>
        </div>
        <div v-else>
          <p>⚠️ Пока недоступно (функция в разработке)</p>
          <div class="progress-bar disabled"></div>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref } from "vue"
import axios from "axios"

const file = ref(null)
const result = ref(null)
const loading = ref(false)

function onFileChange(e) {
  file.value = e.target.files[0]
}

async function uploadResume() {
  if (!file.value) return
  loading.value = true
  try {
    const formData = new FormData()
    formData.append("file", file.value)
    const res = await axios.post("/api/resume/parse", formData, {
      headers: { "Content-Type": "multipart/form-data" },
    })
    result.value = res.data.data
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.container {
  max-width: 800px;
  margin: 40px auto;
  padding: 20px;
  font-family: Arial, sans-serif;
  color: #1f2937;
}

.title {
  text-align: center;
  margin-bottom: 20px;
  color: #2c3e50;
}

.upload-form {
  display: flex;
  gap: 12px;
  justify-content: center;
  margin-bottom: 30px;
}

.upload-form input {
  padding: 6px;
}

.upload-form button {
  background: #2563eb;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
}

.upload-form button:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}

.results {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.card {
  background: #f9fafb;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  padding: 20px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.05);
}

.features {
  list-style: none;
  padding: 0;
}

.features li {
  margin: 8px 0;
  font-size: 15px;
}

.name {
  margin-top: 0;
  margin-bottom: 10px;
  color: #111827;
}

.chips {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.chip {
  background: #e0f2fe;
  color: #0369a1;
  padding: 6px 12px;
  border-radius: 9999px;
  font-size: 14px;
  font-weight: 500;
}

ol {
  padding-left: 20px;
}

.progress-bar {
  width: 100%;
  background: #e5e7eb;
  border-radius: 6px;
  height: 12px;
  overflow: hidden;
  margin-top: 8px;
}

.progress {
  background: #2563eb;
  height: 100%;
  transition: width 0.3s ease;
}

.progress-bar.disabled {
  background: #d1d5db;
}
</style>
