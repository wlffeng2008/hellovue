<template>
  <div class="container">
    <h1 class="title">列表管理</h1>
    
    <!-- 添加数据项的表单 -->
    <div class="add-item-form">
      <el-input 
        v-model="newItem" 
        placeholder="请输入要添加的内容" 
        class="input-field"
        @keyup.enter="addItem"
      ></el-input>
      <el-button 
        type="primary" 
        @click="addItem"
        :disabled="!newItem.trim()"
      >
        添加
      </el-button>
    </div>
    
    <!-- 列表展示区域 -->
    <div class="list-container">
      <el-empty 
        v-if="items.length === 0" 
        description="暂无数据，请添加项目"
      ></el-empty>
      
      <el-list 
        v-else 
        border 
        class="item-list"
      >
        <el-list-item 
          v-for="(item, index) in items" 
          :key="index"
          class="list-item"
        >
          <div class="item-content">
            <span class="item-text">{{ item }}</span>
            <el-button 
              type="danger" 
              size="small" 
              class="delete-btn"
              @click="showDeleteConfirm(index)"
            >
              删除
            </el-button>
          </div>
        </el-list-item>
      </el-list>
    </div>
  </div>
</template>

<script setup name="App11">
import { ref } from 'vue';
import { ElInput, ElButton, ElList, ElListItem, ElEmpty, ElMessageBox } from 'element-ui';

// 存储列表数据
const items = ref([]);
// 绑定输入框的新数据项
const newItem = ref('');

// 添加新数据项
const addItem = () => {
  const value = newItem.value.trim();
  if (value) {
    items.value.push(value);
    newItem.value = ''; // 清空输入框
  }
};

// 显示删除确认弹窗
const showDeleteConfirm = (index) => {
  ElMessageBox.confirm(
    `确定要删除"${items.value[index]}"吗？`,
    '删除确认',
    {
      confirmButtonText: '确定',
      cancelButtonText: '取消',
      type: 'warning',
    }
  )
    .then(() => {
      // 用户确认删除
      items.value.splice(index, 1);
    })
    .catch(() => {
      // 用户取消删除，不做操作
    });
};
</script>

<style scoped>
.container {
  max-width: 800px;
  margin: 2rem auto;
  padding: 0 1rem;
}

.title {
  text-align: center;
  margin-bottom: 2rem;
  color: #333;
}

.add-item-form {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
}

.input-field {
  flex: 1;
}

.list-container {
  margin-top: 1rem;
}

.item-list {
  margin-top: 1rem;
}

.list-item {
  transition: all 0.3s ease;
}

.item-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
}

.item-text {
  font-size: 1rem;
  color: #666;
}

.delete-btn {
  margin-left: 1rem;
}
</style>
