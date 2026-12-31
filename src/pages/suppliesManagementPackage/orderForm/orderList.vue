<template>
  <div class="page-box" ref="wrapper">
    <van-loading size="35px" vertical color="#e6e6e6" v-show="loadingShow">{{ infoText }}</van-loading>
    <div class="nav">
        <van-nav-bar title="订单" left-text="返回" left-arrow @click-left="onClickLeft" @click-right="enterHistoryOrderEvent"  :border="false">
            <template #right>
                <van-icon name="underway-o" size="18" color="#fff" />
                <span class="history-span">历史</span>
            </template>
        </van-nav-bar>
    </div>
    <div class="content">
        <div class="content-box">
          <div class="status-date-box">
				<div class="status-box" ref="myElement">
					<div class="status-span" @click="orderStatusListShow = !orderStatusListShow">
						<span>{{ currentStatusText }}</span>
						<van-icon :name="orderStatusListShow ? 'arrow-down' : 'arrow-up'" color="#101010" size="16" />
					</div>
					<div class="status-list-box" v-show="orderStatusListShow">
						<div class="status-list" v-for="(item,index) in orderStatusList" @click="statusListEvent(item,index)" :key="index">
							<span :class="{'statusspanStyle': index == currentStatusIndex }">{{ item.text }}</span>
						</div>
					</div>
				</div>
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
						<div class="order-status"
						:class="{
							'staySureStyle ' : item.status == 20, 
							'stayDeliveryStyle' : item.status == 30,
                            'hasDeliveryStyle' : item.status == 40
							}"
						>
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
							<div class="create-delivery-date-left">
								<span>下单日期:</span>
								<span>{{ item.orderTime }}</span>
							</div>
						</div>
						<div class="create-delivery-date delivery-address">
                            <div class="create-delivery-date-left">
								<span>下单医院:</span>
								<span>{{ item['customerName'] ? item['customerName'] : '无' }}</span>
							</div>
							<div class="create-delivery-date-left">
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
					<div class="order-list-bottom">
						<div class="order-list-btn">
							<div class="delete-left" :class="{'btnStyle': item['outCount'] == item['totalCount']}" v-show="item.status == 30 && hasIntersection(['erp:dept-order:confirm','erp:sale-out:update-status'],userPermissionInfo['permissions'])" @click.stop="revocationSureEvent(item,index)">
								<span>撤销确认</span>
							</div>
							<div class="delete-left" v-show="item.status == 20 && hasIntersection(['erp:dept-order:confirm','erp:sale-out:update-status'],userPermissionInfo['permissions'])"  @click.stop="refuseEvent(item,index)">
								<span>拒绝订单</span>
							</div>
							<div class="edit-right" :class="{'btnStyle': item['outCount'] == item['totalCount']}" v-show="(item.status == 30 || item.status == 40) && hasIntersection(['erp:sale-out:create'],userPermissionInfo['permissions'])" @click.stop="createDeliveryOrderEvent(item,index)">
								<span>生成送货单</span>
							</div>
							<div class="edit-right" v-show="item.status == 20 && hasIntersection(['erp:sale-out:update-status','erp:dept-order:confirm'],userPermissionInfo['permissions'])" @click.stop="sureEvent(item,index)">
								<span>确认订单</span>
							</div>
						</div>
					</div>
				</div>
                <van-empty description="您还没有相关订单" v-show="isShowNoData" />
                <div v-show="bottomLoadingShow" class="bottom-loading-show">
                    加载中...
                </div>
                <div class="no-more-data" v-show="isShowNoMoreData && !loadingShow && !isShowNoData && !bottomLoadingShow">没有更多数据了!</div>
			</div>
        </div>
    </div>
    <!-- 拒绝弹框	 -->
    <div class="refuse-modal">
        <van-dialog v-model="refuseModalShow" :showConfirmButton="false">
            <div class="evaluate-model-content">
                <div class="evaluate-modal-top">
                    <span>拒绝订单</span>
                    <van-icon name="cross" color="#101010" size="20" @click="refuseModalShow = false" />
                </div>
                <div class="evaluate-modal-center">
                    <div class="evaluate-box">
                        <div class="evaluate-span">
                            <span>*</span>
                            <span>拒绝理由:</span>
                        </div>
                        <div class="evaluate-content">
                            <van-field
                                v-model="refuseReasonValue"
                                type="textarea"
                                placeholder="请输入"
                            />
                        </div>
                    </div>
                </div>
                <div class="evaluate-modal-bottom">
                    <div class="evaluate-modal-btn">
                        <div class="cancel-left" @click.stop="refuseModalCancelEvent">
                            <span>取消</span>
                        </div>
                        <div class="submit-right" @click.stop="refuseModalSubmitEvent">
                            <span>提交</span>
                        </div>
                    </div>
                </div>
            </div>
        </van-dialog>
    </div>
    <!-- 撤销确认送货单弹框	 -->
    <div class="revocation-delivery-order-modal">
        <van-dialog v-model="revocationDeliveryOrderModalShow" :showConfirmButton="false">
            <div class="evaluate-model-content">
                <div class="evaluate-modal-top">
                    <span>撤销确认</span>
                    <van-icon name="cross" color="#101010" size="20" @click="revocationDeliveryOrderModalShow = false" />
                </div>
                <div class="evaluate-modal-center">
                  <img :src="revocationInfoImage"  />
                  <div class="modal-center-content">请再次确认是否要撤销确认订单？</div>
                </div>
                <div class="evaluate-modal-bottom">
                    <div class="evaluate-modal-btn">
                        <div class="cancel-left" @click.stop="revocationDeliveryOrderModalShowCancelEvent">
                            <span>取消</span>
                        </div>
                        <div class="submit-right" @click.stop="revocationDeliveryOrderModalShowSureEvent">
                            <span>确定</span>
                        </div>
                    </div>
                </div>
            </div>
        </van-dialog>
    </div>
    <!-- 日历 --> 
    <van-calendar color="#3B9DF9" :allow-same-day="true" v-model="showCalendar" :min-date="minDate" :max-date="maxDate" :default-date="defaultDateArr" type="range" @confirm="calendarConfirm" />
  </div>
</template>
<script>
import NavBar from "@/components/NavBar"
import { mapGetters, mapMutations } from "vuex"
import { hasIntersection, throttle } from '@/common/js/utils'
import { mixinsDeviceReturn } from '@/mixins/deviceReturnFunction'
import { getPlanOrderPage, checkOrder } from '@/api/suppliesManagement/materialApplicationOrderForm.js'
import SOtime from '@/common/js/SOtime.js'
export default {
  name: "suppliesOrderList",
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
      refuseModalShow: false,
      showCalendar: false,
      revocationDeliveryOrderModalShow: false,
      revocationInfoImage: require('@/common/images/home/revocation-info-icon.png'),
      sourcePath: '',
      defaultDateArr: [],
      startDate: '',
      endDate: '',
      minDate: new Date('2025-03-16'),
      maxDate: new Date('2030-03-16'),
      currentStatusText: '全部状态',
      currentStatusIndex: 0,
      currentStatusValue: '',
      needQueryStatusList: [20,30,40],
      orderStatusListShow: false,
      refuseReasonValue: '',
      currentOrderIndex: '',
      currentOrderId: '',
      scrollTop: 0,
      orderStatusList: [
        {
            value: '',
            text: '全部状态'
		},
        {
            value: 20,
            text: '待确认'
        },
        {
            value: 30,
            text: '待送货'
        },
        {
            value: 40,
            text: '送货中'
        }
      ],
      continueQuest: true,
      orderList: [],
      fullOrderList: [],
      throttledScrollHandler: null
    }
  },

  beforeRouteLeave(to,from,next) {
    if (to.name == 'suppliesOrderDetails' || to.name == 'suppliesCreateDeliveryOrder') {
        from.meta.isBack = true
    } else {
        from.meta.isBack = false
    };
    // 移除滚动监听器
    this.removeScrollListener();
    next()
  },

  activated() {
    this.deviceReturn('/suppliesHome');  
    this.$nextTick(()=> {
        this.initScrollChange()
    });
    // 从详情页面或生成送货单页面返回
    if (this.$route.meta.isBack) {
        this.$route.meta.isBack = false;
        // 恢复页面滚动位置
        this.$nextTick(() => {
            const boxBackScroll = this.$refs['scrollBacklogTask'];
            boxBackScroll.scrollTo({
                top: this.scrollTop,
                behavior: 'smooth'
            })
        });
        // 所有需求数都出货完毕后，就不允许撤销确认和生成送货单了
        if (this.$route.query.outCount) {
            if (this.$route.query.outCount == this.$route.query.totalCount) {
                this.$set(this.fullOrderList[this.currentOrderIndex],'outCount',this.$route.query.outCount)
            }
        }
    // 从其它页面进入    
    } else {
        this.resetDataStatusEvent();
        if (this.$route.query.status) {
            if (this.$route.query.status == '待确认') {
                let temporaryMessage = this.orderStatusList.filter((item) => { return item.text == this.$route.query.status });
                let temporaryIndex = this.orderStatusList.findIndex((item) => { return item.text == this.$route.query.status });
                if (temporaryMessage.length > 0) {
                    this.needQueryStatusList = [temporaryMessage[0]['value']];
                    this.currentStatusText = temporaryMessage[0]['text'];
                    this.currentStatusValue = temporaryMessage[0]['value'];
                    this.currentStatusIndex = temporaryIndex;
                }
            }
        } else {
            this.resetStatusEvent()
        };
        this.getDateRange();
        this.getPlanOrderPageEvent({
            pageNo: this.currentPageNum,
            pageSize: this.pageSize,
            status: '',
            statusList: this.currentStatusValue === '' ? this.needQueryStatusList : [this.currentStatusValue],
            orderTime: [`${this.startDate}`,`${this.endDate}`],
            creator: '',// this.userAccount
            departmentId: this.depId
        },true)
        const el = this.$refs.myElement;
        //点击状态栏区域以外的地方时，库房列表收起
        document.addEventListener('click', (event) => {
            if (el && !el.contains(event.target)){
                this.orderStatusListShow = false;
            }
        }, false)
    }
   },

  mounted() {
  },

  beforeRouteEnter(to, from, next) {
    next(vm=>{
        vm.sourcePath = from.path;
    });
    next() 
  },

  watch: {
    refuseReasonValue: {
        handler(newVal) {
            this.$nextTick(() => {
                // 如果新值包含空格，则重新赋值为去除空格后的字符串
                if (/\s/g.test(newVal)) {
                    this.refuseReasonValue = newVal.replace(/\s/g, '')
                }
            })
        }
    }
},	

  computed: {
    ...mapGetters(["userInfo","userPermissionInfo"]),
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

    hasIntersection,

    onClickLeft () {
        this.$router.push({path: '/suppliesHome'})
    },

    // 重置数据状态
    resetDataStatusEvent () {
        this.isShowNoMoreData = false;
        this.continueQuest = true;
        this.currentPageNum = 1;
        this.throttledScrollHandler = null
    },

    // 重置订单状态
    resetStatusEvent () {
        this.isShowNoMoreData = false;
        this.needQueryStatusList = [20,30,40];
        this.currentStatusText = '全部状态';
        this.currentStatusValue = '';
        this.currentStatusIndex = 0;
    },

    // 进入历史订单事件
    enterHistoryOrderEvent () {
        this.$router.push({path: '/suppliesHistoryOrderList'})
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
                status: '',
                statusList: this.currentStatusValue === '' ? this.needQueryStatusList : [this.currentStatusValue],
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
                    return '送货中'
                    break;
            case 41:
                    return '售后中'
                    break;
            case 50:
                    return '已完成'
                    break;
        } 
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

    // 撤销生成送货单确认弹框取消事件
    revocationDeliveryOrderModalShowCancelEvent () {
      this.revocationDeliveryOrderModalShow = false;
    },

    // 撤销生成送货单确认弹框确认事件
    revocationDeliveryOrderModalShowSureEvent () {
      this.revocationDeliveryOrderModalShow = false;
      this.checkOrderEvent({
        id: this.currentOrderId,
        status: 20
      },20)
    },

    // 拒绝弹框取消事件
    refuseModalCancelEvent () {
        this.refuseModalShow = false
    },
    
    // 拒绝弹提交事件
    refuseModalSubmitEvent () {
        if (this.refuseReasonValue === '') {
            this.$toast({
                type: 'fail',
                message: '拒绝理由不能为空'
            });
            return
        };
        this.refuseModalShow = false;
        this.checkOrderEvent({
            id: this.currentOrderId ,
            status: 31,
            content: this.refuseReasonValue
        },31)
    },

    // 更新订单状态(拒绝-31、确认-30、撤销确认-20)
    checkOrderEvent(data,status) {
        this.loadingShow = true;
        this.infoText = '提交中···';
        checkOrder(data).then((res) => {
            this.infoText = '';
            this.loadingShow = false;
            if ( res && res.data.code == 0) {
                if (res.data.data) {
                    if (status == 31) {
                        this.fullOrderList.splice(this.currentOrderIndex,1);
                        if (this.fullOrderList.length == 0) {
                            this.isShowNoData = true
                        } else {
                            this.isShowNoData = false
                        }
                    } else if (status == 30) {
                        if (this.currentStatusValue === '') {
                            this.fullOrderList.forEach((item,index) => {
                                if (item.id == this.currentOrderId) {
                                    item.status = 30
                                }
                            })
                        } else {
                            this.fullOrderList.splice(this.currentOrderIndex,1);
                            if (this.fullOrderList.length == 0) {
                                this.isShowNoData = true
                            } else {
                                this.isShowNoData = false
                            }
                        }
                    } else if (status == 20) {
                         if (this.currentStatusValue === '') {
                            this.fullOrderList.forEach((item,index) => {
                                if (item.id == this.currentOrderId) {
                                    item.status = 20
                                }
                            })
                        } else {
                            this.fullOrderList.splice(this.currentOrderIndex,1);
                            if (this.fullOrderList.length == 0) {
                                this.isShowNoData = true
                            } else {
                                this.isShowNoData = false
                            }
                        }
                    };
                    this.$toast({
                        type: 'success',
                        message: '提交成功!'
                    })
                } else {
                    this.$dialog.alert({
                      message: `${res.data.msg}`,
                      closeOnPopstate: true
                    }).then(() => {})
                }
            } else {
               this.$dialog.alert({
                    message: `${res.data.msg}`,
                    closeOnPopstate: true
                }).then(() => {})
            }
        })
        .catch((err) => {
            this.infoText = '';
            this.loadingShow = false;
            this.$dialog.alert({
                message: `${err}`,
                closeOnPopstate: true
            }).then(() => {})
        })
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
                }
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
            status: '',
            statusList: this.currentStatusValue === '' ? this.needQueryStatusList : [this.currentStatusValue],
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
    
    // 订单状态列表点击事件
    statusListEvent(item,index) {
        this.currentStatusText = item.text;
        this.currentStatusValue = item.value,
        this.currentStatusIndex = index;
        this.orderStatusListShow = false;
        this.currentPageNum = 1;
        this.needQueryStatusList = [20,30,40];
        this.continueQuest = false;
        this.getPlanOrderPageEvent({
            pageNo: this.currentPageNum,
            pageSize: this.pageSize,
            status: '',
            statusList: this.currentStatusValue === '' ? this.needQueryStatusList : [this.currentStatusValue],
            orderTime: [`${this.startDate}`,`${this.endDate}`],
            creator: '', // this.userAccount
            departmentId: this.depId
        },true)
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
    
    // 撤销确认订单事件
    revocationSureEvent(item,index) {
        if (item['outCount'] == item['totalCount']) {
            return
        };
        this.currentOrderIndex = index;
        this.currentOrderId = item['id'];
        this.revocationDeliveryOrderModalShow = true;
    },
    
    // 生成送货单事件
    createDeliveryOrderEvent(item,index) {
        if (item['outCount'] == item['totalCount']) {
            return
        };
        this.currentOrderIndex = index;
        this.currentOrderId = item['id'];
        this.$router.push({
            path: '/suppliesCreateDeliveryOrder', 
            query: {
                orderId: item.id
            }
        })
    },

    // 拒绝订单事件
    refuseEvent(item,index) {
        this.currentOrderIndex = index;
        this.currentOrderId = item['id'];
        this.refuseReasonValue = '';
        this.refuseModalShow = true 
    },

    // 确认订单事件
    sureEvent(item,index) {
        this.currentOrderIndex = index;
        this.currentOrderId = item['id'];
        this.checkOrderEvent({
            id: this.currentOrderId ,
            status: 30
        },30)
    }
  }
};
</script>
<style lang='less' scoped>
@import "~@/common/stylus/variable.less";
@import "~@/common/stylus/mixin.less";
@import "~@/common/stylus/modifyUi.less";
.page-box {
  .content-wrapper();
   .refuse-modal {
        /deep/ .van-dialog {
            border-top-left-radius: 4px !important;
            border-top-right-radius: 4px !important;
            border-bottom-left-radius: 4px !important;
            border-bottom-right-radius: 4px !important;
            .van-dialog__content {
                .evaluate-model-content {
                    width: 100%;
                    .evaluate-modal-top {
                        height: 37px;
                        display: flex;
                        align-items: center;
                        justify-content: space-between;
                        padding: 0 10px;
                        box-sizing: border-box;
                        background: #F6F9FB;
                        >span {
                            font-size: 14px;
                            color: #101010;
                        }
                    };
                    .evaluate-modal-center {
                        padding: 10px 40px;
                        box-sizing: border-box;
                        .evaluate-box {
                            display: flex;
                            flex-direction: column;
                            .evaluate-span {
                                margin-bottom: 10px;
                                >span {
                                   font-size: 14px;
                                   color: #101010;
                                    &:nth-child(1) {
                                        color: red !important;
                                    };
                                }
                            };
                            .evaluate-content {
                                flex: 1;
                                border: 1px solid #888888;
                                .van-cell {
                                    padding: 6px !important;
                                }
                            }
                        }
                    };
                    .evaluate-modal-bottom {
                        padding: 15px 70px;
                        box-sizing: border-box;
                        display: flex;
                        align-items: center;
                        .evaluate-modal-btn {
                            width: 100%;
                            display: flex;
                            align-items: center;
                            justify-content: space-between;
                            .cancel-left {
                                width: 74px;
                                height: 28px;
                                display: flex;
                                align-items: center;
                                justify-content: center;
                                border: 1px solid #BBBBBB;
                                box-sizing: border-box;
                                border-radius: 5px;
                                >span {
                                    font-size: 12px;
                                    color: #BBBBBB;
                                }
                            };
                            .submit-right {
                                width: 74px;
                                height: 28px;
                                display: flex;
                                align-items: center;
                                justify-content: center;
                                background: #3B9DF9;
                                border-radius: 5px;
                                >span {
                                    font-size: 12px;
                                    color: #fff
                                }
                            }
                        }
                    }
                }
            }
        }
    };
    .revocation-delivery-order-modal {
      /deep/ .van-dialog {
          border-top-left-radius: 4px !important;
          border-top-right-radius: 4px !important;
          border-bottom-left-radius: 4px !important;
          border-bottom-right-radius: 4px !important;
          .van-dialog__content {
              .evaluate-model-content {
                  width: 100%;
                  .evaluate-modal-top {
                      height: 37px;
                      display: flex;
                      align-items: center;
                      justify-content: space-between;
                      padding: 0 10px;
                      box-sizing: border-box;
                      background: #F6F9FB;
                      >span {
                          font-size: 14px;
                          color: #101010;
                      }
                  };
                  .evaluate-modal-center {
                      padding: 20px 40px;
                      box-sizing: border-box;
                      display: flex;
                      flex-direction: column;
                      justify-content: center;
                      align-items: center;
                      >img {
                        width: 70px;
                        height: 70px;
                      };
                     .modal-center-content {
                       margin-top: 20px;
                       font-size: 14px;
                       color: #101010;
                     }
                  };
                  .evaluate-modal-bottom {
                      padding: 15px 70px;
                      box-sizing: border-box;
                      display: flex;
                      align-items: center;
                      .evaluate-modal-btn {
                          width: 100%;
                          display: flex;
                          align-items: center;
                          justify-content: space-between;
                          .cancel-left {
                              width: 74px;
                              height: 28px;
                              display: flex;
                              align-items: center;
                              justify-content: center;
                              border: 1px solid #BBBBBB;
                              box-sizing: border-box;
                              border-radius: 5px;
                              >span {
                                  font-size: 12px;
                                  color: #BBBBBB;
                              }
                          };
                          .submit-right {
                              width: 74px;
                              height: 28px;
                              display: flex;
                              align-items: center;
                              justify-content: center;
                              background: #3B9DF9;
                              border-radius: 5px;
                              >span {
                                  font-size: 12px;
                                  color: #fff
                              }
                          }
                      }
                  }
              }
          }
      }
  };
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
            justify-content: space-between;
            margin-top: 10px;
            padding: 0 4px;
            box-sizing: border-box;
            .status-box {
                width: 70px;
                margin-right: 20px;
                position: relative;
                .status-span {
                    display: flex;
                    align-items: center;
                    justify-content: space-between;
                    >span {
                        margin-right: 4px;
                        font-size: 12px;
                        color: #101010;
                        flex: 1;
                        .no-wrap();
                    }
                };
                .status-list-box {
                    width: 70px;
                    background: #fff;
                    position: absolute;
                    left: 0;
                    top: 20px;
                    max-height: 160px;
                    overflow: auto;
                    z-index: 10;
                    .status-list {
                        height: 30px;
                        width: 70px;
                        display: flex;
                        align-items: center;
                        >span {
                            font-size: 12px;
                            color: #101010
                        };
                        .statusspanStyle {
                            color: #3B9DF9 !important;
                        }
                    }
                }
            };
            .data-box {
                width: 0;
                display: flex;
                align-items: center;
                flex: 1;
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
                        border-radius: 4px;
                        >span {
                            font-size: 14px;
                        }
                    };
                    .staySureStyle {
                        background: rgba(232,203,81,0.16) !important;
                        color: #E8CB51 !important;
                    };
                    .stayDeliveryStyle {
                        background: #E7F3FE !important;
                        color: #3B9DF9 !important;
                    };
                    .hasDeliveryStyle {
                        background: #E6E9FA !important;
                        color: #8D97E7 !important;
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
                    .remark-box-bottom {
                        display: flex;
                        margin-top: 10px;
                        .remark-box {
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
                    .delivery-address {
                        margin-top: 10px;
                    }
                };
                .order-list-bottom {
                    display: flex;
                    align-items: center;
                    justify-content: flex-end;
                    .order-list-btn {
                        display: flex;
                        align-items: center;
                        .delete-left {
                                padding: 0 6px;
                                height: 28px;
                                display: flex;
                                align-items: center;
                                justify-content: center;
                                border: 1px solid #E86F50;
                                box-sizing: border-box;
                                border-radius: 4px;
                                margin-right: 10px;
                                >span {
                                    font-size: 12px;
                                    color: #E86F50
                                }
                        };
                        .edit-right {
                                padding: 0 6px;
                                height: 28px;
                                display: flex;
                                align-items: center;
                                justify-content: center;
                                background: #3B9DF9;
                                border-radius: 4px;
                                margin-right: 10px;
                                >span {
                                    font-size: 12px;
                                    color: #fff
                                }
                        };
                        .btnStyle {
                            display: none !important;
                        }
                    }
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
}
</style>