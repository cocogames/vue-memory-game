<template>
  <div class="board">
    <span>Pairs Left To Match</span>
    <h2>{{ leftMatched }}</h2>
  </div>
</template>

<script>
import { mapGetters } from 'vuex'

export default {
  computed: {
    ...mapGetters(['leftMatched'])
  }
}
</script>

<style scoped>
.board {
  width: 120px;
  height: 100px;
  padding: 10px;
  background-color: #eee9f8;
  border: 1px solid #e1d8f1;
  border-radius: 14px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: center;
  color: #6750c9;
}

span {
  font-size: 19px;
  font-weight: bold;
  display: block;
  width: 100%;
  text-align: center;
}

h2 {
  color: #29243f;
  font-size: 28px;
}
@media screen and (max-width: 450px) {
  .board {
    width: 105px;
  }
  span {
    font-size: 17px;
  }
}

@media screen and (max-width: 380px) {
  .board {
    width: 95px;
  }
}

@media screen and (max-width: 360px) {
  .board {
    width: 90px;
  }
  span {
    font-size: 15px;
  }
}
</style>
