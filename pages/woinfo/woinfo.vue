<template>
	<view>
		<view class="order">
			<view class="top">
				<view class="left">
					{{product_id}}
				</view>
				<view class="right">
					{{order_category}}
				</view>
			</view>
			<view class="item">
				<view>
					<view>工序：{{operation_id}}</view>
					<view>工单号：{{name}}</view>
					<view>生产单：{{}}</view> <!-- produce_id -->
					<view>设备：{{equipment_id}}</view>
					<view>状态：{{state}}</view>
				</view>
				<view class="right">
					<u-icon name="clock" size="60"></u-icon>{{}} <!-- time -->
				</view>
			</view>
			<view class="total">
				<view class="left">
					生产数：{{pronum}}
				</view>
				<view class="right">
					报工数：{{reponum}}
				</view>
			</view>
		</view>
		<view class="middle">
			<u-button type="success" @click="start" :disabled="isstart" class="box">开始</u-button>
			<u-button type="warning" @click="validate" :disabled="isvalidate" class="box">验料</u-button>
			<u-button type="primary" @click="report" :disabled="isreport" class="box">报工</u-button>
			<u-button type="error" @click="pause" :disabled="ispause" class="box">暂停</u-button>
		</view>
		<view class="bottom">
			<text class="bottomtext">该工单计划数量全部报工完成后，请点击以下按钮关闭工单</text>
			<br><br>
			<u-modal v-model="show" :show-cancel-button="true" @cancel="goCancel" @confirm="goConfirm">
				<view class="u-slot-content">
					<text>是否确定工单完成</text>
				</view>
			</u-modal>
			<u-button type="primary" @click="isConfirm" :disabled="iscomplete">标记工单完成</u-button>
			<br><br><br><br>
			<u-line></u-line>
			<text>技术支持：华光IT团队</text>
		</view>
	</view>
</template>

<script>
	export default {
		onLoad() {
			this.getwoinfo()
		},
		data() {
			return {
				product_id: '',
				order_category: '',
				operation_id: '',
				name: '',
				produce_id: '',
				equipment_id: '',
				time: '',
				pronum: '',
				reponum: '',
				show: false,
				isstart: false,
				isvalidate: false,
				isreport: false,
				ispause: false,
				test_type:'',
				workcenter_id:'',
				iscomplete: false,
				state: ''
			}
		},
		methods: {
			getwoinfo () {
				const wocode = uni.getStorageSync('wocode');
				//console.log(wocode);
				uni.request({
					url: 'http://192.168.16.5:5001/workorder/info/'+wocode,
					success: (res) => {
						const data = res.data.data;
						this.product_id = data.product_id[1];
						this.order_category = data.order_category;
						this.operation_id = data.operation_id[1];
						this.name = data.name;
						//this.produce_id = data.produce_id;//生产单
						this.equipment_id = data.equipments[0].name;
						// this.time = data.time;
						this.pronum = data.qty_production;
						// this.prounit = data.product_uom_id;
						this.reponum = data.qty_produced;
						this.test_type = data.test_type_id[0];
						this.workcenter_id = data.workcenter_id[1];
						if (data.state == 'pending') {
							this.isstart = true;
							this.isvalidate = true;
							this.ispause = true;
							this.isreport = true;
							this.iscomplete = true;
							this.state = '等待其他工单'
						} else if (data.state == 'done') {
							this.isstart = true;
							this.isvalidate = true;
							this.ispause = true;
							this.isreport = true;
							this.iscomplete = true;
							this.state = '已完工'
						} else if (data.state == 'cancel') {
							this.isstart = true;
							this.isvalidate = true;
							this.ispause = true;
							this.isreport = true;
							this.iscomplete = true;
							this.state = '已取消'
						} else if (data.state == 'lack_of_material') {
							this.isstart = true;
							this.isvalidate = true;
							this.ispause = true;
							this.isreport = true;
							this.iscomplete = true;
							this.state = '材料不足'
						} else if (data.state == 'ready') {
							this.isvalidate = true;
							this.ispause = true;
							this.isreport = true;
							this.iscomplete = true;
							this.state = '就绪'
						} else if (data.state == 'progress') {
							this.isstart = true;
							this.state = '进行中'
						} else {
							console.log(data.state)
						}
					}
				})
			},
			isConfirm() {
				this.show = true;
			},
			goCancel() {
				this.show = false;
			},
			goConfirm() {
				this.show = false;
				this.isstart = true;
				this.isvalidate = true;
				this.ispause = true;
				this.isreport = true;
				this.iscomplete = true;
				const wocode = uni.getStorageSync('wocode');
				uni.request({
					url: 'http://192.168.16.5:5001/workorder/status/update',
					method: 'POST',
					data: {'workorder_no':wocode,'status':'finish'},
					success: (res) => {
						uni.showToast({
							title: res.data.msg,
							icon: 'none',
							duration: 1000
						})
					}
				});
			},
			validate() {
				if (this.test_type == 3) {
					uni.navigateTo({
						url: '../validate/validate2'
					})
				} else {
					uni.navigateTo({
						url: '../validate/validate1'
					})
				}
			},
			report() {
				console.log(this.workcenter_id);
				if (this.workcenter_id == '水洗' || this.workcenter_id == '染色' || this.workcenter_id == '定型') {
					uni.navigateTo({
						url: '../repo/stainrepo'
					})
				} else if (this.workcenter_id == '复合' || this.workcenter_id == '质检') {
					uni.navigateTo({
						url: '../repo/quality'
					})
				} else if (this.workcenter_id == '经编整经') {
					uni.navigateTo({
						url: '../repo/yarnrepo'
					})
				} else if (this.workcenter_id == '经编') {
					uni.navigateTo({
						url: '../repo/fabricrepo'
					})
				} else {
					console.log(this.workcenter_id);
				}
			},
			start() {
				this.isstart = true;
				this.isvalidate = false;
				this.isreport = false;
				this.ispause = false;
				this.iscomplete = false;
				const wocode = uni.getStorageSync('wocode');
				console.log(wocode);
				uni.request({
					url: 'http://192.168.16.5:5001/workorder/status/update',
					method: 'POST',
					data: {'workorder_no':wocode,'status':'start'},
					success: (res) => {
						uni.showToast({
							title: res.data.msg,
							icon: 'none',
							duration: 1000
						})
					}
				});
			},
			pause() {
				this.isstart = false;
				this.ispause = true;
				const wocode = uni.getStorageSync('wocode');
				//console.log(wocode);
				uni.request({
					url: 'http://192.168.16.5:5001/workorder/status/update',
					method: 'POST',
					data: {'workorder_no':wocode,'status':'pause'},
					success: (res) => {
						uni.showToast({
							title: res.data.msg,
							icon: 'none',
							duration: 1000
						})
					}
				});
			}
		}
	}
</script>

<style lang="scss" scoped>
.order {
	width: 710rpx;
	background-color: #ffffff;
	margin: 20rpx auto;
	border-radius: 20rpx;
	//box-sizing: border-box;
	padding: 20rpx;
	font-size: 28rpx;
	.top {
		display: flex;
		justify-content: space-between;
		font-weight: bold;
		padding: 0 0 20rpx;
		.left {

		}
		.right {
			background-color: darkblue;
			color: white;
			border-radius: 7rpx;
		}
	}
	
	.item {
		display: flex;
		justify-content: space-between;
		.right {
			padding: 50rpx;
		}
	}
	
	.total {
		display: flex;
		justify-content: space-between;
		font-weight: bold;
		color: #6495ED;
		.right {
			padding: 0 100rpx 0;
		}
	}
}

.middle {
	width: 710rpx;
	height: 400rpx;
	background-color: #ffffff;
	margin: 20rpx auto;
	border-radius: 20rpx;
	//box-sizing: border-box;
	
	display: flex;
	justify-content: space-between;
	align-items: center;
	flex-wrap: wrap;
	padding: 0 50rpx 0;
	text-align: center;
	color: white;
	.box {
		width: 280rpx;
		height: 150rpx;
		padding: 25rpx;
		font-size: 40rpx;
	}
}

.bottom {
	padding: 100rpx 50rpx 100rpx;
	text-align: center;
	.bottomtext {
		font-size: 20rpx;
		font-weight: bold;
	}
	.u-slot-content {
		padding: 20rpx;
		text-align: center;
	}
}

page {
	height: 100%;
	background-color: #f2f2f2;
}

button[disabled="true"] {
    background-color: gray;
}
</style>