# KSampler 高级

![KSampler Advanced节点](media/KSamplerADV.svg){ align=right width=450 }

KSampler Advanced节点是[KSampler](KSampler.md)节点的更高级版本。尽管KSampler节点总是向潜像中添加噪声，然后完全去除加噪后的潜像，但KSampler Advanced节点提供了额外的设置来控制这种行为。可以通过`add_noise`设置告诉KSampler Advanced节点不向潜像中添加噪声。它还可以通过`return_with_leftover_noise`设置返回部分去噪后的图像。与KSampler节点不同，此节点没有`denoise`设置，但这个过程是由`start_at_step`和`end_at_step`设置控制的。这使得例如将部分去噪的潜在图像交给另一个KSampler Advanced节点来完成过程成为可能。

!!! 提示

    假设`end_at_step >= steps`，KSampler Advanced节点将以与KSampler节点具有以下`denoise`设置的完全相同的方式去噪潜像：

    `denoise = (steps - start_at_step) / steps`

## 输入

`Model`

:   用于去噪的模型

`Positive`

:   正面调节。

`Negative`

:   负面调节。

`latent_image`

:   将被去噪的潜像。

`add_noise`

:   是否在去噪前向潜像中添加噪声。启用时，节点将为给定的起始步骤注入适当的噪声。

`seed`

:   用于创建噪声的随机种子。

`control_after_generate`

:   提供在每个提示后更改上述种子号的能力。节点可以`randomize`、`increment`、`decrement`或保持种子号`fixed`。

`steps`

:   计划中的步骤数。允许采样器进行的步骤越多，结果就越准确。有关如何选择适当步骤数的好的指导方针，请参见[samplers](samplers.md)页面。

`cfg`

:   无分类器指导(cfg)比例决定了采样器在实现提示内容到最终图像中应该有多积极。更高的比例迫使图像更好地代表提示，但设置过高的比例会对图像的质量产生负面影响。

`sampler_name`

:   要使用的采样器，有关可用采样器的更多详细信息，请参见[samplers](samplers.md)页面。

`scheduler`

:   要使用的计划类型，有关可用计划的更多详细信息，请参见[samplers](samplers.md)页面。

`start_at_step`

:   确定在计划的哪一步开始去噪过程。

`end_at_step`

:   确定在哪一步结束去噪。当此设置超过`steps`时，计划将在`steps`处结束

`return_with_leftover_noise`

:   禁用时，KSampler Advanced将尝试在最后一步完全去除潜像中的噪声。根据此操作跳过计划中的多少步骤，输出可能不准确且质量较低。


## 输出

`LATENT`

:   去噪后的潜像。

## 示例

正在建设中
