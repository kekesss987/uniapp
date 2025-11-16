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
					{{}}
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
					{{}}
				</u-form-item>	
				<u-form-item label-width="150" label="重量">
					<u-input placeholder="请输入重量" v-model="model.weight" type="text"></u-input>
				</u-form-item>
				<u-form-item label-width="150" label="纱线长度">
					<u-input placeholder="请输入纱线长度" v-model="model.yarn_length" type="text"></u-input>
				</u-form-item>
				<u-form-item label-width="150" label="根数">
					<u-input placeholder="请输入根数" v-model="model.line_number" type="text"></u-input>
				</u-form-item>
				<u-form-item label-width="150" label="圈数">
					<u-input placeholder="请输入圈数" v-model="model.turn_number" type="text"></u-input>
				</u-form-item>
				<u-form-item label-width="150" label="盘头编号">
					<u-input placeholder="请输入盘头编号" v-model="model.panhead_id" type="text"></u-input>
				</u-form-item>
				<u-form-item label-width="150" label="内径">
					{{}}
				</u-form-item>
				<u-form-item label-width="150" label="实测外径">
					<u-input placeholder="请输入实测外径" v-model="model.outer_diameter" type="text"></u-input>
				</u-form-item>
				<u-form-item label-width="150" label="质量情况">
					<u-input placeholder="请输入质量情况" v-model="model.quality_info" type="text"></u-input>
				</u-form-item>
				<u-form-item label-width="150" label="机台">
					{{}}
				</u-form-item>
				
				<u-form-item label-width="150" label="员工">
					<u-input type="select" :select-open="pickerShow" v-model="model.employee" placeholder="请选择员工" @click="pickerShow = true"></u-input>
				</u-form-item>
				
				<u-form-item label-width="150" label="备注">
					{{}}
				</u-form-item>
			</u-form>	

			<u-select v-model="pickerShow" mode="mutil-column-auto" :list="list" @confirm="employeeConfirm"></u-select>
			
		</view>
		<view class="bottom">
			<u-modal v-model="show" :show-cancel-button="true" @cancel="goCancel" @confirm="goConfirm">
				<view class="u-slot-content">
					<text>是否确定工单完成</text>
				</view>
			</u-modal>
			<u-button type="primary" @click="isConfirm">提交报工信息</u-button>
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
					weight: '',
					yarn_length: '',
					line_number: '',
					turn_number: '',
					panhead_id: '',
					outer_diameter: '',
					quality_info: '',
					employee: ''
				},
				show: false,
				product_name: '',
				pty_production: '',
				lot_no: '',
				pty_prodced_length: '',
				pty_prodced_weight: '',
				pickerShow: false,
				list: [
					{
						value: 1,
						label: 'A班组',
						children: [
							{
								value: 2,
								label: 'aaa'
							},
							{
								value: 3,
								label: 'bbb'
							}
						]
					},
					{
						value: 4,
						label: 'B班组',
						children: [
							{
								value: 5,
								label: 'ccc'
							}
						]
					}
				]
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
						'flaw_qty': this.model.flaw_qty,
						'square_meter': this.model.square_meter,
						'quantity': this.model.quantity,
						'weight': this.model.weight,
						'width': this.model.width,
						'color': this.model.color,
						'grade': this.model.grade,
						'quality_info': this.model.quality_info,
						'comment': this.model.comment,
						'piece_size': this.model.piece_size,
						'piece_num': this.model.piece_num
					},
					success: (res) => {
						uni.showToast({
							title: res.data.msg,
							icon: 'none',
							duration: 1000
						});
					}
				})
			},
			employeeConfirm(e) {
				console.log(e);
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
