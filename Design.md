## JPEG 压缩的探究
Android 的 2D 处理框架为 Skia, 在 JPEG 图像压缩上它链接了 libjpeg-turbo, 不同的是 Google 在不同的 Android 版本上会对其进行相应的优化改动
- [Android 7.0 以下的设备关闭了优化的霍夫曼编码](http://androidxref.com/6.0.1_r10/xref/external/skia/src/images/SkImageDecoder_libjpeg.cpp#onEncode)
```
jpeg_set_defaults(&cinfo);
// ... 此处未开启优化的霍夫曼压缩
#ifdef DCT_IFAST_SUPPORTED
    // 使用了快速的离散余弦变化, 丢失了精度
    cinfo.dct_method = JDCT_IFAST;
#endif
```
- [Android 7.0 以上的 skia 开启了优化的霍夫曼编码](http://androidxref.com/7.0.0_r1/xref/external/skia/src/images/SkImageDecoder_libjpeg.cpp#onEncode)
```
// 开启了优化的霍夫曼编码
cinfo.optimize_coding = TRUE;
// ...关闭了快速离散余弦, 使用了默认的离散余弦算法
```

这里主要探究一下 Andorid 的 skia 和不同编码方式的 libjpeg-turbo  在执行时间、空间、 以及压缩后效果上的差异

### 性能比较
Android 9.0 skia vs libjprg-turbo 2.0.2

为了更好的体现两者压缩表现, 这里采用了 quality 均设置为 5

#### 一) 未优化的霍夫曼编码
cinfo.optimize_coding = FLASE;
```
Origin file length is 8284kb
libjpeg-turbo compressed file length is 433kb, cost time is 456ms
Skia compressed file length is 260kb, cost time is 178ms
```
- 时间上: Skia 快 3 倍左右
- 空间上: Skia 比未开启优化的霍夫曼表压缩率高 30% 左右

##### 效果分析
从左到右依次为 原图 -> libjpeg -> skia

![未优化的霍夫曼编码](https://i.loli.net/2019/09/20/wrJvb8Kz62f1UTo.png)

效果上两者相差无几

#### 二) 优化的霍夫曼编码
cinfo.optimize_coding = FLASE;
```
Origin file length is 8284kb
libjpeg-turbo compressed file length is 260kb, cost time is 499ms
Skia compressed file length is 260kb, cost time is 167ms
```
- 时间上: Skia 快 3 倍左右
- 空间上: 完全一致

##### 效果分析
从左到右依次为 原图 -> libjpeg -> skia

![优化的霍夫曼编码](https://i.loli.net/2019/09/20/FcAD8R3LaBTIxyp.png)

效果上两者相差无几

#### 三) 算术编码
```
Origin file length is 8284kb
libjpeg-turbo compressed file length is 148kb, cost time is 459ms
Skia compressed file length is 260kb, cost time is 167ms
```
- **时间上**: Skia 快 3 倍左右
- **空间上**: 使用算术编码代替霍夫曼进行压缩, 可以看到压缩率提升了 40% 左右

##### 效果分析
从左到右依次为 原图 -> libjpeg -> skia

![算术编码](https://i.loli.net/2019/09/20/PpXjZ8LU3E9uOIb.png)

效果上两者相差无几

这里有一个细节需要注意 win10 自带图片浏览器不支持解码算术编码成的 jpeg 图片, 也就是说**使用算术编码生成的 jpeg 会存在兼容性问题**

#### 回顾
- 从压缩速度上: **Android 实现的 Skia 比我们实现的 libjpeg-turbo 快三倍**
- 从压缩率上: 
  - **算术编码的压缩率最高**
    - 存在解码兼容性问题 
  - 使用未优化的哈夫曼编码表次之
    - 在 android 7.0 之后采用这种方式 
  - 使用优化的哈夫曼编码最差
    - 在 android 7.0 之前采用这种方式 
- 从压缩后的效果上
  - 几乎相同

### 总结
通过上面的探究, 我们就可以明确 libjpeg-turbo 在 Android 上的使用场景了
- 在 Android 7.0 以下的设备, 其 skia 的压缩实现是使用未优化的霍夫曼编码
  - 通过使用 libjpeg-turbo 的优化的霍夫曼编码提升 30% 的压缩率
  - 通过使用 libjpeg-turbo 的算术编码来提升 40% 的压缩率
    - 使用算术编码生成的 jpeg 可能存在兼容性问题
  - 通过使用 libjpeg-turbo 解决快速离散余弦算法导致的精度丢失问题
- 在 Android 7.0 以上的设备, 其 skia 的压缩实现为使用优化的霍夫曼编码, 可以采用以下的方式优化
  - 通过使用 libjpeg-turbo 的算术编码来提升 40% 的压缩率
    - 使用算术编码生成的 jpeg 可能存在兼容性问题

以上的优化均采用了时间换空间的思路, 现如今手机的性能日益强劲, 使用毫秒级的时间差异去换取更好的压缩率, 能够加快图片在网络上的传输, 个人认为还是非常值得的