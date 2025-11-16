<template>
	<view class="content">
		<view class="head">
			<view class="order">
				<view class="item">
					<view>产品：{{product_name}}</view>
					<view>生产数：{{pty_production}}</view>
				</view>
				<view class="total">
					批号：{{lot_no}}
				</view>
				<view class="total">
					<view class="left">
						已报工数量：{{pty_prodced_length}}
					</view>
					<view class="right">
						已报工重量：{{pty_prodced_weight}}
					</view>
				</view>
			</view>
		</view>
		<view class="list">
			<u-form :model="model">
				<u-form-item label-width="150" label="序列号">
					<u-input placeholder="请输入序列号" v-model="model.series" type="text"></u-input>
				</u-form-item>
				<u-form-item label-width="150" label="顺号/包号">
					<u-input placeholder="请输入顺号/包号" v-model="model.seq_no" type="text"></u-input>
				</u-form-item>
				<u-form-item label-width="150" label="产品">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="产品类型">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="内部参考">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="生产日期">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="生产单号">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="生产单数量">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="客户">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="数量">
					<u-input placeholder="请输入数量" v-model="model.quantity" type="text"></u-input>
				</u-form-item>
				<u-form-item label-width="150" label="缸号">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="结辫">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="平方米">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="重量">
					<u-input placeholder="请输入重量" v-model="model.weight" type="text"></u-input>
				</u-form-item>
				<u-form-item label-width="150" label="门幅">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="颜色">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="等级">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="质量情况">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="机台">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="员工">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="备注">
					{{}}
				</u-form-item>
			</u-form>
		</view>
		<view class="bottom">
			<u-modal v-model="show" :show-cancel-button="true" @cancel="goCancel" @confirm="goConfirm">
				<view class="u-slot-content">
					<text>是否确定工单完成</text>
				</view>
			</u-modal>
			<button type="primary" @click="isConfirm">提交报工信息</button>
		</view>
	</view>
</template>

<script>
	export default {
		onShow() {
			this.getwoinfo()
		},
		data () {
			return {
				model: {
					series: '',
					seq_no: '',
					quantity: '',
					weight: ''
				},
				show: false,
				product_name: '',
				pty_production: '',
				lot_no: '',
				pty_prodced_length: '',
				pty_prodced_weight: ''
			}
		},
		methods: {
			getwoinfo () {
				const wocode = uni.getStorageSync('wocode');
				//console.log(wocode);
				uni.request({
					url: 'http://192.168.16.5:5001/workorder/load/'+wocode,
					success: (res) => {
						const data = res.data.data;
						this.product_name = data.product_name;
						this.pty_production = data.pty_production;
						this.lot_no = data.lot_no;
						this.pty_prodced_length = data.pty_prodcted_length;
						this.pty_prodced_weight = data.pty_prodced_weight;
						//console.log(data);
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
				const wocode = uni.getStorageSync('wocode');
				//console.log(wocode);
				this.show = false;
				uni.request({
					url: 'http://192.168.16.5:5001/workorder/batch',
					method: 'POST',
					data: {
						'workorder_no': wocode,
						'seq_no': this.model.seq_no,
						'quantity': this.model.quantity,
						'weight': this.model.weight,
					},
					success: (res) => {
						uni.showToast({
							title: '报工成功',
							icon: 'none',
							duration: 3000
						});
					}
				})
			}
		}
	}
</script>

<style lang="scss" scoped>
	.head {
		background-color: #f2f2f2;
		padding: 20rpx;
		.order {
			background-color: #ffffff;
			border-radius: 20rpx;
			padding: 20rpx;
			font-size: 28rpx;
			
			.item {
				padding: 0 0 20rpx 0;
				font-weight: bold;
				color: #6495ED;
				.right {
					padding: 50rpx;
				}
			}
			
			.total {
				display: flex;
				justify-content: space-between;
				color: #6495ED;
				.right {
					padding: 0 100rpx 0;
				}
			}
		}
	}
	.list {
		padding: 0 40rpx 40rpx;
	}
	.bottom {
		padding: 0 40rpx 40rpx;
		text-align: center;
		.u-slot-content {
			padding: 20rpx;
			text-align: center;
		}
	}
</style>
