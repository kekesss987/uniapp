<template>
	<view class="bg">
		<u-image src="../../static/hg88.png" width="20%" shape="circle" mode="widthFix"></u-image>
		<br>
		<br>
		<text class="text1">浙江华光报工终端</text>
		<view class="loginBox">
			<u-field v-model="form.username" label="用户名" placeholder="请输入用户名" required></u-field>
			<u-field v-model="form.password" :password="true" label="密码" placeholder="请输入密码" required></u-field>
			<!-- <u-checkbox-group>
				<u-checkbox  v-model="t" active-color="red">记住我</u-checkbox>
			</u-checkbox-group> -->
			<br>
			<br>
			<u-button type="primary" @tap="login">登录</u-button>
		</view>
		<view class="tblock1">
			<text class="text2">请使用您ERP的用户名和密码进行登陆</text>
			<u-line></u-line>
			<text class="text2">内部报工系统，严禁将用户名和密码分享给与自身工作无关的人员</text>
			<u-line></u-line>
			<text class="text2">有任何异常问题，请联系IT部门</text>
			<u-line></u-line>
		</view>
		<view class="tblock2">
			<text class="text3">技术支持：华光IT部门</text>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				form: {
					username: '',
					password: ''
				}
			}
		},
		methods: {
			login() {
				uni.request({
					url: 'http://192.168.16.5:5001/user/login',
					method: 'POST',
					data: this.form,
					success: (res) => {
						if (res.data.error == 0) {
							uni.navigateTo({
								url: '../womain/womain'
							})
							console.log('登陆成功')
						} else {
							console.log('登陆失败')
							uni.showToast({
								title: res.data.msg,
								icon: 'none',
								duration: 3000
							})
						}
					}
				})
			}
		}
	}
</script>

<style lang="scss" scoped>
	.bg {
		display: flex;
		flex-direction: column;
		align-items: center;
	}

	.loginBox {
		width: 650rpx;
		padding: 30rpx;
		margin-top: 30rpx;
	}
	
	.tblock1 {
		width: 650rpx;
		padding: 30rpx;
		margin-top: 30rpx;
	}
	
	.tblock2 {
		width: 650rpx;
		padding: 30rpx;
		margin-top: 30rpx;
		text-align: center;
	}
	
	.text1 {
		color: #4169E1;
		font-size: 50rpx;
		font-weight: bolder;
	}
	
	.text2 {
		color: #999999;
		font-size: 20rpx;
	}
	
	.text3 {
		color: #999999;
	}
	
	u-line {
		color: #999999;
	}
</style>