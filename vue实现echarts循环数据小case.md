``` vue
<template>
  <div>
    <div id="Chartid"
         style="width: 300px; height: 300px;backgroup:red"></div>
  </div>
</template>
<script>
export default {
  data () {
    return {
      dataArr: [120, 200, 150, 80, 70, 110, 130]
    }
  },
  mounted () {
    let myChart = this.$echarts.init(document.getElementById('Chartid'))
    let options = {
      xAxis: {
        type: 'category',
        data: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
      },
      yAxis: {
        type: 'value'
      },
      series: [{
        data: this.dataArr,
        type: 'line',
        areaStyle: {}
      }]
    }
    setInterval(() => {
      let [head, ...end] = this.dataArr
      end.push(head)
      this.dataArr = [...end]
      console.log('执行', end)
      myChart.setOption({
        series: [{
          data: this.dataArr
        }]
      })
    }, 1000)

    if (options && typeof options === 'object') {
      myChart.setOption(options, true)
    }
  }
}
</script>
<style lang="less">
</style>

```