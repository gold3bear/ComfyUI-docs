# KSampler

![KSampler 节点](media/KSampler.svg){ align=right width=450 }

KSampler 使用提供的模型以及正向和负向条件来生成给定潜像的新版本。首先，根据给定的 `seed` 和 `denoise` 强度对潜像进行加噪，部分擦除潜像。然后使用给定的 `Model` 以及 `positive` 和 `negative` 条件作为指导，去除这些噪声，在噪声擦除图像的地方“构想”新的细节。

## 输入

`Model`

:   用于去噪的模型

`Positive`

:   正面调节。

`Negative`

:   负面调节。

`latent_image`

:   将被去噪的潜像。

`seed`

:   用于创建噪声的随机种子。

`control_after_generate`

:   提供在每个提示后更改上述种子号的能力。节点可以`randomize`、`increment`、`decrement`或保持种子号`fixed`。

`steps`

:   去噪期间使用的步骤数。允许采样器进行的步骤越多，结果就越准确。有关如何选择适当步骤数的好的指导方针，请参见[samplers](samplers.md)页面。

`cfg`

:   无分类器指导(cfg)比例决定了采样器在实现提示内容到最终图像中应该有多积极。更高的比例迫使图像更好地代表提示，但设置过高的比例会对图像的质量产生负面影响。

`sampler_name`

:   要使用的采样器，有关可用采样器的更多详细信息，请参见[samplers](samplers.md)页面。

`scheduler`

:   要使用的计划类型，有关可用计划的更多详细信息，请参见[samplers](samplers.md)页面。

`denoise`

:   应该有多少潜像信息被噪声擦除。


## 输出

`LATENT`

:   去噪后的潜像。

## 示例

KSampler 是任何工作流的核心，可用于执行文本到图像和图像到图像的生成任务。下面的示例展示了如何在图像到图像任务中使用 KSampler，通过连接一个模型、一个正面和负面嵌入以及一个潜像。注意，我们使用的去噪值小于1.0。这样，在对原始图像进行加噪时，原始图像的部分内容得以保留，指导去噪过程生成相似的图像。

<div style="overflow: hidden;">
<img src="../../media/img2imgExample.png" style="transform: scale(1.2) translate(-5%, 15%);">
</div>
```