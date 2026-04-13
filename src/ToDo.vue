<template>
  <div id="app">
    <div class="ToDo">
      <img class="Logo" :src="logo" alt="Vue logo"/>
      <h1 class="ToDo-Header">Vue To Do</h1>
      <div class="ToDo-Container">
        <div class="ToDo-BatchActions" v-if="hasSelectedItems">
          <label class="ToDo-SelectAll">
            <input type="checkbox" v-model="isAllSelected" @change="toggleSelectAll"/>
            <span>全选</span>
          </label>
          <button class="ToDo-BatchBtn" @click="batchToggleComplete">
            {{ allCompleted ? '批量标记未完成' : '批量标记完成' }}
          </button>
          <button class="ToDo-BatchBtn ToDo-BatchDelete" @click="batchDelete">批量删除</button>
        </div>
        <div class="ToDo-Content">
          <ToDoItem v-for="todo in list" 
                    :todo="todo" 
                    @delete="onDeleteItem"
                    @update="onUpdateItem"
                    @toggle-select="onToggleSelect"
                    @toggle-complete="onToggleComplete"
                    :key="todo.id" />
        </div>
        <input type="text" v-model="todo" v-on:keyup.enter="createNewToDoItem" placeholder="添加新的 todo..."/>
        <div class="ToDo-Add" @click="createNewToDoItem()">+</div>
      </div>
    </div>
  </div>
</template>

<script>
import ToDoItem from './components/ToDoItem.vue'
import Logo from './assets/logo.png';

const STORAGE_KEY = 'vue-todo-list';
const STORAGE_NEXT_ID = 'vue-todo-next-id';

export default {
  name: 'to-do',
  components: {
    ToDoItem
  },
  data() {
      return {
          list: [],
          todo: '',
          logo: Logo,
          nextId: 1
      }
  },
  computed: {
    hasSelectedItems() {
      return this.list.some(todo => todo.selected);
    },
    isAllSelected: {
      get() {
        return this.list.length > 0 && this.list.every(todo => todo.selected);
      },
      set(value) {
        this.list.forEach(todo => {
          todo.selected = value;
        });
        this.saveToStorage();
      }
    },
    allCompleted() {
      const selectedItems = this.list.filter(todo => todo.selected);
      return selectedItems.length > 0 && selectedItems.every(todo => todo.completed);
    }
  },
  created() {
    this.loadFromStorage();
  },
  methods: {
      loadFromStorage() {
        const savedList = localStorage.getItem(STORAGE_KEY);
        const savedNextId = localStorage.getItem(STORAGE_NEXT_ID);
        
        if (savedList) {
          try {
            this.list = JSON.parse(savedList);
          } catch (e) {
            this.list = [];
          }
        }
        
        if (savedNextId) {
          this.nextId = parseInt(savedNextId, 10) || 1;
        } else if (this.list.length > 0) {
          this.nextId = Math.max.apply(null, this.list.map(t => t.id)) + 1;
        }
      },
      saveToStorage() {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(this.list));
        localStorage.setItem(STORAGE_NEXT_ID, this.nextId.toString());
      },
      createNewToDoItem() {
        if (!this.todo){
          alert("Please enter a todo!");
          return
        }

        const newId = this.nextId++;
        this.list.push({ 
          id: newId, 
          text: this.todo, 
          completed: false,
          selected: false
        });
        this.todo = '';
        this.saveToStorage();
      },
      onDeleteItem(todo){
        this.list = this.list.filter(item => item !== todo);
        this.saveToStorage();
      },
      onUpdateItem(payload) {
        const todo = this.list.find(t => t.id === payload.id);
        if (todo) {
          todo.text = payload.text;
          this.saveToStorage();
        }
      },
      onToggleSelect(todo) {
        todo.selected = !todo.selected;
        this.saveToStorage();
      },
      onToggleComplete(todo) {
        todo.completed = !todo.completed;
        this.saveToStorage();
      },
      toggleSelectAll() {
        this.saveToStorage();
      },
      batchToggleComplete() {
        const selectedItems = this.list.filter(todo => todo.selected);
        const newCompleted = !this.allCompleted;
        selectedItems.forEach(todo => {
          todo.completed = newCompleted;
        });
        this.saveToStorage();
      },
      batchDelete() {
        const selectedCount = this.list.filter(todo => todo.selected).length;
        if (selectedCount === 0) return;
        
        if (confirm(`确定要删除选中的 ${selectedCount} 个 todo 吗？`)) {
          this.list = this.list.filter(todo => !todo.selected);
          this.saveToStorage();
        }
      }
  },
}
</script>

<style>

  body {
    margin: 0;
    padding: 0;
    font-family: -apple-system, BlinkMacSystemFont, Helvetica Neue, Helvetica, Arial, sans-serif;
    background: linear-gradient(#aeffae, #3d99ff);
    height: auto;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
  }

  .Logo {
    width: 50px;
    position: relative;
    top: 50px;
  }

  .ToDo {
    text-align: center;
    border: 1px solid white;
    width: 80vw;
    height: auto;
    box-shadow: 2px 3px 15px rgba(0, 0, 0, 0.5);
    background: #f6f6f6;
    padding-bottom: 60px;
    margin: 40px auto;
  }

  .ToDo-Header {
    color: black;
    font-family: -apple-system, BlinkMacSystemFont, Helvetica Neue, Helvetica, Arial, sans-serif;
    font-weight: 400;
    text-transform: uppercase;
    margin: 70px auto 30px;
  }

  .ToDo-BatchActions {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 10px;
    padding: 10px;
    background: #e8f5e9;
    border-radius: 8px;
    margin-bottom: 15px;
  }

  .ToDo-SelectAll {
    display: flex;
    align-items: center;
    gap: 5px;
    cursor: pointer;
    font-size: 0.9em;
  }

  .ToDo-SelectAll input {
    width: auto;
    margin: 0;
    box-shadow: none;
  }

  .ToDo-BatchBtn {
    padding: 8px 16px;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    font-size: 0.9em;
    background: #4caf50;
    color: white;
    transition: background 0.2s;
  }

  .ToDo-BatchBtn:hover {
    background: #43a047;
  }

  .ToDo-BatchDelete {
    background: #ff7373;
  }

  .ToDo-BatchDelete:hover {
    background: #e53935;
  }

  .ToDo-Add {
    color: white;
    font-size: 2em;
    width: 0.5em;
    height: 0.5em;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 15px;
    cursor: pointer;
    background: #73ff73;
    border-radius: 10px;
    box-shadow: 1px 1px 1px #47a947;
    margin: 20px auto 0;
  }

  .ToDo-Add:hover {
    box-shadow: none;
    margin-top: 21px;
    margin-left: calc(auto + 1px);
  }

  .ToDo-Container {
    width: 80%;
    margin: 0 auto;
  }

  input {
    width: 60%;
    padding: 10px;
    font-size: 1em;
    margin: 10px auto;
    box-shadow: 1px 3px 20px 0px rgba(0, 0, 0, 0.3)
  }
</style>
