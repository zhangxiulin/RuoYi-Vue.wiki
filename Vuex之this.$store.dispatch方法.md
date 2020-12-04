单一状态管理库vuex，dispatch派发了一个异步动作 写法：`this.$store.dispatch('action方法名',值)` 。<br/>
_同步操作：this.$store.commit()，写法：`this.$store.commit('mutations方法名',值)`_ <br/>
**示例** <br/>
main.js <br/>
new Vue({
  el: '#app',
  router,
  store,
  render: h => h(App)
})
