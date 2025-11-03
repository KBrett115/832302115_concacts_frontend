<script setup>
import { ref, onMounted } from 'vue'

// 待办事项列表
const contracts = ref([])
const newContract = ref('')

// 从localStorage加载待办事项（模拟从数据库加载）
onMounted(() => {
  const savedContracts = localStorage.getItem('contracts')
  if (savedContracts) {
    contracts.value = JSON.parse(savedContracts)
  }
})

// 添加新的待办事项
const addContract = () => {
  if (newContract.value.trim()) {
    const contract = {
      id: Date.now(),
      content: newContract.value.trim(),
      createdAt: new Date().toLocaleString()
    }
    
    contracts.value.push(contract)
    newContract.value = ''
    saveContracts()
  }
}

// 删除待办事项
const deleteContract = (id) => {
  contracts.value = contracts.value.filter(contract => contract.id !== id)
  saveContracts()
}

// 保存待办事项到localStorage（模拟保存到数据库）
const saveContracts = () => {
  localStorage.setItem('contracts', JSON.stringify(contracts.value))
}
</script>

<template>
  <div class="contract-list-container">
    <header class="contract-header">
      <h1 class="contract-title">Contract List</h1>
    </header>
    
    <main class="contract-main">
      <div class="contract-input-wrapper">
        <input
          v-model="newContract"
          @keyup.enter="addContract"
          type="text"
          placeholder="Add a new contract..."
          class="contract-input"
        />
        <button @click="addContract" class="contract-add-btn">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 5v14M5 12h14"/>
          </svg>
        </button>
      </div>
      
      <div v-if="contracts.length === 0" class="contract-empty">
        <svg width="64" height="64" viewBox="0 0 24 24" fill="none" stroke="currentColor" class="empty-icon">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"/>
        </svg>
        <p>No contracts yet. Add a new one above!</p>
      </div>
      
      <ul class="contract-list" v-else>
        <li v-for="contract in contracts" :key="contract.id" class="contract-item">
          <div class="contract-content">
            <span class="contract-text">{{ contract.content }}</span>
            <span class="contract-time">{{ contract.createdAt }}</span>
          </div>
          <button @click="deleteContract(contract.id)" class="contract-delete-btn">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/>
            </svg>
          </button>
        </li>
      </ul>
    </main>
  </div>
</template>

<style scoped>
.contract-list-container {
  width: 100%;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--color-background);
}

.contract-header {
  padding: 2rem 1rem;
  text-align: center;
  background: linear-gradient(135deg, hsl(160, 100%, 37%, 0.1), hsl(210, 100%, 40%, 0.1));
  border-bottom: 1px solid var(--color-border);
}

.contract-title {
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--color-heading);
  margin: 0;
  background: linear-gradient(90deg, hsla(160, 100%, 37%, 1), hsla(210, 100%, 40%, 1));
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.contract-main {
  flex: 1;
  padding: 2rem 1rem;
  max-width: 800px;
  width: 100%;
  margin: 0 auto;
}

.contract-input-wrapper {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 2rem;
}

.contract-input {
  flex: 1;
  padding: 1rem 1.5rem;
  font-size: 1.1rem;
  border: 2px solid var(--color-border);
  border-radius: 9999px;
  background: var(--color-background-soft);
  color: var(--color-text);
  transition: all 0.3s ease;
}

.contract-input:focus {
  outline: none;
  border-color: hsla(160, 100%, 37%, 1);
  box-shadow: 0 0 0 3px hsla(160, 100%, 37%, 0.1);
}

.contract-add-btn {
  padding: 1rem;
  background: linear-gradient(135deg, hsla(160, 100%, 37%, 1), hsla(210, 100%, 40%, 1));
  color: white;
  border: none;
  border-radius: 9999px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  min-width: 52px;
  height: 52px;
}

.contract-add-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.contract-add-btn:active {
  transform: translateY(0);
}

.contract-empty {
  text-align: center;
  padding: 4rem 1rem;
  color: var(--color-text);
}

.empty-icon {
  opacity: 0.2;
  margin-bottom: 1rem;
}

.contract-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.contract-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem;
  background: var(--color-background-soft);
  border: 1px solid var(--color-border);
  border-radius: 12px;
  transition: all 0.3s ease;
}

.contract-item:hover {
  border-color: var(--color-border-hover);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  transform: translateY(-1px);
}

.contract-content {
  flex: 1;
}

.contract-text {
  font-size: 1.1rem;
  color: var(--color-text);
  display: block;
  margin-bottom: 0.5rem;
}

.contract-time {
  font-size: 0.875rem;
  color: var(--color-text);
  opacity: 0.6;
}

.contract-delete-btn {
  padding: 0.5rem;
  background: none;
  border: none;
  color: var(--color-text);
  cursor: pointer;
  border-radius: 8px;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.contract-delete-btn:hover {
  background: var(--color-border);
  color: hsl(0, 100%, 60%);
}

/* 响应式设计 */
@media (max-width: 768px) {
  .contract-title {
    font-size: 2rem;
  }
  
  .contract-main {
    padding: 1rem;
  }
  
  .contract-input-wrapper {
    flex-direction: column;
  }
  
  .contract-add-btn {
    width: 100%;
    height: auto;
    padding: 1rem;
  }
  
  .contract-item {
    padding: 1rem;
  }
}

@media (prefers-color-scheme: dark) {
  .contract-header {
    background: linear-gradient(135deg, hsl(160, 100%, 37%, 0.05), hsl(210, 100%, 40%, 0.05));
  }
  
  .contract-add-btn:hover {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
  }
  
  .contract-item:hover {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  }
}
</style>