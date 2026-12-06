# 纯色遮罩 Solid Mask

![Solid Mask node](media/SolidMask.svg){ align=right width=450 }

纯色遮罩节点可以用来创建一个填充了单一值的纯色遮罩。

## 输入

`value`

:   填充遮罩的值。

`width`

:   遮罩的宽度。

`height`

:   遮罩的高度。

## 输出

`MASK`

:   填充了单一值的遮罩。

## 示例

纯色遮罩节点在您需要为整个图像或特定区域创建统一遮罩时非常有用，尤其是在需要遮蔽背景或仅对图像的特定部分应用效果时。以下是一个简单的使用案例：

1. 将您想要填充的值输入到`value`中，该值范围从0（完全透明）到1（完全不透明）。
2. 输入您期望的遮罩`width`和`height`，通常这会与您工作的图像尺寸相匹配。
3. 节点会生成一个填充了所选值的纯色遮罩，可以被应用到其他节点，例如遮罩合成节点或KSampler节点。

<div style="overflow: hidden;">
<img src="../../media/solidMaskExample.png" style="transform: scale(1.2) translate(-5%, 15%);">
</div>

这个纯色遮罩可以用作其他遮罩操作的基础，或者直接用来控制图像的哪些部分应该被采样器处理或保留。
