<template>
    <view class="content">
		<view class="top-text">丁思婷</view>
        <view class="top-text">最新新闻资讯</view>
        <view class="text-area">
            <view class="uni-list">
                <view class="uni-list-cell" hover-class="uni-list-cell-hover" v-for="(item,index) in news" :key="index
"@tap="openinfo" :data-newsid="item.post_id">
                    <view class="uni-media-list">
                        <image class="uni-media-list-logo" :src="item.author_avatar"></image>
                        <view class="uni-media-list-body">
                            <view class="uni-media-list-text-top">{{item.title}}</view>
                            <view class="uni-media-list-text-bottom uni-ellipsis">{{item.created_at}}</view>
                        </view>
                    </view>
                </view>
            </view>
        </view>
    </view>
</template>

<script>
    export default {
        data() {
            return {
                news:[]
            }
        },
        onLoad:function() {
			uni.showLoading({
				title:"加载中......(丁思婷)"
			})
            uni.request({
                url: 'https://unidemo.dcloud.net.cn/api/news',
                method: 'GET',
                data: {},
                success: res => {
                    console.log(res);
                    this.news=res.data;
					uni.hideLoading();
                },
                fail: () => {},
                complete: () => {}
            });
        },    
        methods:{
            openinfo(e){
              
                var newsid = e.currentTarget.dataset.newsid;
                uni.navigateTo({
                    url: '../info/info?newsid='+newsid,
                });
            }
        },
    }
</script>

<style>
    .top-text {
        font-size: 48rpx; /* 字体放大（可根据需求调整数值，越大字号越大） */
        text-align: center; /* 字体居中 */
        font-weight: bold; /* 可选：加粗让文字更醒目，不想加粗可删除此行 */
        margin: 20rpx 0; /* 可选：上下留间距，避免贴边，不想留间距可删除此行 */
    }
    
    .uni-media-list-body{height:auto;}
    .uni-media-list-text-top{line-height: 1.6em;}
</style>