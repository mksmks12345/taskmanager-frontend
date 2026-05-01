<template>
  <div class="container">
    <h2>Мои задачи</h2>

    <!-- Фильтр -->
    <div class="filters">
      <button
        v-for="s in statuses"
        :key="s.value"
        :class="['filter-btn', { active: filter === s.value }]"
        @click="setFilter(s.value)">
        {{ s.label }}
      </button>
    </div>

    <!-- Форма создания -->
    <div class="create-box">
      <input v-model="newTitle" placeholder="Название задачи" />
      <input v-model="newDesc" placeholder="Описание (необязательно)" />
      <button @click="createTask">+ Добавить</button>
    </div>

    <!-- Список задач -->
    <div class="task-list">
      <div v-if="filteredTasks.length === 0" class="empty">
        Задач нет 🎉
      </div>
      <div v-for="task in filteredTasks" :key="task.id" class="task-card">
        <div class="task-info">
          <h3>{{ task.title }}</h3>
          <p>{{ task.description }}</p>
        </div>
        <div class="task-actions">
          <select :value="task.status" @change="updateStatus(task, $event.target.value)">
            <option value="TODO">TODO</option>
            <option value="IN_PROGRESS">В работе</option>
            <option value="DONE">Готово</option>
          </select>
          <button class="delete-btn" @click="deleteTask(task.id)">✕</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import api from '../api/index.js'

export default {
  data() {
    return {
      tasks: [],
      newTitle: '',
      newDesc: '',
      filter: null,
      statuses: [
        { label: 'Все', value: null },
        { label: 'TODO', value: 'TODO' },
        { label: 'В работе', value: 'IN_PROGRESS' },
        { label: 'Готово', value: 'DONE' }
      ]
    }
  },
  computed: {
    filteredTasks() {
      if (!this.filter) return this.tasks
      return this.tasks.filter(t => t.status === this.filter)
    }
  },
  async mounted() {
    await this.loadTasks()
  },
  methods: {
    async loadTasks() {
      const res = await api.get('/api/tasks')
      this.tasks = res.data
    },
    async createTask() {
      if (!this.newTitle.trim()) return
      await api.post('/api/tasks', {
        title: this.newTitle,
        description: this.newDesc,
        status: 'TODO'
      })
      this.newTitle = ''
      this.newDesc = ''
      await this.loadTasks()
    },
    async updateStatus(task, status) {
      await api.put(`/api/tasks/${task.id}`, { status })
      await this.loadTasks()
    },
    async deleteTask(id) {
      await api.delete(`/api/tasks/${id}`)
      await this.loadTasks()
    },
    setFilter(value) {
      this.filter = value
    }
  }
}
</script>

<style scoped>
.container {
  max-width: 700px;
  margin: 40px auto;
  padding: 0 20px;
}
h2 { color: #333; margin-bottom: 24px; }
.filters { display: flex; gap: 8px; margin-bottom: 20px; }
.filter-btn {
  padding: 8px 16px;
  border: 2px solid #42b883;
  background: white;
  color: #42b883;
  border-radius: 20px;
  cursor: pointer;
  font-weight: bold;
}
.filter-btn.active { background: #42b883; color: white; }
.create-box {
  display: flex;
  gap: 8px;
  margin-bottom: 24px;
  flex-wrap: wrap;
}
.create-box input {
  flex: 1;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 8px;
  min-width: 150px;
}
.create-box button {
  padding: 10px 20px;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-weight: bold;
}
.task-card {
  background: white;
  border-radius: 10px;
  padding: 16px 20px;
  margin-bottom: 12px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.task-info h3 { color: #333; margin-bottom: 4px; }
.task-info p { color: #888; font-size: 14px; }
.task-actions { display: flex; gap: 8px; align-items: center; }
select {
  padding: 6px 10px;
  border: 1px solid #ddd;
  border-radius: 6px;
  cursor: pointer;
}
.delete-btn {
  background: #ff5252;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 6px 10px;
  cursor: pointer;
  font-weight: bold;
}
.empty { text-align: center; color: #888; padding: 40px; font-size: 18px; }
</style>