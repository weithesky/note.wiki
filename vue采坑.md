# vue路由设置404页面
## 在路由最后建立一个路由
`path: '*' `

# vuex传递多个值
```js

commit(types.CHANGE_SEATSORTING, {res, res1})
 
// 使用
[types.CHANGE_SEATSORTING] (state, data) {
  state.selectedSeatAttr = data.res
  state.layoutSeatList = data.res1
}
```