<template>
  <div>  
    <h1>列表管理</h1>
  </div>
  <div class="app-container">
    
    <!-- 添加项目区域 -->
    <div class="add-section">
      <input
        type="text"
        v-model="newItemText"
        placeholder="请输入内容..."
        @keyup.enter="addItem"
        class="add-input"
      >
      <button 
        @click="addItem" 
        :disabled="!newItemText.trim()"
        class="add-button"
      >
        添加
      </button>
    </div>
    
    <!-- 列表展示区域 -->
    <div class="list-section">
      <!-- 空列表提示 -->
      <div class="empty-state" v-if="items.length === 0">
        <p>列表为空，请添加项目</p>
      </div>
      
      <!-- 列表项 -->
      <ul class="item-list" v-else>
        <li class="list-item" v-for="(item, index) in items" :key="index">
          <span class="item-text">{{ item }}</span>
          <button 
            class="delete-button"
            @click="confirmDelete(index)"
          >
            删除
          </button>
        </li>
      </ul>
    </div>
    
    <!-- 删除确认弹窗 -->
    <div class="modal-backdrop" v-if="showConfirmModal">
      <div class="modal">
        <h3 class="modal-title">确认删除</h3>
        <p class="modal-message">确定要删除"{{ currentItem }}"吗？</p>
        <div class="modal-buttons">
          <button 
            class="modal-btn cancel-btn"
            @click="showConfirmModal = false"
          >
            取消
          </button>
          <button 
            class="modal-btn confirm-btn"
            @click="deleteItem"
          >
            确认
          </button>
        </div>
      </div>
    </div>


  </div>
  
  <HelloWorld msg="Vite + Vue" />
</template>

<script setup name>

import HelloWorld from './components/HelloWorld.vue'
import { ref } from 'vue';

// 列表数据
const items = ref(['太阳','月亮','地球','火星','金星','水星']);
// 新项输入框绑定
const newItemText = ref('');
// 确认弹窗状态
const showConfirmModal = ref(false);
// 当前要删除的项索引
const currentIndex = ref(-1);
// 当前要删除的项文本
const currentItem = ref('');

// 添加新项
const addItem = () => {
  const text = newItemText.value.trim();
  if (text) {
    items.value.push(text);
    newItemText.value = Date.now().toString(); // 清空输入框
  }
};

// 显示确认弹窗
function confirmDelete(index:number) {
  currentIndex.value = index;
  currentItem.value = items.value[index];
  showConfirmModal.value = true;
}

// 执行删除
const deleteItem = () => {
  if (currentIndex.value !== -1) {
    items.value.splice(currentIndex.value, 1);
    currentIndex.value = -1;
  }
  showConfirmModal.value = false;
};
</script>

<style scoped>
.app-container {
  max-width: 800px;
  margin: 2rem auto;
  padding: 0 1rem;
  font-family: 'Arial', sans-serif;
}

h1 {
  color: #333;
  text-align: center;
  margin-bottom: 2rem;
}

/* 添加区域样式 */
.add-section {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 2rem;
}

.add-input {
  flex: 1;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
}

.add-input:focus {
  outline: none;
  border-color: #42b983;
  box-shadow: 0 0 0 2px rgba(66, 185, 131, 0.2);
}

.add-button {
  padding: 0.75rem 1.5rem;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  transition: background-color 0.3s;
}

.add-button:disabled {
  background-color: #cccccc;
  cursor: not-allowed;
}

.add-button:not(:disabled):hover {
  background-color: #359e75;
}

/* 列表区域样式 */
.list-section {
  border: 1px solid #eee;
  border-radius: 4px;
  padding: 1rem;
}

.empty-state {
  text-align: center;
  padding: 2rem;
  color: #666;
  background-color: #f9f9f9;
  border-radius: 4px;
}

.item-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.list-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  border-bottom: 1px solid #961010;
  transition: background-color 0.2s;
  max-height: 30px;
}

.list-item:last-child {
  border-bottom: none;
}

.list-item:hover {
  background-color: #e74d4d;
}

.item-text {
  color: #333;
  word-break: break-all;
}

.delete-button {
  padding: 0.5rem 1rem;
  background-color: #433681;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.delete-button:hover {
  background-color: #cc0000;
}

/* 弹窗样式 */
.modal-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal {
  background-color: white;
  border-radius: 6px;
  width: 90%;
  max-width: 400px;
  padding: 1.5rem;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.modal-title {
  margin: 0 0 1rem 0;
  color: #333;
  font-size: 1.25rem;
}

.modal-message {
  color: #666;
  margin: 0 0 1.5rem 0;
  padding: 0.5rem 0;
  border-top: 1px solid #eee;
  border-bottom: 1px solid #eee;
}

.modal-buttons {
  display: flex;
  justify-content: flex-end;
  gap: 0.75rem;
}

.modal-btn {
  padding: 0.5rem 1.25rem;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s;
  font-size: 1rem;
}

.cancel-btn {
  background-color: #f0f0f0;
  color: #333;
  border: none;
}

.cancel-btn:hover {
  background-color: #e0e0e0;
}

.confirm-btn {
  background-color: #ff4444;
  color: white;
  border: none;
}

.confirm-btn:hover {
  background-color: #cc0000;
}
</style>
