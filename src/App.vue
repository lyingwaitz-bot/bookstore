<template>
  <div class="home">
    <h1>書語者書店</h1>
    <div class="subtitle">在字裡行間，遇見你自己</div>

  <!-- 今日推薦書單 -->
    <div class="daily-picks">
      <h2>📖 今日推薦書單</h2>
      <ul>
        <li>《房思琪的初戀樂園》— 為那些想看見真相的人</li>
        <li>《百年孤寂》— 給正在穿越混亂的靈魂</li>
        <li>《沉默的大多數》— 給想說話卻說不出口的人</li>
      </ul>
    </div>

    <!-- 心情選單 -->
    <select v-model="selectedMood" @change="recommendByMood">
      <option disabled value="">請選擇你的今日心情</option>
      <option>我想被擁抱</option>
      <option>我有點孤單</option>
      <option>我想逃離現實</option>
      <option>我需要勇氣</option>
      <option>我想找回自己</option>
    </select>

    <!-- 心情推薦 -->
    <div class="recommendation" v-if="moodRecommendation">
      {{ moodRecommendation }}
    </div>

    <!-- 書語者詩籤 -->
    <button @click="pickBook">讓書語者幫我選書</button>
    <div class="recommendation" v-if="recommendation">
      {{ recommendation }}
    </div>

    <!-- 書籍分類 -->
    <div class="categories">
      <button @click="showCategory('healing')">療癒系</button>
      <button @click="showCategory('night')">夜讀系</button>
      <button @click="showCategory('explore')">探索系</button>
    </div>

    <!-- 分類書單 -->
    <div class="category-list" v-if="selectedCategory">
      <h2>{{ categoryTitle }}</h2>
      <ul>
        <li v-for="book in categoryBooks" :key="book">{{ book }}</li>
      </ul>
    </div>
  </div>

  <!-- 品牌簡介 -->
<section class="about">
  <h2>關於我們</h2>
  <p>書語者書店是一個結合文字、情緒與靈魂的詩意空間。我們不只是販售書籍，而是透過閱讀、音樂、電影與展覽，陪伴你在日常中找回內在的節奏與感受。</p >

  <h3>🌿 網站服務</h3>
  <ul>
    <li><strong>書籍推薦：</strong>依據你的每日心情，推薦最貼近你當下狀態的書單。</li>
    <li><strong>音樂選集：</strong>搭配書單與心情，提供精選音樂播放清單。</li>
    <li><strong>電影與展覽：</strong>推薦與書籍主題呼應的延伸內容。</li>
    <li><strong>訂閱與提醒：</strong>每日詩句與靈感，準時抵達。</li>
  </ul>

  <h3>🧑‍💻 我們是誰</h3>
  <p>我們是一群將技術與詩意交織的創作者，喜歡在 Vue 元件與 HTML 結構中尋找情感的節奏，將每一段程式碼視為一首詩的骨架。</p >

  <h3>🏢 品牌願景</h3>
  <p>書語者書店不僅是創作實驗場，也是一個具備擴展潛力的品牌原型。我們希望讓每個人都能在數位世界中，找到屬於自己的文字棲息地。</p >

  <p class="quote">「書語者書店，是一場關於感受的練習。在這裡，每一頁都是你與自己相遇的入口。」</p >
</section>
</template>

<script setup>
import { ref, computed } from 'vue'

// 書語者詩籤
const messages = [
  '今晚，讓《小王子》陪你走進星星的靜默。',
  '《解憂雜貨店》正在等你翻開第一頁。',
  '也許你需要一本《被討厭的勇氣》，來擁抱真實的自己。',
  '《深夜加油站遇見蘇格拉底》會在你最需要的時候出現。',
  '書語者低語：讀《人間失格》，你會更懂孤獨與溫柔。'
]
const recommendation = ref('')
function pickBook() {
  const index = Math.floor(Math.random() * messages.length)
  recommendation.value = messages[index]
}

// 心情推薦
const selectedMood = ref('')
const moodRecommendation = ref('')
const moodMap = {
  '我想被擁抱': '《解憂雜貨店》會靜靜坐在你身邊，聽你說完所有的話。',
  '我有點孤單': '《人間失格》會陪你走進孤獨的深處，然後輕輕牽你出來。',
  '我想逃離現實': '《挪威的森林》像一場迷霧，讓你在文字裡暫時失重。',
  '我需要勇氣': '《被討厭的勇氣》會告訴你：做你自己，是最溫柔的革命。',
  '我想找回自己': '《小王子》會帶你回到那個還相信星星的你。'
}
function recommendByMood() {
  moodRecommendation.value = moodMap[selectedMood.value] || ''
}

// 分類書單
const selectedCategory = ref('')
const categoryBooks = ref([])

const categoryMap = {
  'healing': {
    title: '🌿 療癒系書單',
    books: ['《解憂雜貨店》', '《被討厭的勇氣》', '《慢》']
  },
  'night': {
    title: '🌙 夜讀系書單',
    books: ['《挪威的森林》', '《深夜加油站遇見蘇格拉底》', '《午夜圖書館》']
  },
  'explore': {
    title: '🌌 探索系書單',
    books: ['《人類大歷史》', '《未來簡史》', '《異數》']
  }
}

const categoryTitle = computed(() => categoryMap[selectedCategory.value]?.title || '')
function showCategory(type) {
  selectedCategory.value = type
  categoryBooks.value = categoryMap[type]?.books || []
}
</script>

<style>
:root {
  --primary-color: #3c3f58;
  --accent-color: #2c3e50;
  --background-color: #f9f5f0;
  --text-color: #2e2e2e;
}

body {
  margin: 0;
  background: var(--background-color);
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Noto Sans', 'Helvetica Neue', Arial, sans-serif;
  color: var(--text-color);
}

.home {
  padding: 80px 20px;
  max-width: 1000px;
  margin: auto;
  text-align: center;
}

h1 {
  font-size: 48px;
  font-weight: bold;
  color: var(--primary-color);
  margin-bottom: 10px;
}

.subtitle {
  font-size: 20px;
  color: var(--accent-color);
  margin-bottom: 40px;
  line-height: 1.6;
  animation: fadeIn 2s ease-in-out;
}

select {
  padding: 10px 16px;
  font-size: 16px;
  border: 2px solid var(--accent-color);
  border-radius: 8px;
  background-color: white;
  color: var(--accent-color);
  margin-top: 40px;
  cursor: pointer;
  width: 100%;
  max-width: 400px;
}

button {
  background-color: white;
  color: white;
  border: 2px solid var(--accent-color);
  border-radius: 6px;
  padding: 12px 24px;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-shadow: 0 0 2px var(--accent-color);
  margin-top: 20px;
  width: 100%;
  max-width: 400px;
}

button:hover {
  background-color: var(--accent-color);
  color: white;
  text-shadow: none;
}

.categories {
  margin-top: 40px;
  display: flex;
  justify-content: center;
  gap: 20px;
  flex-wrap: wrap;
}

.categories button {
  background-color: white;
  color: white;
  border: 2px solid var(--accent-color);
  padding: 10px 20px;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-shadow: 0 0 2px var(--accent-color);
}

.categories button:hover {
  background-color: var(--accent-color);
  color: white;
  text-shadow: none;
}

.recommendation {
  margin-top: 30px;
  font-size: 18px;
  color: var(--accent-color);
  background-color: #ffffffcc;
  border: 2px dashed var(--accent-color);
  padding: 24px;
  border-radius: 12px;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
  animation: fadeIn 0.8s ease-in-out;
  line-height: 1.6;
}

.category-list {
  margin-top: 40px;
  text-align: left;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.category-list h2 {
  color: var(--accent-color);
  margin-bottom: 16px;
}

.category-list ul {
  list-style: none;
  padding: 0;
}

.category-list li {
  font-size: 16px;
  margin-bottom: 12px;
  color: var(--text-color);
}

.daily-picks {
  margin-top: 60px;
  text-align: left;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.daily-picks h2 {
  color: var(--primary-color);
  margin-bottom: 16px;
}

.daily-picks ul {
  list-style: none;
  padding: 0;
}

.daily-picks li {
  margin-bottom: 12px;
  font-size: 16px;
  color: var(--text-color);
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

.about {
  margin-top: 80px;
  padding: 40px 20px;
  background-color: #fffdf9;
  border-top: 1px solid #e0dcd2;
  font-family: 'Zhi Mang Xing', cursive;
  line-height: 1.8;
  color: var(--text-color);
  text-align: left;
  max-width: 800px;
  margin-left: auto;
  margin-right: auto;
}

.about h2, .about h3 {
  color: var(--primary-color);
  margin-top: 24px;
}

.about ul {
  padding-left: 20px;
  list-style: disc;
}

.about li {
  margin-bottom: 12px;
}

.about .quote {
  margin-top: 40px;
  font-style: italic;
  color: var(--accent-color);
  border-left: 4px solid var(--accent-color);
  padding-left: 16px;
}
</style>