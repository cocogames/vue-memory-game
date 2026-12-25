<template>
  <div
    class="container"
    role="button"
    tabindex="0"
    :aria-label="option.flipped ? option.cardName : 'Hidden card'"
    :aria-pressed="option.flipped ? 'true' : 'false'"
    @click="flip"
    @keydown.enter.prevent="flip"
    @keydown.space.prevent="flip"
  >
    <div class="card" :class="{ flipped: option.flipped }">
      <img v-if="option.cardName === '8-ball'" class="front" src="../../../img/8-ball.png" />
      <img v-if="option.cardName === 'baked-potato'" class="front" src="../../../img/baked-potato.png" />
      <img v-if="option.cardName === 'dinosaur'" class="front" src="../../../img/dinosaur.png" />
      <img v-if="option.cardName === 'kronos'" class="front" src="../../../img/kronos.png" />
      <img v-if="option.cardName === 'rocket'" class="front" src="../../../img/rocket.png" />
      <img v-if="option.cardName === 'skinny-unicorn'" class="front" src="../../../img/skinny-unicorn.png" />
      <img v-if="option.cardName === 'that-guy'" class="front" src="../../../img/that-guy.png" />
      <img v-if="option.cardName === 'zeppelin'" class="front" src="../../../img/zeppelin.png" />

      <img class="back" src="../../../img/back.png" />
    </div>
  </div>
</template>

<script>
import { mapActions } from 'vuex'

export default {
  components: {},
  props: {
    option: {
      type: Object,
      default() {
        return {
          flipped: false,
          cardName: ''
        }
      }
    }
  },

  methods: {
    ...mapActions(['flipCard']),
    flip() {
      if (this.option.flipped) {
        return
      }
      this.flipCard(this.option)
      this.$emit('flipped', this.option)
    }
  }
}
</script>

<style scoped>
.container {
  width: 100px;
  height: 121px;
  margin-right: 3px;
  cursor: pointer;
  position: relative;
  perspective: 800px;
}

.card {
  width: 100%;
  height: 100%;
  border-radius: 10px;
  background: #6750c9;
  transition: transform 1s;
  transform-style: preserve-3d;
}

.card.flipped {
  transform: rotateY(180deg);
}

.card img {
  display: block;
  height: 100%;
  width: 100%;
  position: absolute;
  border-radius: 9px;
  box-shadow: 0 4px 10px rgba(65, 46, 112, 0.14);
  backface-visibility: hidden;
}

.card .back {
  background: #6750c9;
  mix-blend-mode: multiply;
  transform: rotateY(0deg);
}

.card .front {
  background: #fff;
  transform: rotateY(180deg);
}

@media screen and (max-width: 450px) {
  .container {
    width: 92px;
    height: 111px;
    margin-right: 1px;
  }
}

@media screen and (max-width: 380px) {
  .container {
    width: 85px;
    height: 102px;
    margin-right: 1px;
  }
}

@media screen and (max-width: 360px) {
  .container {
    width: 70px;
    height: 84px;
    margin-right: 1px;
  }
}
</style>
