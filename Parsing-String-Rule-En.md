
### All filters can be done by the filter effect rule string. (Editor: https://github.com/wysaid/cge-tools )

# EffectString rule:

Each step should start with '@'，and followed by the function name. There can be any spaces between them.

For example: "@ method" and "@method" are both valid。There can be some characters after the 'method' separated by spaces. 

The characters between the 'method' and the next '@' will be passed to the paired parser.

The rule string looks like this: 

>"@ method0 &lt;args_for_method0&gt; @ method1 &lt;args_for_method1&gt; @ method2 &lt;args_for_method2&gt; ..."
>
>&lt;args_for_method*&gt; represents for the additional arguments for the method*.

## 1. curve

#### curve format: "@curve &lt;arg1&gt; &lt;arg2&gt; ... &lt;argN&gt;"

&lt;argN&gt; has two kind: 

```
① "RGB (x1, y1) (xn, yn)", 
② "R (rx1, ry1) ... (rxn, ryn) G (gx1, gy1) ... (gxn, gyn) B (bx1, by1)...(bxn, byn)"

The range of the numbers should be [0, 255].
```

The R，G，B stands for the red, green and blue channel. 

The RGB stands for all the three channels.

The points after the channel name are the control points of that channel.

There can be any spaces between each parameter.

> The best way to generate the rule string of curve is using [cge-tools](https://github.com/wysaid/cge-tools). 

Example: 

```
① To apply a curve-filter with control point (0, 0) (100, 200) (255, 255), 

The rule string is: "@curve RGB(0, 0) (100, 200) (255, 255)".

② To apply a curve-filter with control point of 
   R channel (0, 0) (100, 150) (255, 255), 
   RGB channel (0, 0) (200, 150) (255, 255),
   
The rule string is: 
"@curve R(0, 0) (50, 25) (255, 255) G(0, 0) (100, 150) (255, 255) RGB(0, 0) (200, 150) (255, 255)".
```

PS: if there are some continuous curve filters, you can combine them to one curve function. 

This will reduce the processing time. 

For example, if you're doing both of the two curve function above(example ① and ②) continuously, 

You can write your rule like this: "@curve RGB(0, 0) (100, 200) (255, 255) R(0, 0) (50, 25) (255, 255) G(0, 0) (100, 150) (255, 255) RGB(0, 0) (200, 150) (255, 255)"

## 2. blend

### 2.1 normal blend

#### blend format: "@blend &lt;function&gt; &lt;texture&gt; &lt;intensity&gt;"

This function will scale the blending image to fit the dst image.

Values for &lt;function&gt; should be:

```

Tips: "[XXX]" means you can use XXX for short.

  mix
  dissolve [dsv];

  darken [dk]
  multiply [mp]
  colorburn [cb]
  linearburn [lb]
  darkercolor [dc]

  lighten [lt]
  screen [sr]
  colordodge [cd]
  lineardodge [ld]
  lightercolor [lc]

  overlay [ol]
  softlight [sl]
  hardlight [hl]
  vividlight [vvl]
  linearlight [ll]
  pinlight [pl]
  hardmix [hm]

  difference [dif]
  exclude [ec]
  subtract [sub]
  divide [div]

  hue
  saturation [sat]
  color [cl]
  luminosity [lum]

  /// The three blend mode can not be found in the wiki.

  add // just add the src&dst

  addrev //src.rgb * (1.0 - dst.a) + dst.rgb

  //mix(src.rgb, vec3(dot(src.rgb, vec3(0.299, 0.587, 0.114))), dst.a)
  //Note: dst.rgb is not used.
  colorbw
```

The meaning of the blend modes can be seen at [blend mode wiki](https://en.wikipedia.org/wiki/Blend_modes)

&lt;texture&gt; means the resource image name with postfix. e.g. "demo.png".

&lt;intensity&gt; means blend intensity. Range: (0, 100&#93;.

Example: 

```
To do a 80% overlay blending with the resource image "src.jpg":

"@blend ol src.jpg 80"
"@blend overlay src.jpg 80"

Both of the above strings are OK. 
If you have set the image-loading callback, 
the name string "src.jpg" will be passed to your callback.
If your callback returns the right image, you will get the right result.
Or the filter may be invalid. 
Please see the demo for more details.
```

### 2.2 krblend

#### krblend format: "@krblend &lt;function&gt; &lt;texture&gt; &lt;intensity&gt;"

&lt;function&gt; &lt;texture&gt; &lt;intensity&gt; are the same to [normal blend](#21-normal-blend)

>krblend will keep the resource image's aspect ratio while blending. (like AspectFill)

### 2.3 pixblend

#### pixblend format: "@pixblend &lt;function&gt; &lt;color&gt; &lt;intensity&gt;"

&lt;function&gt; &lt;intensity&gt; are the same to [normal blend](#21-normal-blend)

&lt;color&gt; including four float number, stands for a color's four channels(r, g, b, a). Range: &#91;0, 1&#93; or &#91;0, 255&#93;

Note: if the alpha of the provided color is bigger than 1.0, the four channels of the color will be divided by 255.0. 

e.g. the color RGBA(255, 0, 0, 255) is the same to RGBA(1, 0, 0, 1).

Example:

```
To do a 90% overlay blending with the color RGBA(255, 0, 0, 255):

"@pixblend overlay 1 0 0 255 90"
"@pixblend overlay 255 0 0 255 90"
```

### 2.4 selfblend

#### selfblend format: "@selfblend &lt;function&gt; &lt;intensity&gt;"

&lt;function&gt; &lt;intensity&gt; are the same to [normal blend](#21-normal-blend)

"selfblend" will blend with the origin image.

## 3. adjust

### adjust format: "@adjust &lt;function&gt; &lt;arg1&gt;...&lt;argN&gt;"

Values for  &lt;function&gt;:

```
brightness (亮度): 后接一个参数 intensity, 范围 &#91;-1, 1&#93;

contrast (对比度): 后接一个参数 intensity, 范围 intensity &gt; 0, 当 intensity = 0 时为灰色图像, intensity = 1 时为无效果, intensity &gt; 1 时加强对比度.

saturation (饱和度): 后接一个参数 intensity, 范围 intensity &gt; 0, 当 intensity = 0 时为黑白图像, intensity = 1 时为无效果， intensity &gt; 1 时加强饱和度

monochrome (黑白): 后接六个参数, 范围 &#91;-2, 3&#93;, 与photoshop一致。参数顺序分别为: red, green, blue, cyan, magenta, yellow

sharpen (锐化): 后接一个参数 intensity, 范围 &#91;0, 10&#93;, 当intensity为0时无效果
blur (模糊): 后接一个参数 intensity, 范围 &#91;0, 1&#93;, 当 intensity 为0时无效果

whitebalance (白平衡): 后接两个参数 temperature (范围：&#91;-1, 1&#93;, 0为无效果) 和 tint (范围: &#91;0, 5&#93;, 1 为无效果)

shadowhighlight&#91;shl&#93; (阴影&amp;高光): 后接两个参数 shadow(范围: &#91;-200, 100&#93;, 0为无效果) 和 highlight(范围: &#91;-100, 200&#93;, 0为无效果)

hsv : 后接六个参数red, green, blue, magenta, yellow, cyan. 六个参数范围均为 &#91;-1, 1&#93;
hsl : 后接三个参数hue, saturation, luminance， 三个参数范围均为 &#91;-1, 1&#93;

level (色阶): 后接三个参数 dark, light, gamma, 范围均为&#91;0, 1&#93;, 其中 dark &lt; light

exposure (曝光) : 后接一个参数 intensity, 范围 &#91;-10, 10&#93;

colorbalance (色彩平衡): 后接三个参数 redShift &#91;-1, 1&#93;, greenShift &#91;-1, 1&#93;, blueShift &#91;-1, 1&#93;. (添加日期: 2015-3-30)

lut (lookup table) 方法提供通用的lut滤镜解决方案, 格式: "@lookup &lt;lut_image_name&gt;", lut_image_name 表示用于查找的图片文件名(参见demo).
```
注: &#91;&#93; 中的表示该值的缩写，可以使用缩写代替原本过长的参数值。
&lt;arg*&gt; 表示该方法所需的参数，具体范围请参考相关class。 &lt;arg*&gt;的个数与具体&lt;function&gt;有关，

7. cvlomo方法参数解释： @cvlomo方法包含了子方法curve。格式 "@cvlomo &lt;vignetteStart&gt; &lt;vignetteEnd&gt; &lt;colorScaleLow&gt; &lt;colorScaleRange&gt; &lt;saturation&gt; &lt;curve&gt;"
&lt;vignetteStart&gt;和&lt;vignetteEnd&gt;均为大于0的小数，一般小于1。
&lt;colorScaleLow&gt; &lt;colorScaleRange&gt; 均为大于0的小数，一般小于1。 用于调整图像
&lt;saturation&gt; 0~1之间的小数， 设置图像饱和度。
参数&lt;curve&gt; 为一个完整的curve方法，但是不添加@curve 标记。
例： "@cvlomo 0.2 0.8 0.1 0.2 1 RGB(0, 0) (255, 255)"

8. colorscale方法参数解释: @colorscale方法格式为 "@colorscale &lt;low&gt; &lt;range&gt; &lt;saturation&gt;"
注: colorscale方法需要进行CPU计算，较影响速度。

9. vignette 方法参数解释： @vignette方法格式为 "@vignette &lt;low&gt; &lt;range&gt; &lt;centerX&gt; &lt;centerY&gt;
注: 其中low和range是必须选项，centerX和centerY是可选项，若不填，则默认为0.5。 centerX和centerY必须同时存在才生效。
例： "@vignette 0.1 0.9" , "@vignette 0.1 0.9 0.5 0.5" 

10. colormul 方法参数解释： @colormul方法格式为 "@colormul &lt;function&gt; &lt;arg1&gt; ...&lt;argN&gt;"
参数&lt;function&gt;值目前有 "flt", "vec" 和 "mat"。
当&lt;function&gt;为flt时， 后面跟一个参数 &lt;arg&gt;，将对所有像素执行乘法.
当&lt;function&gt;为vec时，后面跟三个参数&lt;arg1&gt; &lt;arg2&gt; &lt;arg3&gt;，将对所有像素分别执行rgb分量各自相乘。
当&lt;function&gt;为mat时，后面跟九个参数&lt;arg1&gt;...&lt;argN&gt;，将对所有像素分别执行矩阵的rgb分量进行矩阵乘法。

11. special方法参数解释: @special方法格式为 "@special &lt;N&gt;"
其中参数&lt;N&gt; 为该特效的编号。
此类用于处理所有不具备通用性的特效。直接重新编写一个processor以解决。

12. lomo方法参数解释：格式 "@lomo &lt;vignetteStart&gt; &lt;vignetteEnd&gt; &lt;colorScaleLow&gt; &lt;colorScaleRange&gt; &lt;saturation&gt; &lt;isLinear&gt;"
&lt;vignetteStart&gt;和&lt;vignetteEnd&gt;均为大于0的小数，一般小于1。
&lt;colorScaleLow&gt; &lt;colorScaleRange&gt; 均为大于0的小数，一般小于1。 用于调整图像
&lt;saturation&gt; 0~1之间的小数， 设置图像饱和度。
&lt;isLinear&gt; 0或1， 设置所使用的vignette方法是否为线性增长，不写此参数则默认为0
例： "@lomo 0.2 0.8 0.1 0.2 1 0"

======编号13 以前使用到的特效依赖库版本： 0.2.1.x =========

13. vigblend 方法参数解释: @vigblend方法格式为 "@vigblend &lt;function&gt; &lt;color&gt; &lt;intensity&gt; &lt;low&gt; &lt;range&gt; &lt;centerX&gt; &lt;centerY&gt; &#91;kind&#93;"
&#91;isLinear&#93; 参数为可选参数, 默认为0
0: 线性增强，vignette本身不包含alpha通道（alpha通道为1）
1: 线性增强，vignette本身以alpha通道形成渐变
2: 二次增强，vignette本身不包含alpha通道（alpha通道为1）
3: 二次增强，vignette本身以alpha通道形成渐变
例："@vigblend ol 0 0 0 1 50 0.02 0.45 0.5 0.5 0"
    "@vigblend mix 10 10 30 255 100 0 1.5 0.5 0.5 0",
    "@vigblend mix 10 10 30 255 100 0 1.5 0.5 0.5 1",
    "@vigblend mix 10 10 30 255 100 0 1.5 0.5 0.5 2",
    "@vigblend mix 10 10 30 255 100 0 1.5 0.5 0.5 3",
注：其他参数含义以及用法参考 pixblend 方法以及 vignette 方法。


======↑此注释以上编号使用的特效库依赖版本 0.3.2.1

14. selcolor (selective color) 方法参数解释: @selcolor方法格式："@selcolor &lt;color1&gt; &lt;colorargs1&gt; ...&lt;colorN&gt; &lt;colorargsN&gt;"
其中&lt;colorN&gt;为选择的颜色， 有效参数包括：
red, green, blue, cyan, magenta, yellow, white, gray, black.

&lt;colorargsN&gt; 为对选择颜色所做出的调整， 格式为
(cyan, magenta, yellow, key)   范围： &#91;-1, 1&#93;
每一个&lt;colorargsN&gt; 为使用括号括起来的四个参数， 如果该参数未作调整， 则写0

======↑新增加 2014-11-12

15. style 方法参数解释: @style 方法格式为 "@style &lt;function&gt; &lt;arg1&gt; ... &lt;argN&gt;"
&lt;function&gt;值目前有

crosshatch (交叉阴影): 后接两个参数 spacing 范围&#91;0, 0.1&#93; 和 lineWidth 范围(0, 0.01&#93;

edge (sobel查找边缘): 后接两个参数 mix 范围&#91;0, 1&#93; 和 stride 范围(0, 5&#93;

emboss (浮雕): 后接三个参数 mix 范围&#91;0, 1&#93;, stride 范围&#91;1, 5&#93; 和 angle 范围&#91;0, 2π&#93;

halftone (半调): 后接一个参数 dotSize 范围 &gt;= 1

haze (雾): 后接三个参数 distance 范围&#91;-0.5, 0.5&#93;, slope 范围 &#91;-0.5, 0.5&#93; 和 color (参数 color包含三个分量， 分别表示r, g, b， 范围均为&#91;0, 1&#93; )

polkadot (圆点花样): 后接一个参数 dotScaling 范围 (0, 1&#93;

sketch (素描): 后接一个参数 intensity &#91;0, 1&#93;

max (最大值) 暂无参数

min (最小值) 暂无参数

mid (中值) 暂无参数

======↑新增加 2015-2-5

16. beautify 方法参数解释: @beautify 方法格式为 "@beautify &lt;function&gt; &lt;arg1&gt;...&lt;argN&gt;"

&lt;function&gt;值 目前有

bilateral (双边滤波): 后接 三个参数 模糊半径(blurScale) 范围&#91;-100, 100&#93;, 色彩容差(distanceFactor) 范围&#91;1, 20&#93; 和 重复次数(repeat times) 范围 &gt;= 1
                      其中 重复次数为可选参数， 如果不填， 则默认为 1

face (美颜): 后接一个或三个参数 美颜强度(intensity) 范围 (0, 1&#93;, 为0无效果, 相片宽(width), 相片高(height)
其中 相片宽高不填的情况下默认 720x1280
例: "@beautify face 1 720 1280"

======↑新增加 2015-3-19

17. 新增功能性方法 unpack, 使用方式为 在整个配置的开头加入 #unpack
   作用： 将去除MultipleEffects包装， 直接把解析出来的所有特效直接加入整个handler.

======↑新增加 2015-8-7

18. blur 方法参数解释
   新增以 @blur 方法， 专门提供各类模糊算法, 格式: "@blur &lt;function&gt; &lt;arg1&gt; ... &lt;argN&gt;"

&lt;function&gt;值目前有

lerp (lerp blur): 后接两个个参数 模糊级别&#91;0, 1&#93;, 模糊基数 &#91;0.6, 2.0&#93;


======↑新增加 2015-8-8

19. dynamic 方法参数解释
   新增 @dynamic 方法， 专门提供各种动态滤镜效果， 格式: "@dynamic &lt;function&gt; &lt;arg1&gt; ... &lt;argN&gt;"
   注意: 特效编辑器不提供 dynamic 方法的编辑

wave (动态波纹, 2015-11-18加入) 后接1, 3, 或4个参数
①若后接一个参数，波纹动态，该参数表示 autoMotionSpeed, 也就是自动更新速度. (具体参见wave filter定义)
②若后接三个参数, 波纹静态, 第一个参数表示 motion, 第二个表示 angle, 第三个表示 strength(具体参见wave filter定义)
③若后接四个参数, 波纹动态，前三个参数含义与②一致, 第四个参数表示 autoMotionSpeed

即， 后接一个参数的情况下， 相当于 motion, angle和strength 都使用默认值.

======↑新增加 2015-11-18

20. motionFlow (动作延迟, 可缩写mf) 后接2个参数: "@dynamic mf &lt;totalFrames&gt; &lt;frameDelay&gt;"