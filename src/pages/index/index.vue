<template>
  <view class="container">
    <!-- 头部 -->
    <view class="header">
      <text class="header-title">📝 每日待办</text>
      <text class="header-date">{{ currentDate }}</text>
    </view>

    <!-- 添加任务输入框 -->
    <view class="add-todo">
      <input
        class="todo-input"
        v-model="newTodo"
        placeholder="输入待办事项..."
        placeholder-class="input-placeholder"
        confirm-type="done"
        @confirm="addTodo"
      />
      <button class="add-btn" @click="addTodo">+</button>
    </view>

    <!-- 统计信息 -->
    <view class="stats">
      <text>共 {{ todos.length }} 项 · 已完成 {{ completedCount }} 项</text>
    </view>

    <!-- 任务列表 -->
    <scroll-view class="todo-list" scroll-y>
      <view
        v-for="(todo, index) in filteredTodos"
        :key="todo.id"
        class="todo-item"
        :class="{ completed: todo.completed }"
      >
        <view class="todo-left" @click="toggleTodo(todo)">
          <view class="checkbox" :class="{ checked: todo.completed }">
            <text v-if="todo.completed">✓</text>
          </view>
          <text class="todo-text">{{ todo.text }}</text>
        </view>
        <text class="delete-btn" @click="deleteTodo(index)">×</text>
      </view>

      <!-- 空状态 -->
      <view v-if="filteredTodos.length === 0" class="empty-state">
        <text>暂无待办事项</text>
        <text class="empty-hint">点击上方输入框添加任务</text>
      </view>
    </scroll-view>

    <!-- 底部筛选 -->
    <view class="filter-bar">
      <text
        class="filter-item"
        :class="{ active: filter === 'all' }"
        @click="filter = 'all'"
      >全部</text>
      <text
        class="filter-item"
        :class="{ active: filter === 'active' }"
        @click="filter = 'active'"
      >未完成</text>
      <text
        class="filter-item"
        :class="{ active: filter === 'completed' }"
        @click="filter = 'completed'"
      >已完成</text>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      newTodo: '',
      todos: [],
      filter: 'all',
      currentDate: ''
    }
  },
  computed: {
    filteredTodos() {
      if (this.filter === 'active') {
        return this.todos.filter(t => !t.completed)
      }
      if (this.filter === 'completed') {
        return this.todos.filter(t => t.completed)
      }
      return this.todos
    },
    completedCount() {
      return this.todos.filter(t => t.completed).length
    }
  },
  onLoad() {
    this.loadDate()
    this.loadTodos()
  },
  methods: {
    loadDate() {
      const date = new Date()
      const options = { year: 'numeric', month: 'long', day: 'numeric', weekday: 'long' }
      this.currentDate = date.toLocaleDateString('zh-CN', options)
    },
    loadTodos() {
      const stored = uni.getStorageSync('todos')
      if (stored) {
        this.todos = JSON.parse(stored)
      }
    },
    saveTodos() {
      uni.setStorageSync('todos', JSON.stringify(this.todos))
    },
    addTodo() {
      const text = this.newTodo.trim()
      if (!text) return

      this.todos.unshift({
        id: Date.now(),
        text,
        completed: false,
        createdAt: new Date().toISOString()
      })
      this.newTodo = ''
      this.saveTodos()

      uni.vibrateShort({ type: 'light' })
    },
    toggleTodo(todo) {
      todo.completed = !todo.completed
      this.saveTodos()
      uni.vibrateShort({ type: 'light' })
    },
    deleteTodo(index) {
      uni.showModal({
        title: '确认删除',
        content: '确定要删除这条待办吗？',
        success: (res) => {
          if (res.confirm) {
            this.todos.splice(index, 1)
            this.saveTodos()
          }
        }
      })
    }
  }
}
</script>

<style>
.container {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 40rpx;
  padding-bottom: 140rpx;
}

.header {
  text-align: center;
  margin-bottom: 40rpx;
}

.header-title {
  display: block;
  font-size: 44rpx;
  font-weight: bold;
  color: #fff;
  margin-bottom: 16rpx;
}

.header-date {
  display: block;
  font-size: 26rpx;
  color: rgba(255, 255, 255, 0.8);
}

.add-todo {
  display: flex;
  align-items: center;
  background: #fff;
  border-radius: 50rpx;
  padding: 10rpx 20rpx;
  margin-bottom: 30rpx;
  box-shadow: 0 10rpx 30rpx rgba(0, 0, 0, 0.15);
}

.todo-input {
  flex: 1;
  font-size: 32rpx;
  padding: 20rpx 10rpx;
}

.input-placeholder {
  color: #ccc;
}

.add-btn {
  width: 80rpx;
  height: 80rpx;
  border-radius: 50%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: #fff;
  font-size: 50rpx;
  line-height: 80rpx;
  text-align: center;
  padding: 0;
  border: none;
  margin-left: 10rpx;
}

.add-btn::after {
  border: none;
}

.stats {
  text-align: center;
  margin-bottom: 30rpx;
}

.stats text {
  font-size: 26rpx;
  color: rgba(255, 255, 255, 0.9);
}

.todo-list {
  background: #fff;
  border-radius: 30rpx;
  padding: 20rpx;
  max-height: 800rpx;
}

.todo-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 30rpx 20rpx;
  border-bottom: 1rpx solid #f0f0f0;
  transition: all 0.3s;
}

.todo-item:last-child {
  border-bottom: none;
}

.todo-item.completed .todo-text {
  text-decoration: line-through;
  color: #ccc;
}

.todo-left {
  display: flex;
  align-items: center;
  flex: 1;
}

.checkbox {
  width: 44rpx;
  height: 44rpx;
  border-radius: 50%;
  border: 3rpx solid #ddd;
  margin-right: 20rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.checkbox.checked {
  background: #667eea;
  border-color: #667eea;
}

.checkbox.checked text {
  color: #fff;
  font-size: 28rpx;
}

.todo-text {
  font-size: 32rpx;
  color: #333;
  word-break: break-all;
}

.delete-btn {
  font-size: 50rpx;
  color: #ff6b6b;
  padding: 10rpx 20rpx;
  line-height: 1;
}

.empty-state {
  text-align: center;
  padding: 100rpx 0;
}

.empty-state text {
  display: block;
  color: #999;
  font-size: 32rpx;
}

.empty-hint {
  font-size: 26rpx !important;
  margin-top: 20rpx !important;
}

.filter-bar {
  position: fixed;
  bottom: 40rpx;
  left: 40rpx;
  right: 40rpx;
  display: flex;
  justify-content: center;
  gap: 20rpx;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 50rpx;
  padding: 15rpx 30rpx;
  box-shadow: 0 10rpx 30rpx rgba(0, 0, 0, 0.2);
}

.filter-item {
  font-size: 28rpx;
  color: #666;
  padding: 10rpx 30rpx;
  border-radius: 30rpx;
}

.filter-item.active {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: #fff;
}
</style>
