<template>
	<view class="content">
		<uni-icons type="auth" size="30"></uni-icons>
		
		<div class="note">
			<text class="text-note">公告：imooc 充电文明公约</text>
		</div>
		<div class="image-container">
			<!-- 使用 aspectFill 模式 保持图片的宽高比，将图片缩放至填满整个容器，但图片可能会有部分超出容器范围而被裁剪 -->
			<image src="@/static/1.png" mode="aspectFill"  style="width: 200rpx; height: 200rpx;"></image>
			<image src="@/static/2.png" mode="aspectFill"  style="width: 200rpx; height: 200rpx;"></image>
			<image src="@/static/3.png" mode="aspectFill"  style="width: 200rpx; height: 200rpx;"></image>
		
		</div>
		<div class="address">
			<text class="text-addr-name">imooc 充电站</text>
			<text class="text-score">5.0分</text>
			<text class="text-opening-hours">00:00-24:00营业</text>
			<text class="text-kw">最大功率 600 kW</text>
			<text class="text-addr">广东省深圳市南山区高新南六道16号，写字楼大堂正前方地面车位</text>
		</div>
		<div class="idle-container">
			<div class="idle-fast"></div>
			<div class="idle-slow"></div>
		</div>
		
		<div>
			<!-- 选项卡标题 -->
			        <view class="tab-header">
			            <view
			                v-for="(item, index) in tabList"
			                :key="index"
			                :class="{ 'active': currentIndex === index }"
			                @click="changeTab(index)"
			            >
			                {{ item.title }}
			            </view>
			        </view>
			        <!-- 选项卡内容 -->
			        <view class="tab-content">
			            <view v-if="currentIndex === 0">{{ tabList[0].content }}</view>
			            <view v-if="currentIndex === 1">{{ tabList[1].content }}</view>
			            <view v-if="currentIndex === 2">{{ tabList[2].content }}</view>
			        </view>
		</div>
		
	</view>
</template>

<script>
	
	
	export default {
		data() {
		        return {
		            tabList: [
		                { title: '选项一', content: '这是选项一的内容' },
		                { title: '选项二', content: '这是选项二的内容' },
		                { title: '选项三', content: '这是选项三的内容' }
		            ],
		            currentIndex: 0
		        };
		    },
		
		mounted() {
			
			
		},
		onLoad() {
			
			

		},
		methods: {
		
			
		}
	}
</script>

<style>
	page {
		background-color: #787878;
	}
	
	.content {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		margin: 20px;
		border-radius: 15px;
		background-color: #ffffff;
	}


	
	.note {
		width:95%;
		height:50rpx;
		margin: 20rpx;
	}
	
	.text-note {
		color: #d19a66;
		font-weight: bold;
		font-size: 23rpx;
		text-align: left;
	}
	
	.image-container {
	    /* 设置为 flex 布局 */
	    display: flex;
	    /* 让子元素水平排列 */
	    flex-direction: row;
	    /* 可以根据需要设置间距 */
	    gap: 10rpx;
		/* 隐藏超出容器的部分 */
		overflow: hidden; 
	}
	
	.address {
		width:95%;
		height: auto;
		margin: 20rpx;
		
	}
	
	
	.text-addr-name {
		color: #000000;
		font-weight: bold;
		font-size: 30rpx;
		display: block;
	}
	
	.text-score {
		color: #ff7043;
		font-weight: bold;
		font-size: 20rpx;
		display: block;
		margin-top: 5rpx;
	}
	
	.text-opening-hours {
		color: #7a7a7a;
		font-size: 20rpx;
		display: block;
		margin-top: 10rpx;
	}
	
	.text-kw {
		color: #7a7a7a;
		font-size: 20rpx;
		display: block;
		margin-top: 5rpx;
	}
	
	.text-addr {
		color: #000000;
		font-weight: bold;
		font-size: 23rpx;
		display: block;
		margin-top: 10rpx;
	}
	
	.idle-container {
		
		
		width:95%;
		height: 100rpx;
		margin: 20rpx;
		display: flex;
		align-items: center;
		justify-content: center;
		flex-direction: row;
		gap: 80rpx;
	}
	
	.idle-fast {
		
		width: 260rpx;
		height: 70rpx;
		border-radius: 15rpx;
		background: #ffccbc;
	}
	
	.idle-slow {
		
		width: 260rpx;
		height: 70rpx;
		border-radius: 15rpx;
		background: #42a5f5;
	}
	
	
	
	.tab-header {
	    display: flex;
	    justify-content: space-around;
	    border-bottom: 1px solid #ccc;
	}
	
	.tab-header view {
	    padding: 10px;
	    cursor: pointer;
	}
	
	.tab-header .active {
	    color: #007aff;
	    border-bottom: 2px solid #007aff;
	}
	
	.tab-content {
	    padding: 10px;
	}
	
	
	
	
</style>
