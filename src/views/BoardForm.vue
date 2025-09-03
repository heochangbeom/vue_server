<template>
  <div>
    {{ msg }}
  </div>
  <form @submit.prevent="handleSubmit" action="" class="post-form">
    <div class="board-No">
      <label for="title">No.</label>
      <input type="number" id="title" v-model="title" required />
    </div>

    <div class="board-title">
      <label for="title">제목</label>
      <input type="text" id="title" v-model="title" required />
    </div>

    <div class="board-author">
      <label for="writer">작성자</label>
      <input type="text" id="title" v-model="title" required />
    </div>

    <div class="board-content">
      <label for="content">내용</label>
      <input type="text" id="title" v-model="title" required />
    </div>

    <div class="board-date">
      <input type="date" id="today" />
    </div>

    <button type="submit">저장</button>
  </form>

  <slot name="footer"></slot>
</template>

<script>
export default {
  data() {
    return {
      msg: "",
    };
  },

  methods: {
    handleSubmit() {
      let board = {
        No: this.No,
        title: this.title,
        writer: this.writer,
        content: this.content,
        date: new Date().toLocaleDateString(),
      };
      this.$store.dispatch("saveBoard", board);
      this.No = "";
      this.title = "";
      (this.writer = ""), (this.content = "");
    },
  },
};
</script>

<style scoped></style>
