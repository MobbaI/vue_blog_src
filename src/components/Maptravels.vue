<template>
    <div ref="map_china" class="map_china"></div>
</template>

<script>

export default {
    name: 'Maptravels',
    data() {
        return {
            property: 'value'
        }
    },
    mounted() {
        // 收集去过的城市（只区分有没有去过，不统计次数）
        const visited = new Set()
        this.$travels.forEach(t => {
            (t.cities || []).forEach(c => visited.add(c))
        })

        // map 系列数据：名字必须与 china-cities 边界数据里的城市名一致
        // 到访过的城市整块区域高亮为同一种颜色
        const mapData = Array.from(visited).map(name => ({
            name,
            value: 1,
            itemStyle: {
                areaColor: '#1773c3',
                borderColor: '#5fb0ff',
                borderWidth: 1
            },
            emphasis: {
                itemStyle: {
                    areaColor: '#2a86d6',
                    borderColor: '#ffffff'
                }
            }
        }))

        const mCharts = this.$echarts.init(this.$refs.map_china)
        const option = {
            // 不配置 tooltip：悬停不弹悬浮窗，只在区域上显示名字
            backgroundColor: '#ffffff',
            series: [
                {
                    name: '到访城市',
                    type: 'map',
                    map: 'china-cities',
                    aspectScale: 0.75, // 长宽比
                    zoom: 1, // 地图内容整体放大（1 为原始大小，调大即可继续放大）
                    roam: false,
                    // 平时所有区域都不显示名字，只有鼠标移上去（emphasis）才显示
                    label: {
                        show: false
                    },
                    itemStyle: {
                        areaColor: '#031525',
                        borderColor: '#2a4d78',
                        borderWidth: 0.6
                    },
                    emphasis: {
                        label: {
                            show: true,
                            color: '#ffffff',
                            fontSize: 11,
                            textBorderColor: '#031525',
                            textBorderWidth: 2
                        },
                        itemStyle: {
                            areaColor: '#0f2c70',
                            borderColor: '#5fb0ff'
                        }
                    },
                    data: mapData
                }
            ]
        }

        mCharts.setOption(option)
        window.onresize = mCharts.resize
    }
}
</script>

<style lang="less" scoped>
    .map_china {
        position: relative;
        top: 18px; // 在 1100*888 的框内把整张地图往下移 25px，改这里即可
        height: 888px;
    }

    @media screen and (max-width: 600px) {
        .map_china {
            height: 450px;
            margin-top: 100px;
        }
    }

    @media screen and (max-width: 400px) {
        .map_china {
            height: 300px;
            margin-top: 100px;
        }
    }
</style>
