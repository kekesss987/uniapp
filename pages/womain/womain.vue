<template>
	<view>
		<view class="top">
			<view class="left">
				<u-image src="../../static/hg88.png" shape="circle" mode="widthFix"></u-image>
			</view>
			<view class="right">
				<text class="text1">浙江华光报工系统</text>
				<br>
				<text>你好，亲爱的 {{display_name}} 同事</text>
			</view>
		</view>
		<u-line></u-line>
		<view class="block">
			<u-field v-model="wocode" placeholder="输入工单号或扫描工单条码" clearable focus @click="woscan">
				<u-icon name="search" slot="right" size="60" @click="wosearch"></u-icon>
			</u-field>
		</view>
		<view class="block">
			<text class="title">{{date}}{{department}}任务总量</text>
		</view>
		<view class="middle">
			<u-row>
				<u-col span="6">
					<view class="box boxcol1">
						<view class="boxtext">
							今日计划量 {{pronum}}
						</view>
					</view>
				</u-col>
				<u-col span="6">
					<view class="box boxcol2">
						<view class="boxtext">
							今日已报工 {{reponum}}
						</view>
					</view>
				</u-col>
			</u-row>
		</view>	
		<view class="block">
			<u-line></u-line>
			<text class="backtext" @click="logout">退出系统</text>
			<u-line></u-line>
		</view>
	</view>
</template>

<script>
	export default {
		onShow() {
			this.getuserinfo()
		},
		data() {
			return {
				wocode: '',
				display_name: '',
				date: '',
				department: '',
				pronum: '',
				reponum: ''
			};
		},
		methods: {
			getuserinfo() {
				//this.userinfo = uni.getStorageSync('userinfo');
				uni.request({
					url: ' https://mobile-ms.uat.homecreditcfc.cn/mock/60a1bc040a3d68001e786343/example/womain',
					success: (res) => {
						const data = res.data.data[0];
						this.display_name = data.display_name;
						this.date = data.date;
						this.department = data.department;
						this.pronum = data.pronum;
						this.reponum = data.reponum;
						//console.log(res.data.data[0])
					}
				})
			},
			woscan() {
				uni.scanCode({
					success: (res) => {
						this.wocode = res.result
						//console.log(res.result)
					}
				})
			},
			wosearch() {
				uni.setStorageSync('wocode',this.wocode);
				uni.navigateTo({
					url: '../woinfo/woinfo?wo='+this.wocode
				})
			},
			logout() {
				uni.redirectTo({
					url: '../login/login'
				})
			}
		}
	}
</script>

<style lang="scss" scoped>
	.top {
		display: flex;
		padding: 0 0 30rpx 100rpx;
		text-align: center;
		.left {
			width: 100rpx
		}
		.right {
			padding: 0 0 0 30rpx;
			.text1 {
				color: #4169E1;
				font-size: 50rpx;
				font-weight: bolder;
			}
		}
	}
	
	.block {
		padding: 120rpx 0 50rpx;
		text-align: center;
	}
	
	u-line {
		padding: 30rpx;
		color: #999999;
	}
	
	.backtext {
		color: #4169E1;
		font-weight: bold;
	}
	
	.title {
		font-size: 40rpx;
		font-weight: bold;
	}
	
	.middle {
		padding: 24rpx;
		.box {
			border-radius: 30rpx;
			height: 300rpx;
			color: white;
			text-align: center;
			font-size: 50rpx;
			font-weight: bold;
			.boxtext {
				padding: 80rpx 0 0;
			}
		}
		.boxcol1 {
			background-color: orange;
		}
		.boxcol2 {
			background-color: yellowgreen;
		}
	}
</style>
