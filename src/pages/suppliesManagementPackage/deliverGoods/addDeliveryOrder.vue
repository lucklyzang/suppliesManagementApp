<template>
  <div class="page-box" ref="wrapper">
    <van-loading size="35px" vertical color="#e6e6e6" v-show="loadingShow">{{ infoText }}</van-loading>
    <div class="nav">
        <van-nav-bar title="新增送货单" left-text="返回" left-arrow @click-left="onClickLeft"  :border="false">
        </van-nav-bar>
    </div>
    <div class="content">
      <div class="content-box">
        <div class="relevance-order-box">
          <div class="relevance-order-left">
            <span>*</span>
            <span>关联订单:</span>
          </div>
          <div class="relevance-order-center" @click="openProductPopupEvent">
            {{ orderNo === '' ? '请选择' : orderNo }}
          </div>
          <div class="relevance-order-right" @click="searchEvent">
            <van-icon name="search" color="#fff" size="22" />
          </div>
        </div>
        <div class="shipment-warehouse-box">
          <div class="shipment-warehouse-left">
            <span>*</span>
            <span>出货仓库:</span>
          </div>
          <div class="shipment-warehouse-right" ref="myElement">
            <div class="shipment-warehouse-span" @click="shipmentWarehouseListShow = !shipmentWarehouseListShow">
              <span>{{ currentShipmentWarehouseText }}</span>
              <van-icon :name="shipmentWarehouseListShow ? 'arrow-down' : 'arrow-up'" color="#101010" size="16" />
            </div>
            <div class="shipment-warehouse-list-box" v-show="shipmentWarehouseListShow">
              <div class="shipment-warehouse-list" v-for="(item,index) in shipmentWarehouseListList" @click="shipmentWarehouseListEvent(item,index)" :key="index">
                <span :class="{'shipmentWarehouseSpanStyle': index === currentShipmentWarehouseIndex }">{{ item.name }}</span>
              </div>
            </div>
				  </div>
        </div>
        <div class="arrival-date-box">
          <div class="arrival-date-left">
            <span>要求送货日期:</span>
          </div>
          <div class="arrival-date-right" @click="arrivalDateShow = !arrivalDateShow">
            <span>{{ arrivalDate }}</span>
            <van-icon name="notes-o" color="#CACACA" size="20" />
          </div>
        </div>
        <div class="remark-box">
          <div class="remark-span">
              <span>备注:</span>
          </div>
          <div class="remark-content">
              <van-field
                v-model="remarkValue"
                type="textarea"
                placeholder="请输入"
              />
          </div>
        </div>
         <div class="content-top">
          <div class="content-top-left">
            <span>产品清单</span>
          </div>
			  </div>
        <div class="content-center">
          <div class="empty-info" v-if="materialList.length == 0">
            <van-empty description="暂无可送货产品" />
          </div>
          <div class="product-list" v-for="(item,index) in materialList" :key="item.productName">
            <div class="product-left">
              <img :src="item['images'] && item['images'].length > 0 ? item['images'] : productDefaultImage" />
            </div>
            <div class="product-center">
              <div class="product-name">
                <span>
                  {{ item.productName }}
                </span>
              </div>
              <div class="product-specification">
                <div class="product-specification-left">
                  <span>
                    {{ item.productStandard ? item.productStandard : '无' }}
                  </span>
                </div>
              </div>
            </div>
            <div class="product-number-message">
              <div class="product-count-number">
                <span>原数量:</span>
                <span>{{ formatCount(item.count) }}</span>
              </div>
              <div class="product-out-count-number">
                <span>已送数量:</span>
                <span>{{ formatCount(item.outCount) }}</span>
              </div>
            </div>
            <div class="product-right">
              <div class="product-number-box">
                <van-stepper v-model="item.inputCount" @change="function(val){productNumberBoxChange(item,index,val)}" integer min="0" :max="Number(item['count'])-Number(item['outCount'])" />
              </div>
            </div>
            <div class="product-unit-name">
              <span>{{ item.productUnitName }}</span>
            </div>
          </div>
        </div>
        <div class="total-prices">
          <div class="total-prices-right">
            <span>总数量:</span>
            <span>{{ `${formatCount(allCount)}` }}</span>
          </div>
        </div>
      </div>
      <div class="btn-box">
            <div class="btn-left" @click="quitEvent">
                <span>取消</span>
            </div>
            <div class="btn-right" @click="submitEvent">
                <span>提交</span>
            </div>
      </div>
    </div>
    <!-- 确定生成送货单弹框	 -->
    <div class="create-delivery-order-modal">
        <van-dialog v-model="createDeliveryOrderModalShow" :showConfirmButton="false">
            <div class="evaluate-model-content">
                <div class="evaluate-modal-top">
                    <span></span>
                    <van-icon name="cross" color="#101010" size="20" @click="createDeliveryOrderModalShow = false" />
                </div>
                <div class="evaluate-modal-center">
                   <div class="modal-center-title">
                    确定要生成送货单吗？
                   </div>
                   <div class="modal-center-content">
                     <span>
                      订单号不变，选中的物品生成新的送货单,
                     </span>
                   </div>
                   <div class="modal-center-other">
                    您可以在“送货”列表中查看该送货单。
                   </div>
                   <div class="modal-center-info">
                    您可以继续生成新的送货单
                   </div>
                </div>
                <div class="evaluate-modal-bottom">
                    <div class="evaluate-modal-btn">
                        <div class="cancel-left" @click.stop="createDeliveryOrderModalShowCancelEvent">
                            <span>取消</span>
                        </div>
                        <div class="submit-right" @click.stop="createDeliveryOrderModalShowSubmitEvent">
                            <span>生成</span>
                        </div>
                    </div>
                </div>
            </div>
        </van-dialog>
    </div>
    <!-- 选择产品弹框 -->
    <div class="choose-product-box">
      <van-popup v-model="chooseProductShow" round position="bottom" :style="{ height: '55%' }">
        <div class="content-box">
          <div class="content-top">
            <div class="input-box">
              <van-field v-model="orderValue" placeholder="请输入订单号" />
              <div class="search-box" @click="orderValueChangeEvent">
                <van-icon name="search" color="#bbbbbb" size="24" />
              </div>
            </div>
            <div class="close-box" @click="chooseProductShow = false">
              <van-icon name="cross" color="#101010" size="24" />
            </div>
          </div>
          <div class="content-center"> 
            <div class="product-title">
              <div class="order-number">
                订单号
              </div>
              <div class="product-message">
                产品信息
              </div>
            </div>
            <div class="product-list-box" ref="scrollBacklogTask">
              <div class="order-list" v-for="(item,index) in fullOrderList" :key="index" @click="orderItemEvent(item,index)">
                <div class="image-box">
                  <img :src="item['id'] === selectedValue ? selectedImage : noSelectedImage" />
                </div>
                <div class="order-number">
                  {{ item.no }}
                </div>
                <div class="product-message">
                  {{ extractProductInventoryMessage(item['items']) }}
                </div>
              </div>
              <van-empty description="您还没有相关订单" v-show="isShowNoData" />
              <div v-show="bottomLoadingShow" class="bottom-loading-show">
                  加载中...
              </div>
              <div class="no-more-data" v-show="isShowNoMoreData && !loadingShow && !isShowNoData">没有更多数据了!</div>
            </div>
          </div>
          <div class="content-bottom">
            <div class="btn-left" @click="chooseProductShow = false">
                <span>取消</span>
            </div>
            <div class="btn-right" @click="chooseProductSureEvent">
                <span>确定</span>
            </div>
          </div>
        </div>
      </van-popup>
    </div>
    <!-- 到货日期选择器 -->
    <van-popup v-model="arrivalDateShow" position="bottom" :style="{ height: '40%' }">
       <van-datetime-picker
        v-model="currentDate"
        type="date"
        @cancel="arrivalDateShow = false"
        @confirm="arrivalDateSureEvent"
      />
    </van-popup>
  </div>
</template>
<script>
import NavBar from "@/components/NavBar";
import { mapGetters, mapMutations } from "vuex";
import {mixinsDeviceReturn} from '@/mixins/deviceReturnFunction'
import { getPlanOrder, getwarehouseInfo, getPlanOrderPage, createSaleOut } from '@/api/suppliesManagement/materialApplicationOrderForm.js'
import SOtime from '@/common/js/SOtime.js'
import _ from 'lodash'
export default {
  name: "suppliesAddDeliveryOrder",
  components: {
    NavBar
  },
  mixins:[mixinsDeviceReturn],
  data() {
    return {
      loadingShow: false,
      infoText: '生成中···',
      bottomLoadingShow: false,
      isShowNoData: false,
      isShowNoMoreData: false,
      currentPageNum: 1,
      pageSize: 20,
      orderValue: '',
      allCount: 0,
      totalCount: 0,
      chooseProductShow: false,
      createDeliveryOrderModalShow: false,
      minDate: new Date(),
      isExceedStockQuantity: false,
      shipmentWarehouseListShow: false,
      currentShipmentWarehouseText: '请选择',
      arrivalDateShow: false,
      arrivalDate: SOtime.time8(new Date().getTime(),true),
      currentDate: new Date(),
      currentShipmentWarehouseIndex: '',
      currentShipmentWarehouseValue: '',
      shipmentWarehouseListList:[],
      remarkValue: '',
      noSelectedImage: require('@/common/images/home/no-selected.png'),
      selectedImage: require("@/common/images/home/selected.png"),
      productDefaultImage: require('@/common/images/home/revocation-info-icon.png'),
      orderId: '',
      orderNo: '',
      temporaryOrderNo: '',
      temporaryOrderId: '',
      chooseMaterialList: [],
      orderMessage: {},
      materialList: [],
      eventTime: 0,
      selectedValue: '',
      orderList: [],
      fullOrderList: [],
      temporaryFullOrderList: []
    }
  },

  mounted() {
    this.parallelFunction();
    this.getPlanOrderPageEvent({
      pageNo: this.currentPageNum,
      pageSize: this.pageSize,
      orderTime: [],
      creator: '',
      departmentId: this.depId,
      outEnable: true
    },true);
    // 控制设备物理返回按键
    this.deviceReturn('/suppliesDeliverGoodsList');
    // this.parallelFunction();
    const el = this.$refs.myElement;
    //点击状态栏区域以外的地方时，库房列表收起
    document.addEventListener('click', (event) => {
        if (el && !el.contains(event.target)){
            this.shipmentWarehouseListShow = false;
        }
    }, false)
  },

  beforeRouteEnter(to, from, next) {
    next() 
  },

  watch: { 
      materialList: {
        handler(newVal, oldVal) {
          if (newVal.length > 0) {
            if (Number(newVal[0]['inputCount']) > Number(newVal[0]['count']) - Number(newVal[0]['outCount'])) {
              this.isExceedStockQuantity = true;
            } else {
              this.isExceedStockQuantity = false;
            }
          }	
        },
        deep: true,
        immediate: true
    },
    remarkValue: {
      handler(newVal) {
          this.$nextTick(() => {
              // 如果新值包含空格，则重新赋值为去除空格后的字符串
              if (/\s/g.test(newVal)) {
                  this.remarkValue = newVal.replace(/\s/g, '')
              }
          })
      }
    },
    orderValue: {
      handler(newVal) {
          this.$nextTick(() => {
              // 如果新值包含空格，则重新赋值为去除空格后的字符串
              if (/\s/g.test(newVal)) {
                  this.orderValue = newVal.replace(/\s/g, '')
              }
          })
      }
    }
  },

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
      this.$router.push({
        path: '/suppliesDeliverGoodsList'
      })
    },
    
    // 初始化送货日期
    getArrivalDate() {
      this.arrivalDate = SOtime.time8(new Date(this.orderMessage['confirmTime']).getTime(),true);
      this.currentDate = new Date(this.orderMessage['confirmTime'])
    },

    // 搜索事件
    searchEvent () {
      if (this.orderNo === '') {
        this.$toast({
          type: 'fail',
          message: '请选择关联订单!'
        });
        return 
      };
      this.getPlanOrderEvent()
    },

    // 订单号输入框值变化事件
    orderValueChangeEvent () {
      if (this.orderValue === '') {
        this.fullOrderList = this.temporaryFullOrderList;
        if (this.fullOrderList.length == 0) {
          this.isShowNoData = true
        } else {
          this.isShowNoData = false
        }
        return;
      };  
      this.fullOrderList = this.temporaryFullOrderList.filter((item) => { return item.no.indexOf(this.orderValue) != -1});
      if (this.fullOrderList.length == 0) {
        this.isShowNoData = true
      } else {
        this.isShowNoData = false
      }
    },

    // 求和函数(计算所有添加产品总数量)
    reduceTotal() {
        let targetMsg = this.materialList.filter((item) => {
          return item.inputCount > 0
        });
        this.allCount = targetMsg.reduce((accumulator, currentValue) => {
          return accumulator + currentValue.inputCount
        }, 0)
    },

    // 金额保留三位小数，返回数字类型，修复精度问题
    formatPrice(num) {
        const resultNum = Number(num);
        if (typeof resultNum !== 'number' || isNaN(resultNum)) return "0.000";
            const value = Math.round(resultNum * 1000) / 1000;
            return value.toFixed(3);
    },

    // 数量保留二位小数，返回数字类型，修复精度问题
    formatCount(num) {
        const resultNum = Number(num);
        if (typeof resultNum !== 'number' || isNaN(resultNum)) return "0.00";
            const value = Math.round(resultNum * 100) / 100;
            return value.toFixed(2);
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

     // 事件列表注册滚动事件
     initScrollChange () {
      let boxBackScroll = this.$refs['scrollBacklogTask'];
      boxBackScroll.addEventListener('scroll',this.eventListLoadMore,true)
    },

    // 产品项点击事件
    orderItemEvent (item,index) {
      this.selectedValue = item.id;
      this.temporaryOrderNo = item.no;
      this.temporaryOrderId = item.id;
    },

    // 事件列表加载事件
    eventListLoadMore () {
      let boxBackScroll = this.$refs['scrollBacklogTask'];
      this.scrollTop = boxBackScroll.scrollTop;
      if (Math.ceil(boxBackScroll.scrollTop) + boxBackScroll.offsetHeight >= boxBackScroll.scrollHeight) {
        // 点击筛选确定后，不加载数据
        if (this.eventTime) {return};
        this.eventTime = 1;
        this.timeTwo = setTimeout(() => {
          let totalPage = Math.ceil(this.totalCount/this.pageSize);
          if (this.currentPageNum >= totalPage) {
           this.isShowNoMoreData = true;
          } else {
            this.isShowNoMoreData = false;
            this.currentPageNum = this.currentPageNum + 1;
            this.getPlanOrderPageEvent({
                pageNo: this.currentPageNum,
                pageSize: this.pageSize,
                orderTime: [],
                creator: '',
                departmentId: this.depId,
                outEnable: true
            },false)
          };
          this.eventTime = 0;
        },300)
      }
    },

    // 打开产品弹框事件
    openProductPopupEvent () {
      this.orderValue = '';
      this.selectedValue = this.orderId;
      this.fullOrderList = this.temporaryFullOrderList;
      this.chooseProductShow = true;
      this.$nextTick(()=> {
        this.initScrollChange()
      })
    },

    // 选择产品弹框确定事件
    chooseProductSureEvent () {
      this.orderNo = this.temporaryOrderNo;
      this.orderId = this.temporaryOrderId;
      // 重置之前关联订单下的送货产品列表
      this.orderMessage = {};
      this.materialList = [];
      this.arrivalDate = SOtime.time8(new Date().getTime(),true);
      this.currentDate = new Date();
      this.remarkValue = '';
      this.reduceTotal();
      this.chooseProductShow = false;
    },

    // 产品步进器change事件
    productNumberBoxChange(item,index,val) {
      this.$set(this.materialList[index],'inputCount',val);
      this.reduceTotal();
    },

    // 确定生成送货单弹框取消事件
    createDeliveryOrderModalShowCancelEvent () {
      this.createDeliveryOrderModalShow = false;
    },

    // 确定生成送货单弹框确定事件
    createDeliveryOrderModalShowSubmitEvent () {
      this.createDeliveryOrderModalShow = false;
      let deliveryOrderList = [];
      let temporaryMaterialList = this.materialList.filter((item) => { return Number(item.inputCount) > 0 });
      for (let item of temporaryMaterialList) {
        deliveryOrderList.push({
          orderItemId: item.id, //销售订单项编号
          warehouseId: this.currentShipmentWarehouseValue, // 仓库编号
          productId: item.productId, // 产品编号
          productUnitId: item.productUnitId, // 产品单位编号
          productPrice: item.productPrice, // 产品单价
          count: item.inputCount, // 产品数量
          taxPercent: item.taxPercent, // 税率，百分比
          remark: item.remark //备注
        }) 
      };
      this.createSaleOutEvent({
        orderId: Number(this.orderId), //销售订单编号
        requestTime: new Date(this.arrivalDate).getTime(), //出库时间
        remark: this.remarkValue, //备注
        items: deliveryOrderList
      })
    },

    // 取消事件
    quitEvent() {
      this.onClickLeft()
    },

    // 提交事件
    submitEvent() {
      if (this.orderNo == '') {
        this.$toast({
          type: 'fail',
          message: '请选择关联订单!'
        });
        return 
      };
      if (this.currentShipmentWarehouseText == '请选择') {
        this.$toast({
          type: 'fail',
          message: '请选择出货仓库!'
        });
        return 
      };
      // 所有产品提交数量都为0时，禁止提交
      let isCanSubmit = this.materialList.every((item)=>{ return item.inputCount == 0 });
      if (isCanSubmit) {
        this.$toast({
          type: 'fail',
          message: '送货数量不能为0!'
        });
        return 
      };
      if (this.isExceedStockQuantity) {
        this.$toast({
          type: 'fail',
          message: '送货数量不能超过剩余需求数量!'
        });
        return 
      };
      this.createDeliveryOrderModalShow = true
    },

    // 生成送货单事件
    createSaleOutEvent(data) {
      this.loadingShow = true;
      this.infoText = '提交中···';
      createSaleOut(data).then((res) => {
          this.loadingShow = false;
          this.infoText = '';
          if ( res && res.data.code == 0) {
            this.quitEvent()
          } else {
            this.$dialog.alert({
              message: `${res.data.msg}`,
              closeOnPopstate: true
            }).then(() => {})
          }
      })
      .catch((err) => {
          this.loadingShow = false;
          this.infoText = '';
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
            this.temporaryFullOrderList = [];
            this.loadingShow = true;
            this.infoText = '加载中···';
            this.bottomLoadingShow = false;
        } else {
            this.loadingShow = false;
            this.infoText = '';
            this.bottomLoadingShow = true;
        };
        getPlanOrderPage(data).then((res) => {
            if ( res && res.data.code == 0) {
                this.orderList = res.data.data.list;
                this.totalCount = res.data.data.total;
                this.orderList.forEach((item)=>{
                    item.createTime = item.createTime ? SOtime.time3(item.createTime) : '';
                    item.orderTime = item.orderTime ? SOtime.time8(item.orderTime) : ''
                });
                this.fullOrderList = this.fullOrderList.concat(this.orderList);
                this.temporaryFullOrderList = this.fullOrderList;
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
            if (flag) {
                this.loadingShow = false;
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

    // 查询订单详情
    getPlanOrderEvent() {
      this.loadingShow = true;
      this.infoText = '查询中···';
      this.orderMessage = {};
      getPlanOrder(this.orderId).then((res) => {
          this.loadingShow = false;
          this.infoText = '';
          if ( res && res.data.code == 0) {
              this.orderMessage = res.data.data;
              // 只展示剩余出货量不为0的产品
              this.materialList = _.cloneDeep(this.orderMessage['items'].filter((item) => { return Number(item['count']) - Number(item['outCount']) > 0 }));
              this.materialList.forEach((item,index) => {
                this.$set(this.materialList[index],'inputCount',Number(item['count'])-Number(item['outCount']));
              });
              this.reduceTotal();
              if (this.materialList.length > 0) {
                this.remarkValue = this.orderMessage['remark'] ? this.orderMessage['remark'] : '';
                this.getArrivalDate()
              }
          } else {
            this.$dialog.alert({
              message: `${res.data.msg}`,
              closeOnPopstate: true
            }).then(() => {})
          }
      })
      .catch((err) => {
        this.loadingShow = false;
        this.infoText = '';
        this.$dialog.alert({
          message: `${err}`,
          closeOnPopstate: true
        }).then(() => {})
      })
    },

    // 查询订单列表
    getOrderListEvent() {
      return new Promise((resolve,reject) => {
        getwarehouseInfo().then((res) => {
            this.loadingShow = false;
            this.infoText = '';
            if ( res && res.data.code == 0) {
              resolve(res.data.data);
            } else {
              reject(res.data.msg);
              this.$dialog.alert({
                message: `${res.data.msg}`,
                closeOnPopstate: true
              }).then(() => {})
            }
        })
        .catch((err) => {
          reject(err)
        })
      })
    },

    // 查询仓库列表
    getWarehouseInfoEvent() {
      return new Promise((resolve,reject) => {
        getwarehouseInfo().then((res) => {
            this.loadingShow = false;
            this.infoText = '';
            if ( res && res.data.code == 0) {
              resolve(res.data.data);
            } else {
              reject(res.data.msg);
              this.$dialog.alert({
                message: `${res.data.msg}`,
                closeOnPopstate: true
              }).then(() => {})
            }
        })
        .catch((err) => {
          reject(err)
        })
      })
    },


    // 并行查询仓库列表
	  parallelFunction () {
        this.loadingShow = false;
        this.infoText = '加载中···';
        Promise.all([this.getWarehouseInfoEvent()])
        .then((res) => {
            this.loadingShow = false;
            this.infoText = '';
            if (res && res.length > 0) {
                this.orderMessage = {};
                this.shipmentWarehouseListList = [];
                let [item1] = res;
                if (item1) {
                  this.shipmentWarehouseListList = item1;
                }
            }
        })
        .catch((err) => {
            this.loadingShow = false;
            this.infoText = '';
            this.$dialog.alert({
              message: `${err}`,
              closeOnPopstate: true
            }).then(() => {})
        })
    },

    // 仓库列表点击事件
    shipmentWarehouseListEvent(item,index) {
      this.currentShipmentWarehouseText = item.name;
      this.currentShipmentWarehouseValue = item.id,
      this.currentShipmentWarehouseIndex = index;
      this.shipmentWarehouseListShow = false;
    },

    // 到货日期选择框确认事件
    arrivalDateSureEvent (value) {
      this.arrivalDateShow = false;
      this.arrivalDate = SOtime.time8(new Date(value).getTime(),true);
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
  .choose-product-box {
    /deep/ .van-popup {
      .content-box {
        height: 100%;
        padding: 14px 8px 20px 8px;
        box-sizing: border-box;
        display: flex;
        flex-direction: column;
        .content-top {
          height: 54px;
          width: 98%;
          margin: 0 auto;
          position: relative;
          border-bottom: 1px solid #BBBBBB;
          .input-box {
            width: 85%;
            display: flex;
            height: 40px;
            border-radius: 4px;
            border: 1px solid #BBBBBB;
          .van-cell {
            flex: 1;
            font-size: 14px !important;
            color: #101010 !important;
           };
          .van-field__control {
              &::-webkit-input-placeholder {
                color: #101010 !important;
                font-size: 14px !important;
              }
              &::-moz-placeholder {
                color: #101010 !important;
                font-size: 14px !important;
              }
              &:-ms-input-placeholder {
                color: #101010 !important;
                font-size: 14px !important;
              }
              &::placeholder {
                color: #101010 !important;
                font-size: 14px !important;
              }
            }
            .search-box {
              width: 55px;
              height: 40px;
              display: flex;
              align-items: center;
              border-left: 2px solid #BBBBBB;
              justify-content: center
            }
          };
          .close-box {
            position: absolute;
            top: 0;
            right: 0;
          }
        };
        .content-center {
          flex: 1;
          height: 0;
          display: flex;
          flex-direction: column;
          .product-title {
            height: 30px;
            padding-left: 26px;
            box-sizing: border-box;
            display: flex;
            align-items: center;
            font-size: 14px;
            color: #101010;
            margin-bottom: 10px;
            .order-number {
              width: 30%;
              margin-right: 10px;
            };
            .product-message {
              flex: 1;
            }
          };
          .product-list-box {
            flex: 1;
            overflow: auto;
            .order-list {
              display: flex;
              align-items: center;
              font-size: 14px;
              color: #101010;
              margin-bottom: 20px;
              padding-left: 20px;
              box-sizing: border-box;
              position: relative;
              .image-box {
                width: 15px;
                height: 15px;
                position: absolute;
                left: 0;
                top: 50%;
                transform: translateY(-50%);
                >img {
                  width: 100%;
                  height: 100%;
                }
              }
              .order-number {
                width: 30%;
                margin: 0 6px;
                overflow-x: auto;
					      white-space: nowrap;
              };
              .product-message {
                flex: 1;
                overflow-x: auto;
					      white-space: nowrap;
              };
              &:last-child {
                margin-bottom: 0 !important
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
        };
        .content-bottom {
          height: 60px;
          padding: 0 14px;
          box-sizing: border-box;
          display: flex;
          align-items: center;
          justify-content: space-between;
          .btn-left {
            width: 40%;
            height: 32px;
            border: 1px solid #3B9DF9;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 4px;
            >span {
            font-size: 12px;
            color: #3B9DF9;
            }
          };
          .btn-right {
            width: 40%;
            height: 32px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 4px;
            background: #3B9DF9;
            >span {
              font-size: 12px;
              color: #fff;
            }
          }
        }
      }
    }
  }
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
      .van-nav-bar__title {
        color: #fff !important;
        font-size: 16px !important;
      }
  }
  };
   .create-delivery-order-modal {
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
                     .modal-center-title {
                       text-align: center;
                       font-size: 14px;
                       color: #101010;
                     };
                     .modal-center-content {
                       margin: 20px 0;
                       word-break: break-all;
                       >span {
                        font-size: 12px;
                        color: #989999;
                        &:nth-child(2) {
                          margin-left: 4px;
                          color: red;
                        }
                       }
                     };
                     .modal-center-other {
                        margin-bottom: 20px;
                        word-break: break-all;
                       font-size: 12px;
                       color: #989999;
                     };
                     .modal-center-info {
                       word-break: break-all;
                       font-size: 12px;
                       color: #989999;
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
        padding:  0 6px;
        overflow: auto;
        height: 0;
      .content-top {
			 height: 40px;
			 padding: 0 10px;
			 box-sizing: border-box;
			 display: flex;
			 align-items: center;
			 justify-content: space-between;
			 .content-top-left {
				 >span {
					font-size: 14px;
					color: #777575; 
				 }
			 }
		 };
		 .content-center {
			 width: 100%;
			 flex: 1;
			 margin: 0 auto;
			 border-radius: 6px;
			 background: #F0F2FE;
			 overflow: auto;
			 position: relative;
      /deep/ .van-empty {
        width: 100%;
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%,-50%)
      };
			 .product-list {
				 padding: 10px 0;
         width: 98%;
         margin: 0 auto;
				 box-sizing: border-box;
				 border-bottom: 1px solid #BBBBBB;
				 display: flex;
				 align-items: center;
				 .product-left {
					 margin-right: 10px;
					 img {
						 width: 54px;
						 height: 54px;
					 }
				 };
				 .product-center {
					 flex: 1;
					 overflow-x: auto;
					 white-space: nowrap;
           margin-right: 4px;
           height: 40px;
           display: flex;
           flex-direction: column;
           justify-content: space-between;
					 .product-name {
						 overflow-x: auto;
						 white-space: nowrap;
						 margin-bottom: 10px;
						 >span {
							 width: 100%;
							 display: inline-block;
							 font-size: 14px;
							 color: #3B9DF9;
						 }
					 };
					 .product-specification {
             display: flex;
						 overflow-x: auto;
						 white-space: nowrap;
						 .product-specification-left {
							 >span {
								 font-size: 12px;
								 color: #777575;
							 }
						 }
					 }
				 };
         .product-number-message {
          width: 75px;
          margin-right: 4px;
          height: 40px;
          display: flex;
          flex-direction: column;
          justify-content: space-between;
          .product-count-number {
            overflow-x: auto;
						white-space: nowrap;
					  margin-bottom: 10px;
            >span {
              font-size: 10px;
							color: #101010;
              &:first-child {
                margin-right: 2px;
              }
            }
          };
          .product-out-count-number {
            overflow-x: auto;
						white-space: nowrap;
            >span {
              font-size: 10px;
							color: #101010;
              &:first-child {
                margin-right: 2px;
              }
            }
          }
         }
				 .product-right {
					 display: flex;
					 flex-direction: column;
					 justify-content: center;
					 width: 110px;
					 .product-number-box {
             display: flex;
             justify-content: flex-end;
						 /deep/ .van-stepper{
                width: 100%;
                display: flex;
							 .van-stepper__minus {
								 background: transparent !important;
							 };
               .van-stepper__minus::before {
                 background: #3B9DF9 !important;
                 height: 2px;
               };
							 .van-stepper__input {
								 border-radius: 5px;
								 height: 25px !important;
								 border: 1px solid #9EA1B6 !important;
								 font-size: 14px !important;
								 color: #101010 !important;
								 flex: 1;
								 box-sizing: border-box;
							 };
							 .van-stepper__plus {
								background: transparent !important;
							 };
               .van-stepper__plus::before {
                 background: #3B9DF9 !important;
                 height: 2px;
               };
               .van-stepper__plus::after {
                 background: #3B9DF9 !important;
                 width: 2px;
               };
						 }
					 }
				 };
         .product-unit-name {
          width: 24px;
          margin-left: 4px;
          overflow-x: auto;
					white-space: nowrap;
          >span {
            width: 100%;
            display: inline-block;
            font-size: 14px;
            color: #101010;
          }
         }
			 }
		 };
		 .total-prices {
			 width: 96%;
			 height: 40px;
			 display: flex;
			 align-items: center;
			 justify-content: flex-end;
			 margin: 0 auto;
			 .total-prices-right {
				>span {
				 font-size: 14px;
				 color: #3B9DF9;
				 &:nth-child(1) {
					 margin-right: 4px;
				 }
				} 
			 }
		 };
     .relevance-order-box {
      display: flex;
      align-items: center;
      margin: 10px 0;
      .relevance-order-left {
         width: 110px;
         margin-right: 10px;
         >span {
           &:first-child {
            color: red;
           };
           &:last-child {
            font-size: 14px;
            color: #101010;
           }
         }
       };
       .relevance-order-center {
          flex: 1;
          height: 30px;
          line-height: 30px;
          border-radius: 3px;
          background: #F1F1F1;
          font-size: 14px;
          color: #101010;
          padding: 0 10px;
          box-sizing: border-box;
          margin-right: 4px;
       };
       .relevance-order-right {
        width: 58px;
        height: 30px;
        border-radius: 4px;
        background: #409EFF;
        display: flex;
        align-items: center;
        justify-content: center
       }
     };
     .shipment-warehouse-box {
       display: flex;
       align-items: center;
       .shipment-warehouse-left {
         width: 110px;
         margin-right: 10px;
         >span {
           &:first-child {
            color: red;
           };
           &:last-child {
            font-size: 14px;
            color: #101010;
           }
         }
       };
       .shipment-warehouse-right {
        flex: 1;
        position: relative;
        border-radius: 6px;
        border: 1px solid #BBBBBB;
        height: 30px;
        .shipment-warehouse-span {
            display: flex;
            align-items: center;
            justify-content: space-between;
            height: 30px;
            padding: 0 10px;
            box-sizing: border-box;
            >span {
                margin-right: 4px;
                font-size: 14px;
                color: #101010
            }
        };
        .shipment-warehouse-list-box {
            width: 100%;
            background: #fff;
            position: absolute;
            left: 0;
            top: 35px;
            max-height: 160px;
            overflow: auto;
            padding: 0 10px;
            box-sizing: border-box;
            border: 1px solid #bbbbbb;
            z-index: 10;
            .shipment-warehouse-list {
                height: 30px;
                width: 100%;
                display: flex;
                align-items: center;
                >span {
                    width: 100%;
                    display: inline-block;
                    word-break: break-all;
                    font-size: 12px;
                    color: #101010
                };
                .shipmentWarehouseSpanStyle {
                    color: #3B9DF9 !important;
                }
            }
        }
       }
     };
     .arrival-date-box {
        margin: 10px 0;
        display: flex;
        align-items: center;
       .arrival-date-left {
         width: 110px;
         margin-left: 10px;
         >span {
            font-size: 14px;
            color: #101010;
         }
       };
       .arrival-date-right {
          flex: 1;
          border-radius: 3px;
          border: 1px solid #BBBBBB;
          height: 30px;
          display: flex;
          align-items: center;
          justify-content: space-between;
          padding: 0 10px;
          box-sizing: border-box;
          >span {
            font-size: 14px;
            color: #101010;
         }
       }
     };
    .remark-box {
        display: flex;
        .remark-span {
          width: 110px;
          margin-left: 10px;
            >span {
              font-size: 14px;
              color: #101010;
            }
        };
        .remark-content {
            flex: 1;
            border: 1px solid #bbbbbb;
            .van-cell {
              padding: 6px 10px !important;
            }
        }
      }
    };
    .btn-box {
        height: 60px;
        padding: 0 14px;
        box-sizing: border-box;
        display: flex;
        align-items: flex-start;
        justify-content: space-between;
        .btn-left {
            width: 45%;
            height: 32px;
            border: 1px solid #3B9DF9;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 4px;
            >span {
            font-size: 12px;
            color: #3B9DF9;
            }
        };
        .btn-right {
            width: 45%;
            height: 32px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 4px;
            background: #3B9DF9;
            >span {
                font-size: 12px;
                color: #fff;
            }
        }
      }
  }
}
</style>