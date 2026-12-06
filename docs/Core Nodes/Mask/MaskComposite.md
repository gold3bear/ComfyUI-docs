# 遮罩合成

![Mask Composite node](media/MaskComposite.svg){ align=right width=450 }

遮罩合成节点可以用来将一个遮罩粘贴到另一个遮罩中。

!!! info
    在ComfyUI中，坐标系统的原点位于左上角。

## 输入

`destination`

:   将要被粘贴的遮罩。

`source`

:   要粘贴的遮罩。

`x`

:   粘贴遮罩的x坐标，单位为像素。

`y`

:   粘贴遮罩的y坐标，单位为像素。

`operation`

:   粘贴遮罩的方式。

## 输出

`MASK`

:   包含粘贴到`destination`中的`source`的新遮罩合成。

## 示例

遮罩合成节点非常适用于需要将一个遮罩层叠到另一个上的场景，尤其是当您想要在图像的特定部分应用不同的效果或调整时。以下是一个简单的使用案例：

在此工作流中，我们有两个遮罩 - 一个是主遮罩（destination），另一个我们希望粘贴到主遮罩上的次遮罩（source）。

1. 将主遮罩连接到`destination`输入。
2. 将要粘贴的遮罩连接到`source`输入。
3. 在`x`和`y`输入中设置坐标，确定次遮罩在主遮罩上的位置。
4. 选择`operation`以确定粘贴时如何合并遮罩。例如，“正常”会简单地将次遮罩放在主遮罩上，“相加”会合并遮罩的亮度值等。

输出的遮罩将是次遮罩粘贴到主遮罩上的结果，根据所选择的操作方式，可能会有不同的视觉效果。

此节点非常适用于复杂的图像处理任务，其中需要精确控制应用于图像不同部分的效果。

<div style="overflow: hidden;">
<img src="../../media/maskCompositeExample.png" style="transform: scale(1.2) translate(-5%, 15%);">
</div>

这种方法提供了一种高度可定制的方式来合并遮罩，为图像编辑提供更多的灵活性和控制。
