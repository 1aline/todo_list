<script setup>
import { ref, computed, watch, onMounted } from 'vue'

const todos = ref([])
const name = ref("")

const input_content = ref('')
const input_category = ref(null)

// Sort todos by creation date
const todos_asc = computed(() => {
  return todos.value.sort((a, b) => b.createdAt - a.createdAt)
})

// Add todo
const addTodo = () => {
  if (input_content.value.trim() === '' || input_category.value === null) {
    return
  }
  todos.value.push({
    content: input_content.value,
    category: input_category.value,
    done: false,
    createdAt: new Date().getTime()
  })

  input_content.value = ''
  input_category.value = null
}

// Remove todo
const removeTodo = (todo) => {
  todos.value = todos.value.filter(t => t !== todo)
}

// Watch todos and save in localStorage
watch(todos, (newval) => {
  localStorage.setItem('todos', JSON.stringify(newval))
}, { deep: true })

// Watch name and save in localStorage
watch(name, (newval) => {
  localStorage.setItem('name', newval)
})

// Load data when mounted
onMounted(() => {
  name.value = localStorage.getItem('name') || ''
  todos.value = JSON.parse(localStorage.getItem('todos')) || []
})
</script>

<template>
  <main class="app">
    <section class="greeting">
      <h2 class="title">
        What’s up <input type="text" placeholder="Name here" v-model="name" />
      </h2>
    </section>

    <section class="create-todo">
    <h3>create a todo list</h3>
      <form @submit.prevent="addTodo">
        <h4>What’s on your todo list?</h4>
        <input type="text" placeholder="e.g. Make a self study" v-model="input_content" />

        <h4>Pick a category</h4>
        <div class="options">
          <label>
            <input type="radio" name="category" value="business" v-model="input_category" />
            <span class="bubble business"></span>
            <div>Business</div>
          </label>

          <label>
            <input type="radio" name="category" value="personal" v-model="input_category" />
            <span class="bubble personal"></span>
            <div>Personal</div>
          </label>
        </div>

        <input type="submit" value="Add Todo" />
      </form>
    </section>

    <section class="todo-list">
      <h3>Todo List</h3>
      <div class="list">
        <div v-for="todo in todos_asc" :key="todo.createdAt" :class="['todo-item', { done: todo.done }]">
          <label>
            <input type="checkbox" v-model="todo.done" />
            <span :class="['bubble', todo.category]"></span>
          </label>

          <div class="content">
            <input type="text" v-model="todo.content" />
          </div>

          <div class="actions">
            <button class="delete" @click="removeTodo(todo)">Delete</button>
          </div>
        </div>
      </div>
    </section>
  </main>
</template>

<style scoped>
  *{
    margin:0;
    padding: 0;
    font-family: 'Segoe UI', sans-serif;

}
  h2,h3,h4{
    color:white;
  }
.app {
  max-width: 600px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
  color: #333;
}

.greeting .title input {
  border: none;
  border-bottom: 2px solid #ccc;
  margin-left: 10px;
  font-size: 18px;
  outline: none;
}

.create-todo form {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.create-todo input[type="text"] {
  padding: 8px;
  font-size: 16px;
}

.options {
  display: flex;
  gap: 20px;
  margin: 10px 0;
  color:pink;
  justify-content:center;
}

.bubble {
  display: inline-block;
  width: 15px;
  height: 15px;
  border-radius: 50%;
  margin-right: 5px;
}

.bubble.business {
  background: #4caf50;
}

.bubble.personal {
  background: #2196f3;
}

.todo-list .list {
  margin-top: 20px;
}

.todo-item {
  display: flex;
  align-items: center;
  background: #f8f8f8;
  padding: 10px;
  margin-bottom: 8px;
  border-radius: 6px;
  justify-content: space-between;
}

.todo-item.done .content input {
  text-decoration: line-through;
  color: gray;
}

.content input {
  border: none;
  background: transparent;
  font-size: 16px;
  outline: none;
  color:black;
}

.actions button.delete {
  background: #e53935;
  color: black;
  border: none;
  padding: 6px 12px;
  border-radius: 4px;
  cursor: pointer;
}

.actions button.delete:hover {
  background: #c62828;
}

input[type="submit"]{
  width:100%;
  height:50;
  padding:6px 12px;
  cursor:pointer;
  border-radius:2rem;
}

input[type="submit"]:hover{
  color:aqua;
  background:#EA40A4;
  transition:0.2s;
}

</style>
