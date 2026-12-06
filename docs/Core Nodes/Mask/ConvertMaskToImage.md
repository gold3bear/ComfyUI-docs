# 将遮罩转换为图像

![Convert Mask to Image node](media/ConvertMaskToImage.svg){ align=right width=450 }

将遮罩转换为图像节点可用于将遮罩转换为灰度图像。这在需要将遮罩以图像形式可视化或进一步处理时非常有用，比如在图像编辑或分析中。

## 输入

`mask`

:   要转换为图像的遮罩。

## 输出

`IMAGE`

:   来自遮罩的灰度图像。

## 示例

将遮罩转换为图像节点的使用非常直接，只需将遮罩连接到输入端，节点就会输出对应的灰度图像。以下是一个简单的工作流程示例，展示了如何将遮罩转换为图像：

1. 将您要转换的遮罩连接到`mask`输入。
2. 节点将处理输入的遮罩，并在`IMAGE`输出中提供对应的灰度图像。

此节点特别适用于需要在其他图像处理应用中使用遮罩或将其用于展示的情况。

<div style="overflow: hidden;">
<img src="../../media/convertMaskToImageExample.png" style="transform: scale(1.2) translate(-5%, 15%);">
</div>

通过这种方式，你可以很容易地将遮罩转换为标准的图像格式，进一步扩展了你的图像处理和分析工具集。
