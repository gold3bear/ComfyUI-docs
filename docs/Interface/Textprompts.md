# Textprompts 文本提示

ComfyUI 提供了多种方式来微调您的提示，以更好地反映您的意图。

## 提高和降低权重

通过使用以下语法将提示的指定部分括在括号中，可以提高或降低提示部分的重要性：`(prompt:weight)`。例如，如果我们有一个提示 `flowers inside a blue vase`，并且我们希望扩散模型强调花卉，我们可以尝试将我们的提示改写为：`(flowers:1.2) inside a blue vase`。嵌套循环会相乘它们内部的权重，例如在提示 `((flowers:1.2):.5) inside a blue vase` 中，花朵最终获得 0.6 的权重。仅使用括号而不指定权重是 `(prompt:1.1)` 的简写，例如 `(flower)` 等于 `(flower:1.1)`。要在提示中使用括号，它们必须被转义，例如 `\(1990\)`。ComfyUI 也可以通过快捷键 ++ctrl+arrow-up++ 和 ++ctrl+arrow-down++ 为提示的选定部分添加适当的加权语法。这些快捷方式提高或降低权重的量可以在设置中调整。

## 使用文本反转嵌入

文本反转是定制的 CLIP 嵌入，体现了某些概念。可以通过使用以下语法在提示中引用文本反转：`embedding:name`，其中 name 是嵌入文件的名称。

## 添加随机选择

可以让 ComfyUI 在排队时使用以下语法随机选择提示的某些部分：`{choice1|choice2|...}`。例如，如果我们想让 ComfyUI 随机选择一组颜色中的一种，我们可以在我们的提示中添加以下内容：`{red|blue|yellow|green}`。
