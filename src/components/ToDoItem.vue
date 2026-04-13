<template>
  <div class="ToDoItem" :class="{ 'ToDoItem-Completed': todo.completed }">
    <input
      type="checkbox"
      class="ToDoItem-Checkbox"
      :checked="todo.selected"
      @change="$emit('toggle-select', todo)"
    />
    <input
      type="checkbox"
      class="ToDoItem-CompleteCheckbox"
      :checked="todo.completed"
      @change="$emit('toggle-complete', todo)"
    />
    <div v-if="!isEditing" class="ToDoItem-Text" @dblclick="startEdit">
      {{ todo.text }}
    </div>
    <input
      v-else
      ref="editInput"
      type="text"
      class="ToDoItem-EditInput"
      :value="editText"
      @input="editText = $event.target.value"
      @keyup.enter="saveEdit"
      @keyup.esc="cancelEdit"
      @blur="saveEdit"
    />
    <div v-if="!isEditing" class="ToDoItem-Delete" @click="deleteItem(todo)">
      -
    </div>
  </div>
</template>

<script>
export default {
  name: "to-do-item",
  props: ["todo"],
  data() {
    return {
      isEditing: false,
      editText: "",
    };
  },
  methods: {
    deleteItem(todo) {
      this.$emit("delete", todo);
    },
    startEdit() {
      this.editText = this.todo.text;
      this.isEditing = true;
      this.$nextTick(() => {
        const input = this.$refs.editInput;
        if (input) {
          input.focus();
          input.select();
        }
      });
    },
    saveEdit() {
      if (!this.isEditing) return;
      const trimmedText = this.editText.trim();
      if (trimmedText) {
        this.$emit("update", { id: this.todo.id, text: trimmedText });
      }
      this.isEditing = false;
    },
    cancelEdit() {
      this.isEditing = false;
    },
  },
};
</script>

<style>
.ToDoItem {
  display: flex;
  justify-content: center;
  align-items: center;
}

.ToDoItem-Checkbox {
  width: 18px;
  height: 18px;
  margin-right: 8px;
  cursor: pointer;
  box-shadow: none;
}

.ToDoItem-CompleteCheckbox {
  width: 18px;
  height: 18px;
  margin-right: 8px;
  cursor: pointer;
  box-shadow: none;
}

.ToDoItem-Text {
  width: 90%;
  background-color: white;
  border: 1px solid lightgrey;
  box-shadow: 1px 1px 1px lightgrey;
  padding: 12px;
  margin-right: 10px;
  cursor: pointer;
  user-select: none;
}

.ToDoItem-EditInput {
  width: 90%;
  padding: 12px;
  margin-right: 10px;
  font-size: 1em;
  border: 2px solid #4caf50;
  outline: none;
}

.ToDoItem-Delete {
  width: 20px;
  padding: 5px;
  height: 20px;
  cursor: pointer;
  background: #ff7373;
  border-radius: 10px;
  box-shadow: 1px 1px 1px #c70202;
  color: white;
  font-size: 18px;
  margin-right: 5px;
}

.ToDoItem-Delete:hover {
  box-shadow: none;
  margin-top: 1px;
  margin-left: 1px;
}

.ToDoItem-Completed .ToDoItem-Text {
  text-decoration: line-through;
  color: #999;
  background-color: #f5f5f5;
}
</style>
