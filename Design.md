## 前言
若想将一 RGB 的像素值封装成 JPEG 输出, 主要需要经过如下几步

色彩空间的转化 -> 离散余弦变换DCT -> 数据量化(Quantization) -> 压缩编码

为了更好的实现 JPEG 压缩, 这里主要探究一下**不同的压缩编码在性能上的表现**

## JPEG 压缩编码性能比较
libjpeg-turbo 支持的编码算法如下
- 霍夫曼编码
  - 优化的霍夫曼
  - 未优化的霍夫曼
- 算术编码

**我们将压缩质量设置 5, 看看他们在空间和时间两个个维度上的表现**

### 空间与时间
```
Origin file length is 8284kb
// 未优化的霍夫曼编码
libjpeg-turbo compressed file length is 433kb, cost time is 456ms
// 优化的霍夫曼编码
libjpeg-turbo compressed file length is 260kb, cost time is 499ms
// 算术编码
libjpeg-turbo compressed file length is 148kb, cost time is 459ms
```
- 压缩率上
  - **优化的霍夫曼编码比未优化的高 30%**
  - **算术编码比优化的霍夫曼编码高 40%**
- 时间消耗上, 优化的霍夫曼编码稍慢

### 问题探究
##### 为什么算术编码比优化的霍夫曼编码压缩率高? 
- 算术编码若想完成解码需求, **需要保存原始数据的编码表和长度大小, 以及编码后的一个浮点数值**
  - 编码表的大小与数据的重复度成正相关
- 霍夫曼编码若想完成解码需求, **需要保存霍夫曼编码树和编码后的整个数据**
  - 霍夫曼树的大小与数据的重复度成正相关 

算术编码从实现上就比霍夫曼更加优秀, 它编码后的结果为一个浮点数值, 而霍夫曼编码则需要保存编码后的整个数据, 这正是算术编码比霍夫曼编码的压缩率高 40% 的原因

##### 为什么优化的霍夫曼编码比未优化的压缩率高?
优化的霍夫曼编码, 即根据源数据的计算一个霍夫曼树, 并且按照这个霍夫曼树进行霍夫曼编码, 而未优化的霍夫曼算法是直接使用 Libjpeg 提供的默认的霍夫曼树进行编码
- 优势: 省去了构建霍夫曼树和霍夫曼树映射表的过程
- 劣势: **默认的霍夫曼树为了保证通用性, 势必要考虑所有的数值(假设为 0-255), 因此这个霍夫曼树要比根据数据源构建的要大一些**

了解优化的霍夫曼编码压缩率更高的原因, 其耗时更久的疑惑也同样得以解决了

## 在 Android 上的使用
Android 的 2D 处理框架为 Skia, 在 JPEG 图像压缩上它链接了 libjpeg-turbo, 不同的是 Google 在不同的 Android 版本上的使用方式有所不同
- [Android 7.0 以下的设备未开启优化的霍夫曼编码](http://androidxref.com/6.0.1_r10/xref/external/skia/src/images/SkImageDecoder_libjpeg.cpp#onEncode)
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
了解了 Android 对 libjpeg 的使用思路, 接下来看看如何制定优化方案

### 优化方案
通过 Android 实现和上面的探究, 我们就可以明确 libjpeg-turbo 在 Android 上的使用场景了
- 在 Android 7.0 以下的设备, 其 skia 的压缩实现是使用未优化的霍夫曼编码
  - 使用优化的霍夫曼编码提升 30% 的压缩率
  - 使用算术编码来提升 40% 的压缩率
    - 使用算术编码生成的 jpeg 可能存在兼容性问题
  - 关闭快速离散余弦算法, 解决精度丢失的问题
- 在 Android 7.0 以上的设备, 其 skia 的压缩实现为使用优化的霍夫曼编码, 可以采用以下的方式优化
  - 通过使用算术编码来提升 40% 的压缩率
    - 使用算术编码生成的 jpeg 可能存在兼容性问题

以上的优化采用了时间换空间的思路, 现如今手机的性能日益强劲, 使用毫秒级的时间差异去换取更好的压缩率, 能够加快图片在网络上的传输, 个人认为还是非常值得的

### 实现代码
```
private static <OutputType, InputType> void qualityCompress(Request<InputType, OutputType> request,
                                                            Bitmap downsampledBitmap, File outputFile) throws Throwable {
    // 在 Android 7.0 以上并且未开启算术编码, 使用 skia 实现
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N && !request.isArithmeticCoding) {
        skiaCompress(request, downsampledBitmap, outputFile);
    } 
    // 在 Android 7.0 以下, 或开启了算术编码时使用我们自己的 libjpeg-turbo 实现
    else {
        libjpegTurboCompress(request, downsampledBitmap, outputFile);
    }
}
```
