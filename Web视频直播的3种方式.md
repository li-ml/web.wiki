# 总体思路：
## 1.由于H5中的video标签最多只能支持3种视频格式的播放：Ogg、MPEG4、WebM的格式
MPEG4 - 点播的方式，要全部加载完成.mp4文件后，才开始播放；文件使用 H264 视频编解码器和AAC音频编解码器
WebM - WebM 文件使用 VP8 视频编解码器和 Vorbis 音频编解码器
Ogg - Ogg 文件使用 Theora 视频编解码器和 Vorbis音频编解码器

````````HTML
<video width="320" height="240" controls>
    <source src="movie.mp4" type="video/mp4">
    <source src="movie.ogg" type="video/ogg">
    您的浏览器不支持 video 标签。
</video>
````````

## 2.利用浏览器插件(flash)或者JS(flv.js)来扩展


# 视频直播的3种方式:
###  HLS
由于H5只能播放 HLS采用切片的
# FLV(flv.js)

# RMTP

# 支持情况
 