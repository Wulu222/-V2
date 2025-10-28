<template>
	<view class="content">
		<image class="logo" src="/static/logo.png"></image>
		<view class="text-area">
			<text class="title">{{title}}</text>
		</view>
		<button type="primary" @tap="sockRequest">请求获取充电桩充电状态2</button>
	</view>
</template>

<script>
	
	
	export default {
		data() {
			return {
				title: 'Imooc Smart Charge Station',
				//socket对象
				sockeTask: null,
				//websocket是否已打开
				is_socket_open: false
			}
		},
		mounted() {
			
			
		},
		onLoad() {
			
			//WebSocket初始化
			this.webSocketInit();

		},
		methods: {
		
			
			//WebSocket初始化
			webSocketInit() {
				// 使用uni封装的websocket
				
				//连接
				this.socketTask = uni.connectSocket({
					//demo连接地址
					//url: 'ws://127.0.0.1:8085/ws/server',
					
					//NettyServer连接地址
					url: 'ws://netty:8989/ws',
					header: {
					    'content-type': 'application/json'
					},
					success: () => {
						console.log("imooc WebSocket连接成功");
						// uni.onSocketOpen((res)=> {  
						// 	this.is_socket_open = true;
							
						// });
						// uni.onSocketClose((res)=>{
						// 	this.is_socket_open = false;
						// 	console.log('imooc WebSocket已关闭！'); 
						// });
					},
					fail:() => {
						console.log("imooc WebSocket连接失败");
					}
				
				})
				
				
				
				//监听websocket打开事件
				this.socketTask.onOpen((res)=>{
					
					this.is_socket_open = true;
					console.log('imooc WebSocket连接已打开！'); 
					
					this.socketTask.send({
						data: "这是小程序测试发送的信息",
						async success() {
							console.log("消息发送成功")
						},
					})
					
				});
				
				
				//监听websocket关闭事件
				this.socketTask.onClose((res)=>{
					this.is_socket_open = false;
					console.log("imooc WebSocket已关闭");
				})
								
				
				//监听错误
				uni.onSocketError((res) => {
					console.info("imooc 监听WebSocket错误: " + res.errMsg)
				});
				
				
			},
			
			
			//WebSocket发送消息
			sockRequest() {
				
				console.log(this.is_socket_open)
				console.log(this.socketTask)
				if (this.is_socket_open) {
					
					this.socketTask.send({
						data: "请求获取充电桩充电状态",
						async success() {
							console.log("请求获取充电桩充电状态已发送")
						}
					});
				}
				
			},
			
			//WebSocket接收消息
			getMessage() {
				console.log(this.is_socket_open)
				console.log(this.socketTask)
				if (this.is_socket_open) {
					this.socketTask.onMessage((res) => {
						console.log("收到服务端内容：" + res.data);
					});
				}
				
			}
			
			
		}
	}
</script>

<style>
	.content {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
	}

	.logo {
		height: 200rpx;
		width: 200rpx;
		margin-top: 200rpx;
		margin-left: auto;
		margin-right: auto;
		margin-bottom: 50rpx;
	}

	.text-area {
		display: flex;
		justify-content: center;
	}

	.title {
		font-size: 36rpx;
		color: #8f8f94;
	}
</style>
