<template>
	<view>
		<view class="module">
			<u-field v-model="card" placeholder="输入或扫描跟踪卡条码" clearable focus @click="cardscan">
				<u-icon name="search" slot="right" size="60" @click="cardsearch"></u-icon>
			</u-field>
		</view>
		<view class="module" v-for="(res,index) in modulelist" :key="index">
			<view class="top">
				{{res.product_id[1]}}
			</view>
			<u-row>
				<u-col span="6">批次：{{res.lot_id[1]}}</u-col>
				<u-col span="6">布号：{{}}</u-col>
			</u-row>
			<u-row>
				<u-col span="6">数量：{{res.product_qty}}</u-col>
				<u-col span="6">重量：{{}}</u-col>
			</u-row>
		</view>
		<view class="bottom">
			<u-modal v-model="ismodal" :show-cancel-button="true" @cancel="goCancel" @confirm="goConfirm">
				<view class="u-slot-content">
					<text>是否确定验证物料</text>
				</view>
			</u-modal>
			<button type="primary" @click="isConfirm">物料跟踪卡登记验证</button>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				card: '',
				modulelist: [],
				ismodal: false,
				cardid: ''
			}
		},
		methods: {
			cardscan() {
				uni.scanCode({
					success: (res) => {
						this.card = res.result;
						//console.log(this.card)
					}
				})
			},
			cardsearch() {
				const wocode = uni.getStorageSync('wocode');
				//console.log(this.card);
				uni.request({
					url: 'http://192.168.16.5:5001/workorder/material/card/info',
					method: 'POST',
					data: {'workorder_no':wocode,'card_no':this.card},
					success: (res) => {
						//console.log(res.data);
						if (res.data.error == 0) {
							this.modulelist = res.data.data.lines;
							this.cardid = res.data.data.card.id;
							//console.log(res.data.data.lines);
						} else {
							uni.showToast({
								title: res.data.msg,
								icon: 'none',
								duration: 3000
							});
							console.log(res)
						}
					},
					fail: (res) => {
						//console.log(res)
					}
				})
			},
			isConfirm() {
				this.ismodal = true;
			},
			goCancel() {
				this.ismodal = false;
			},
			goConfirm() {
				this.ismodal = false;
				const wocode = uni.getStorageSync('wocode');
				uni.request({
					url: 'http://192.168.16.5:5001/workorder/material/card/register',
					method: 'POST',
					data: {'workorder_no':wocode,'card_id':this.cardid},
					success: (res) => {
						if (res.data.error == 0) {
							console.log(res.data);
							uni.showToast({
								title: res.data.msg,
								icon: 'none',
								duration: 3000
							});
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
}

.bottom {
	padding: 20rpx;
	text-align: center;
	.u-slot-content {
		padding: 20rpx;
	}
}

page {
	height: 100%;
	background-color: #f2f2f2;
}
</style>
