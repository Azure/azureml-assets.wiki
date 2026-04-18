# phi-3-mini-128k-instruct-vitis-npu

## Overview 

This model is an optimized version of Phi-3-mini-128k-instruct to enable local inference on AMD NPUs. This model uses RTN quantization.

# Model Description
- **Developed by:** Microsoft
- **Model type:** ONNX
- **License:** MIT
- **Model Description:** This is a conversion of the Phi-3-mini-128k-instruct for local inference on AMD NPUs.
- **Disclaimer:** Model is only an optimization of the base model, any risk associated with the model is the responsibility of the user of the model. Please verify and test for your scenarios. There may be a slight difference in output from the base model with the optimizations applied. Note that optimizations applied are distinct from fine tuning and thus do not alter the intended uses or capabilities of the model.

# Base Model Information
See Hugging Face model [Phi-3-Mini-128K-Instruct](https://huggingface.co/microsoft/Phi-3-Mini-128K-Instruct) for details.

**Version**: 2

### Tags 

`foundryLocal`  `license : MIT`  `licenseDescription : This model is provided under the License Terms available at <https://huggingface.co/microsoft/Phi-3-mini-128k-instruct/blob/main/LICENSE>.`  `author : Microsoft`  `inputModalities : text`  `outputModalities : text`  `task : chat-completion`  `maxOutputTokens : 2048`  `alias : phi-3-mini-128k`  `directoryPath : v2`  `promptTemplate : {"system": "<|system|>\n{Content}<|end|>", "user": "<|user|>\n{Content}<|end|>", "assistant": "<|assistant|>\n{Content}<|end|>", "prompt": "<|user|>\n{Content}<|end|>\n<|assistant|>"}`  `contextLength : 131072`  `capabilities`  `supportsReasoning`  `reasoningStart`  `reasoningEnd`  `minFLVersion : 0.0.0`  `disable-maap : true` 

**View in Studio**: [https://ml.azure.com/registries/azureml/models/phi-3-mini-128k-instruct-vitis-npu/version/2](https://ml.azure.com/registries/azureml/models/phi-3-mini-128k-instruct-vitis-npu/version/2)

**License**: MIT