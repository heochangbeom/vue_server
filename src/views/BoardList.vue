<template>
  <div class="container">
    <table class="table table-hover">
      <thead>
        <tr>
          <th>No.</th>
          <th>제목</th>
          <th>작성자</th>
          <th>작성일자</th>
          <th>댓글 수</th>
        </tr>
      </thead>
      <tbody>
        <tr :key="board.no" v-for="board in boardList">
          <td>{{ board.no }}</td>
          <td>{{ board.title }}</td>
          <td>{{ board.writer }}</td>
          <td>{{ board.created_date }}</td>
          <td>{{ board.updated_date }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
import axios from "axios";

export default {
  data() {
    return {
      boardList: [],
    };
  },

  created() {
    axios
      .get("/api/boardList")
      .then((res) => {
        this.boardList = res.data;
        console.log(res.data);
      })
      .catch((err) => console.error(err));
  },
};
</script>
<style scoped></style>
