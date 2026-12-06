# 将图像转换为遮罩

![Convert Image to Mask node](media/ConvertImageToMask.svg){ align=right width=450 }

将图像转换为遮罩节点允许用户从图像的特定通道创建遮罩。这对于想要控制图像特定区域的编辑或处理特别有用，例如只对图像的某一部分应用效果或调整。

## 输入

`image`

:   要转换为遮罩的像素图像。

`channel`

:   要用作遮罩的通道。

## 输出

`MASK`

:   由图像通道创建的遮罩。

## 示例

将图像转换为遮罩的操作非常直接。首先，你需要准备一个图像，并确定你想要用作遮罩的特定通道。以下是一个简单的工作流程示例：

1. 将你想要转换的图像连接到`image`输入。
2. 选择你想要用作遮罩的通道（红色、绿色、蓝色或透明度）。
3. 节点将处理输入的图像，并在`MASK`输出中提供相应通道的遮罩。

这在许多图像处理任务中都非常有用，特别是在需要精确控制应用于图像哪个部分的效果时。

<div style="overflow: hidden;">
<img src="../../media/convertImageToMaskExample.png" style="transform: scale(1.2) translate(-5%, 15%);">
</div>

这样，你就可以利用图像的不同通道来创建精确的遮罩，进一步提高你的图像编辑能力和精度。
