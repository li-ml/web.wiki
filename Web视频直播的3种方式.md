## 总体思路：
### 技术方案1.**采用HTML5。** 期望手机(iOS,Androd)和PC端都能共用。
由于H5中的video标签最多只能支持3种视频格式的播放：Ogg、MPEG4、WebM的格式
MPEG4 - 点播的方式，要全部加载完成.mp4文件后，才开始播放；文件使用 H264 视频编解码器和AAC音频编解码器
WebM - WebM 文件使用 VP8 视频编解码器和 Vorbis 音频编解码器
Ogg - Ogg 文件使用 Theora 视频编解码器和 Vorbis音频编解码器


`html
<video width="320" height="240" controls>
    <source src="movie.mp4" type="video/mp4">
    <source src="movie.ogg" type="video/ogg">
    您的浏览器不支持 video 标签。
</video>
`

### 技术方案2.**浏览器插件方式。** 浏览器插件(flash)或者JS(flv.js)来扩展
-Flash插件。如Flowplayer,ckplayer，StrobeMediaPlayback.swf
-Flv.js。

## 视频直播的3种方式:
###  HLS（ts）
HLS (HTTP Live Streaming)，Apple的动态码率自适应技术。主要用于PC和Apple终端的音视频服务。包括一个m3u(8)的索引文件，TS媒体分片文件和key加密串文件。由于是将mp4的小片段连续播放，所以**延时很大（6秒以上）**。
* 手机端浏览器支持
* PC端浏览器支持

### FLV(flv.js)
使用flv.js来播放flv流。
兼容：
* 手机端浏览器不支持
* PC端浏览器支持

### RMTP(Flash插件)
通过Flash插件走实时视频数据。
兼容：
* 手机端浏览器不支持，因为Adobe的Flash不支持手机端了。
* PC端浏览器支持

## 支持情况
|  浏览器         | HLS           | FLV        |  RMTP |  
| -------------- |:-------------: | ----------:|-----: |
| PC             | 支持（延迟大）  | 支持       | 支持  |
| iOS/Androd     | 支持（延迟大）  | 不支持     | 不支持|