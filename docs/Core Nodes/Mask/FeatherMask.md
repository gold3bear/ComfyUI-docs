# 羽化遮罩

![Feather Mask node](media/FeatherMask.svg){ align=right width=450 }

羽化遮罩节点用于对遮罩进行羽化处理，使遮罩边缘更加柔和，以实现更自然的过渡。

## 输入

`mask`

:   需要进行羽化处理的遮罩。

`left`

:   左侧边缘的羽化量。

`top`

:   顶部边缘的羽化量。

`right`

:   右侧边缘的羽化量。

`bottom`

:   底部边缘的羽化量。

## 输出

`MASK`

:   经过羽化处理的遮罩。

## 示例

羽化遮罩是在图像处理和合成中实现柔和边缘效果的重要工具，特别是当将两个图像层叠加或融合时，羽化可以使边缘之间的过渡更加自然。以下是一个简单的使用案例：

1. 将您想要羽化的遮罩连接到`mask`输入。
2. 根据需要设置`left`、`top`、`right`和`bottom`，这些值确定了各个方向上羽化效果的强度。
3. 节点会生成一个新的羽化遮罩，可以被进一步用在图像融合或其他视觉效果中。

<div style="overflow: hidden;">
<img src="../../media/featherMaskExample.png" style="transform: scale(1.2) translate(-5%, 15%);">
</div>

此羽化遮罩可用于平滑遮罩的硬边缘，避免图像合成时出现不自然的硬线条或过渡。
