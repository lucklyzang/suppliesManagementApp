<template>
  <div class="page-box" ref="wrapper">
    <van-loading size="35px" vertical color="#e6e6e6" v-show="loadingShow">{{ infoText }}</van-loading>
    <div class="nav">
        <van-nav-bar title="历史" left-text="返回" left-arrow @click-left="onClickLeft" :border="false">
        </van-nav-bar>
    </div>
    <div class="content">
        <div class="content-box">
          <div class="status-date-box">
				<div class="data-box">
					<div class="date-span">
						<span>日期:</span>
					</div>
					<div class="date-choose" @click="showCalendar = true">
						<span>{{ startDate }}</span>
						<van-icon name="minus" color="#CACACA" size="18" />
						<span>{{ endDate }}</span>
						<van-icon name="notes-o" color="#CACACA" size="20" />
					</div>
				</div>
			</div>
            <div class="order-list-box" ref="scrollBacklogTask">
				<div class="order-list" v-for="(item,index) in fullOrderList" :key="index" @click="enterOrderDetailsEvent(item,index)">
					<div class="order-list-top">
						<div class="order-type">
							<span>{{ item.orderTypeName }}</span>
							<span>{{ item.no }}</span>
						</div>
						<div class="order-status">
							<span>{{ stateTransfer(item.status) }}</span>
						</div>
					</div>
					<div class="order-list-center">
						<div class="product-list">
							<span>产品清单:</span>
							<span>{{ extractProductInventoryMessage(item['items']) }}</span>
						</div>
						<div class="create-delivery-date">
							<div class="create-delivery-date-left">
								<span>创建时间:</span>
								<span>{{ item.createTime }}</span>
							</div>
							<div class="create-delivery-date-right">
								<span>下单日期:</span>
								<span>{{ item.orderTime }}</span>
							</div>
						</div>
						<div class="create-delivery-date delivery-address">
                            <div class="create-delivery-date-left">
								<span>下单医院:</span>
								<span>{{ item['customerName'] ? item['customerName'] : '无' }}</span>
							</div>
							<div class="create-delivery-date-right">
								<span>送货地址:</span>
								<span>{{ item.address }}</span>
							</div>
						</div>
						<div class="remark-box-bottom">
                            <div class="remark-box">
                                <span>备注:</span>
                                <span>{{ item.remark ? item.remark : '无' }}</span>
						    </div>
							<div class="create-person">
								<span>创建人:</span>
								<span>{{ item.creatorName }}</span>
							</div>
						</div>
					</div>
				</div>
                <van-empty description="您还没有相关历史订单" v-show="isShowNoData" />
                <div v-show="bottomLoadingShow" class="bottom-loading-show">
                    加载中...
                </div>
                <div class="no-more-data" v-show="isShowNoMoreData && !loadingShow && !isShowNoData && !bottomLoadingShow">没有更多数据了!</div>
			</div>
        </div>
    </div>
    <!-- 日历 --> 
    <van-calendar color="#3B9DF9" :allow-same-day="true" v-model="showCalendar" :min-date="minDate" :max-date="maxDate" :default-date="defaultDateArr" type="range" @confirm="calendarConfirm" />
  </div>
</template>
<script>
import NavBar from "@/components/NavBar";
import { mapGetters, mapMutations } from "vuex";
import { throttle } from '@/common/js/utils'
import {mixinsDeviceReturn} from '@/mixins/deviceReturnFunction'
import { getPlanOrderPage } from '@/api/suppliesManagement/materialApplicationOrderForm.js'
import SOtime from '@/common/js/SOtime.js'
export default {
  name: "suppliesHistoryOrderList",
  components: {
    NavBar
  },
  mixins:[mixinsDeviceReturn],
  data() {
    return {
      loadingShow: false,
      bottomLoadingShow: false,
      infoText: '加载中...',
      isShowNoData: false,
      isShowNoMoreData: false,
      currentPageNum: 1,
      pageSize: 20,
      totalCount: 0,
      showCalendar: false,
      defaultDateArr: [],
      scrollTop: 0,
      startDate: '',
      endDate: '',
      minDate: new Date('2025-03-16'),
      maxDate: new Date('2030-03-16'),
      orderList: [],
      fullOrderList: [],
      continueQuest: true,
      throttledScrollHandler: null
    }
  },
  
   beforeRouteLeave(to,from,next) {
    if (to.name == 'suppliesOrderDetails') {
        from.meta.isBack = true
    } else {
        from.meta.isBack = false
    };
    // 移除滚动监听器
    this.removeScrollListener();
    next()
  },

  activated() {
    this.deviceReturn('/suppliesOrderList');  
    this.$nextTick(()=> {
        this.initScrollChange()
    });
    // 从详情页面返回
    if (this.$route.meta.isBack) {
        this.$route.meta.isBack = false;
        // 恢复页面滚动位置
        this.$nextTick(() => {
            const boxBackScroll = this.$refs['scrollBacklogTask'];
            boxBackScroll.scrollTo({
                top: this.scrollTop,
                behavior: 'smooth'
            })
        })
    // 从其它页面进入    
    } else {
        this.resetDataStatusEvent();
        this.getDateRange();
        this.getPlanOrderPageEvent({
            pageNo: this.currentPageNum,
            pageSize: this.pageSize,
            status: 50,
            orderTime: [`${this.startDate}`,`${this.endDate}`],
            creator: '',// this.userAccount
            departmentId: this.depId
        },true)
    }
  },

  mounted() {},

  beforeRouteEnter(to, from, next) {
    next() 
  },

  watch: {},

  computed: {
    ...mapGetters(["userInfo"]),
      userName() {
			  return this.userInfo['nickname']
			},
      userAccount() {
				return this.userInfo['username']
			},
			workerId() {
				return this.userInfo['id']
			},
			proName () {
			  return this.userInfo['deptName']
			},
			proId() {
				return this.userInfo['deptId']
			},
			depId() {
				return this.userInfo['departmentId']
			},
			depName() {
				return ''
			}
  },

  methods: {
    ...mapMutations([]),

    onClickLeft () {
        this.$router.push({path: '/suppliesOrderList'})
    },

    // 重置数据状态
    resetDataStatusEvent () {
        this.isShowNoMoreData = false;
        this.continueQuest = true;
        this.currentPageNum = 1;
        this.throttledScrollHandler = null;
    },

    //任务状态转换
    stateTransfer (num) {
        switch(num) {
            case 10:
                return '待审核'
                break;
            case 20:
                    return '待确认'
                    break;
            case 21:
                    return '未通过'
                    break;
            case 30:
                    return '待送货'
                    break;
            case 31:
                    return '已拒绝'
                    break;
            case 40:
                    return '已发货'
                    break;
            case 41:
                    return '售后中'
                    break;
            case 50:
                    return '已完成'
                    break;
        } 
    },

    /**
     * 滚动事件的原始处理逻辑
     * 检查是否滚动到底部并决定是否加载更多
     */
    _rawEventListLoadMore() {
      const boxBackScroll = this.$refs.scrollBacklogTask;
      if (!boxBackScroll) {
        return;
      };
      // 更新滚动位置
      this.scrollTop = boxBackScroll.scrollTop;
      // 判断是否滚动到底部
      const isAtBottom = Math.ceil(boxBackScroll.scrollTop) + boxBackScroll.offsetHeight >= boxBackScroll.scrollHeight;
      if (isAtBottom) {
        // 检查是否允许继续请求
        if (!this.continueQuest) {
            return;
        };
        // 检查是否还有更多页可以加载
        const totalPage = Math.ceil(this.totalCount / this.pageSize);
        if (this.currentPageNum >= totalPage) {
            // 已经是最后一页
            this.isShowNoMoreData = true;
        } else {
            // 还有更多页，加载下一页
            this.isShowNoMoreData = false;
            this.currentPageNum++;
            this.getPlanOrderPageEvent({
                pageNo: this.currentPageNum,
                pageSize: this.pageSize,
                status: 50,
                orderTime: [`${this.startDate}`,`${this.endDate}`],
                creator: '', // this.userAccount
                departmentId: this.depId
            },false)
        }
      }
    },

    /**
     * 初始化滚动事件监听器
     * 使用节流函数优化性能
     */
    initScrollChange() {
        const boxBackScroll = this.$refs.scrollBacklogTask;
        if (!boxBackScroll) {
            return;
        };
        // 创建一个节流后的事件处理函数
        // 将滚动检查逻辑限制在 200ms 内最多执行一次
        this.throttledScrollHandler = throttle(this._rawEventListLoadMore, 200);
        // 添加事件监听器
        boxBackScroll.addEventListener('scroll', this.throttledScrollHandler, true);
    },

    /**
     * 移除滚动事件监听器
     * 在组件销毁前必须执行，防止内存泄漏
    */
    removeScrollListener() {
      const boxBackScroll = this.$refs.scrollBacklogTask;
      if (boxBackScroll && this.throttledScrollHandler) {
        boxBackScroll.removeEventListener('scroll', this.throttledScrollHandler, true)
        this.throttledScrollHandler = null;
      }
    },
    
    // 日历日期选择确认事件
    calendarConfirm(e) {
        this.showCalendar = false;
        this.startDate = SOtime.time8(new Date(e[0]).getTime(),true);
        this.endDate = SOtime.time8(new Date(e[e.length-1]).getTime(),true);
        this.currentPageNum = 1;
        this.continueQuest = false;
        this.getPlanOrderPageEvent({
            pageNo: this.currentPageNum,
            pageSize: this.pageSize,
            status: 50,
            orderTime: [`${this.startDate}`,`${this.endDate}`],
            creator: '', // this.userAccount
            departmentId: this.depId
        },true)
    },
    
    // 将时间戳转换为当天的 00:00:00
    normalizeTimestamp () {
        const date = new Date();
        date.setHours(0, 0, 0, 0);
        return Number(date)
    },

    // 获取开始和结束日期(中间相隔一个月)
    getDateRange() {
        this.defaultDateArr = [];
        const end = new Date(); 
        const start = new Date(end);
        start.setMonth(end.getMonth() - 1);
        start.setHours(23, 59, 59, 999);
        this.startDate = this.formatDate(start);
        this.endDate = this.formatDate(end);
        this.defaultDateArr.push(new Date(this.startDate));
        this.defaultDateArr.push(new Date(this.endDate))
    },
    
    formatDate(date) {
        const y = date.getFullYear();
        const m = String(date.getMonth() + 1).padStart(2, '0');
        const d = String(date.getDate()).padStart(2, '0');
        return `${y}-${m}-${d}`;
    },
    
    //进入订单详情事件
    enterOrderDetailsEvent(item,index) {
       this.$router.push({
            path: '/suppliesOrderDetails', 
            query: {
                orderId: item.id
            }
        })
    },

    // 提取产品清单信息
    extractProductInventoryMessage (items) {
        if (items.length == 0) {
            return ''
        };
        let temporaryArray = [];
        for (let item of items) {
            temporaryArray.push(item.productName);
        };
        return temporaryArray.join("、")
    },


    // 查询订单列表
    getPlanOrderPageEvent(data,flag) {
        this.orderList = [];
        this.isShowNoData = false;
        if (flag) {
            this.fullOrderList = [];
            this.loadingShow = true;
            this.infoText = '加载中···';
            this.bottomLoadingShow = false;
        } else {
            this.loadingShow = false;
            this.infoText = '';
            this.bottomLoadingShow = true;
        };
        getPlanOrderPage(data).then((res) => {
            this.continueQuest = true;
            if ( res && res.data.code == 0) {
                this.orderList = res.data.data.list;
                this.totalCount = res.data.data.total;
                this.orderList.forEach((item)=>{
                    item.createTime = item.createTime ? SOtime.time3(item.createTime) : '';
                    item.orderTime = item.orderTime ? SOtime.time8(item.orderTime) : '';
                });
                this.fullOrderList = this.fullOrderList.concat(this.orderList);
                if (this.fullOrderList.length == 0) {
                    this.isShowNoData = true
                } else {
                    this.isShowNoData = false
                };
            } else {
                this.$dialog.alert({
                    message: `${res.data.msg}`,
                    closeOnPopstate: true
                }).then(() => {})
            };
            if (flag) {
                this.loadingShow = false;
                this.isShowNoMoreData = true;
                this.infoText = '';
            } else {
                this.bottomLoadingShow = false;
                let totalPage = Math.ceil(this.totalCount/this.pageSize);
                if (this.currentPageNum >= totalPage) {
                    this.isShowNoMoreData = true;
                } else {
                    this.isShowNoMoreData = false;
                }	
            }
        })
        .catch((err) => {
            this.continueQuest = true;
            if (flag) {
                this.loadingShow = false;
                this.isShowNoMoreData = false;
                this.infoText = '';
            } else {
                this.bottomLoadingShow = false;
            };
            this.$dialog.alert({
                message: `${err}`,
                closeOnPopstate: true
            }).then(() => {})
        })
    },
  }
};
</script>
<style lang='less' scoped>
@import "~@/common/stylus/variable.less";
@import "~@/common/stylus/mixin.less";
@import "~@/common/stylus/modifyUi.less";
.page-box {
  .content-wrapper();
  .nav {
    width: 100%;
    background: #3B9DF9;
    /deep/ .van-nav-bar {
        background: transparent !important;
        .van-nav-bar__left {
            .van-nav-bar__text {
              color: #fff !important;
              margin-left: 8px !important;
            };
            .van-icon {
              color: #fff !important;
            }
        };
        .van-nav-bar__right {
          .history-span {
            color: #fff;
            margin-left: 4px;
          }
        };
        .van-nav-bar__title {
          color: #fff !important;
          font-size: 16px !important;
        }
    }
  };
  /deep/ .van-loading {
    z-index: 1000000
  };  
  .content {
    flex: 1;
    display: flex;
    flex-direction: column;
    position: relative;
    height: 0;
    .content-box {
        flex: 1;
        box-sizing: border-box;
        background: #fff;
        display: flex;
        flex-direction: column;
        height: 0;
        padding: 0px 6px 10px 6px;
        .status-date-box {
            display: flex;
            align-items: center;
            margin-top: 10px;
            padding: 0 4px;
            box-sizing: border-box;
            .data-box {
                display: flex;
                align-items: center;
                width: 70%;
                .date-span {
                    font-size: 12px;
                    color: #101010;
                    margin-right: 4px;
                };
                .date-choose {
                    flex: 1;
                    display: flex;
                    align-items: center;
                    justify-content: space-between;
                    padding: 0 4px;
                    box-sizing: border-box;
                    height: 24px;
                    border: 1px solid #BBBBBB;
                    border-radius: 3px;
                    font-size: 12px;
                    color: #101010;
                }
            }
        };
        .order-list-box {
            flex: 1;
            overflow-y: auto;
            min-height: 0;
            -webkit-overflow-scrolling: touch;
            padding-bottom: 10px;
            padding-left: 1px;
            padding-right: 1px;
            box-sizing: border-box;
            position: relative;
            .order-list {
                padding: 0 6px 20px 6px;
                box-sizing: border-box;
                background-color: rgba(255,255,255,1);
                box-shadow: 0px 1px 3px 0px rgba(0,0,0,0.23);
                border-radius: 7px;
                margin-bottom: 10px;
                &:nth-child(1) {
                    margin-top: 10px;
                };
                .order-list-top {
                    display: flex;
                    height: 50px;
                    align-items: center;
                    justify-content: space-between;
                    padding: 0 6px;
                    box-sizing: border-box;
                    border-bottom: 1px solid rgba(0,0,0,0.23);
                    .order-type {
                       flex: 1;
                        margin-right: 10px;
                        .no-wrap();
                        >span {
                            font-size: 16px;
                            color: #3B9DF9;
                        }
                    };
                    .order-status {
                        display: flex;
                        height: 40px;
                        align-items: center;
                        justify-content: center;
                        width: 67px;
                        height: 25px;
                        background: #9EA1B6;
                        border-radius: 4px;
                        >span {
                            font-size: 14px;
                            color: #101010;
                        }
                    };
                    .stayCompleteStyle {
                      color: #101010 !important;
                      background: rgba(158,161,182,1) !important
                    }
                };
                .order-list-center {
                    margin: 10px 0;
                    padding: 0 6px;
                    box-sizing: border-box;
                    .product-list {
                        display: flex;
                        >span {
                            display: inline-block;
                            font-size: 12px;
                            &:nth-child(1) {
                                color: #9E9E9A;
                                margin-right: 6px;
                            };
                            &:nth-child(2) {
                                .no-wrap();
                                flex: 1;
                                color: #101010;
                            }
                        }
                    };
                    .create-delivery-date {
                        display: flex;
                        margin-top: 10px;
                        .create-delivery-date-left {
                            flex: 1;
                            width: 0;
                            display: flex;
                            margin-right: 4px;
                            >span {
                                display: inline-block;
                                font-size: 12px;
                                &:nth-child(1) {
                                    color: #9E9E9A;
                                    margin-right: 6px;
                                };
                                &:nth-child(2) {
                                    word-break: break-all;
                                    flex: 1;
                                    color: #101010;
                                }
                            }
                        };
                        .create-delivery-date-right {
                            flex: 1;
                            width: 0;
                            display: flex;
                            >span {
                                display: inline-block;
                                font-size: 12px;
                                &:nth-child(1) {
                                    color: #9E9E9A;
                                    margin-right: 6px;
                                };
                                &:nth-child(2) {
                                    .no-wrap();
                                    flex: 1;
                                    color: #101010;
                                }
                            }
                        }
                    };
                    .delivery-address {
                        margin-top: 10px;
                    };
                    .remark-box-bottom {
                        display: flex;
                        margin-top: 10px;
                        .remark-box {
                            flex: 1;
                            width: 0;
                            display: flex;
                            margin-right: 4px;
                            >span {
                                display: inline-block;
                                font-size: 12px;
                                &:nth-child(1) {
                                    color: #9E9E9A;
                                    margin-right: 6px;
                                };
                                &:nth-child(2) {
                                    flex: 1;
                                    word-break: break-all;
                                    color: #9E9E9A;
                                }
                            }
                        };
                        .create-person {
                            flex: 1;
                            width: 0;
                            display: flex;
                            >span {
                                display: inline-block;
                                font-size: 12px;
                                &:nth-child(1) {
                                    color: #9E9E9A;
                                    margin-right: 6px;
                                };
                                &:nth-child(2) {
                                    word-break: break-all;
                                    flex: 1;
                                    color: #101010;
                                }
                            }
                        }
                    };
                }
            };
            .bottom-loading-show {
              font-size: 12px;
              color: #BEC7D1;
              width: 100%;
              text-align: center;
              line-height: 30px
            };
            .no-more-data {
              font-size: 12px;
              color: #BEC7D1;
              width: 100%;
              text-align: center;
              line-height: 30px
          }
        };
        /deep/ .van-empty {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 100%;
        }
    }
  }
}
</style>