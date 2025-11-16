<template>
	<view>
		<view class="module">
			<u-modal v-model="ismodal" :show-cancel-button="true" @cancel="goCancel" @confirm="goConfirm">
				<view class="u-slot-content">
					<text>是否确定验证物料</text>
					<text>产品：{{valproduct}} 批次：{{valbarcode}} 数量：{{valnum}}</text>
				</view>
			</u-modal>
			<u-field v-model="barcode" placeholder="输入或扫描组件条码" clearable focus @click="barcodescan">
				<u-button type="warning" shape="square" slot="right" @click="isConfirm">验证</u-button>
			</u-field>
		</view>
		<view class="module" v-for="(res,index) in modulelist" :key="index">
			<view class="top">
				{{res.product_id[1]}}
			</view>
			<text>投料：{{res.qty_done}}/{{res.product_qty}}</text>
		</view>
	</view>
</template>

<script>
	export default {
		onShow() {
			this.getmoduinfo();
		},
		data() {
			return {
				barcode: '',
				modulelist: [],
				ismodal: false,
				valproduct: '',
				valbarcode:'',
				valnum:''
			}
		},
		methods: {
			barcodescan() {
				uni.scanCode({
					success: (res) => {
						this.barcode = res.result;
						//console.log(this.barcode)
					}
				})
			},
			getmoduinfo() {
				const wocode = uni.getStorageSync('wocode');
				//console.log(wocode);WO20210527084
				uni.request({
					url: 'http://192.168.16.5:5001/workorder/material/compent/info',
					method: 'POST',
					data: {'workorder_no':wocode},
					success: (res) => {
						if (res.data.error == 0) {
							this.modulelist = res.data.data.move_raw_ids;
							//console.log(res.data.data.move_raw_ids);
							//console.log('登陆成功');
						} else {
							uni.showToast({
								title: res.data.msg,
								icon: 'none',
								duration: 3000
							});
						}
					}
				})
			},
			isConfirm() {
				this.ismodal = true;
				const wocode = uni.getStorageSync('wocode');//WO20210526071
				//B210508011RE
				uni.request({
					url: 'http://192.168.16.5:5001/workorder/material/stock_lot/info',
					method: 'POST',
					data: {'workorder_no':wocode,'lot_no':this.barcode},
					success: (res) => {
						if (res.data.error == 0) {
							this.valbarcode = res.data.data.display_name;
							this.valproduct = res.data.data.product_id[1];
							this.valnum = res.data.data.quantity;
							//console.log(res.data.data);
						} else {
							uni.showToast({
								title: res.data.msg,
								icon: 'none',
								duration: 3000
							});
						}
					}
				})
			},
			goCancel() {
				this.ismodal = false;
			},
			goConfirm() {
				const wocode = uni.getStorageSync('wocode');//WO20210526071
				//B210508011RE
				uni.request({
					url: 'http://192.168.16.5:5001/workorder/material/compent/check',
					method: 'POST',
					data: {'workorder_no':wocode,'lot_no':this.barcode},
					success: (res) => {
						if (res.data.error == 0) {
							
							//console.log(res.data);
						} else {
							uni.showToast({
								title: res.data.msg,
								icon: 'none',
								duration: 3000
							});
						}
					}
				}),
				this.ismodal = false;
				uni.request({
					url: 'http://192.168.16.5:5001/workorder/material/compent/info',
					method: 'POST',
					data: {'workorder_no':wocode},
					success: (res) => {
						if (res.data.error == 0) {
							this.modulelist = res.data.data.move_raw_ids;
							console.log(res.data.data.move_raw_ids);
							//console.log('登陆成功');
						} else {
							uni.showToast({
								title: res.data.msg,
								icon: 'none',
								duration: 3000
							});
						}
					}
				})
			}
		}
	}
</script>

<style lang="scss" scoped>
.module {
	width: 710rpx;
	background-color: #ffffff;
	margin: 20rpx auto;
	border-radius: 20rpx;
	//box-sizing: border-box;
	padding: 20rpx;
	font-size: 28rpx;
	.top {
		font-weight: bold;
		padding: 0 0 20rpx;
	}
	.u-slot-content {
		padding: 20rpx;
		//text-align: center;
	}
}

page {
	height: 100%;
	background-color: #f2f2f2;
}
</style>
