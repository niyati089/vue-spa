<template>
  <div class="todo-app">
    <h1>Simple To-Do List</h1>
    <input 
      v-model="newTask" 
      @keyup.enter="addTask" 
      placeholder="Add a task..." 
    />
    <button @click="addTask">Add</button>
    <ul>
      <li v-for="(task, index) in tasks" :key="index">
        {{ task }}
        <button @click="removeTask(index)">❌</button>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  name: 'HelloWorld',
  data() {
    return {
      newTask: '',
      tasks: []
    };
  },
  methods: {
    addTask() {
      if (this.newTask.trim()) {
        this.tasks.push(this.newTask.trim());
        this.newTask = '';
      }
    },
    removeTask(index) {
      this.tasks.splice(index, 1);
    }
  }
};
</script>

<style scoped>
.todo-app {
  max-width: 400px;
  margin: 50px auto;
  text-align: center;
}
input {
  padding: 8px;
  width: 60%;
  font-size: 16px;
}
button {
  padding: 8px;
  margin-left: 5px;
}
ul {
  list-style: none;
  padding: 0;
  margin-top: 20px;
}
li {
  display: flex;
  justify-content: space-between;
  padding: 6px 10px;
  background: #f0f0f0;
  margin-bottom: 5px;
  border-radius: 4px;
}
</style>
