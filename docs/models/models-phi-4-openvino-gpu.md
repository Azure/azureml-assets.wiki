# phi-4-openvino-gpu

## Overview 

This model is an optimized version of Phi-4 to enable local inference on Intel GPUs. This model uses RTN quantization.

# Model Description
- **Developed by:** Microsoft
- **Model type:** ONNX
- **License:** MIT
- **Model Description:** This is a conversion of the Phi-4 for local inference on Intel GPUs.
- **Disclaimer:** Model is only an optimization of the base model, any risk associated with the model is the responsibility of the user of the model. Please verify and test for your scenarios. There may be a slight difference in output from the base model with the optimizations applied. Note that optimizations applied are distinct from fine tuning and thus do not alter the intended uses or capabilities of the model.

# Base Model Information
See Hugging Face model [Phi-4](https://huggingface.co/microsoft/Phi-4) for details.

**Version**: 2

### Tags 

`foundryLocal`  `license : MIT`  `licenseDescription : This model is provided under the License Terms available at <https://huggingface.co/microsoft/Phi-4/blob/main/LICENSE>.`  `author : Microsoft`  `inputModalities : text`  `outputModalities : text`  `task : chat-completion`  `maxOutputTokens : 2048`  `alias : phi-4`  `directoryPath : v2`  `promptTemplate : {"system": "<|system|>\n{Content}<|im_end|>", "user": "<|user|>\n{Content}<|im_end|>", "assistant": "<|assistant|>\n{Content}<|im_end|>", "prompt": "<|user|>\n{Content}<|im_end|>\n<|assistant|>"}`  `contextLength : 16384`  `capabilities`  `supportsReasoning`  `reasoningStart`  `reasoningEnd`  `minFLVersion : 0.0.0`  `disable-maap : True` 

**View in Studio**: [https://ml.azure.com/registries/azureml/models/phi-4-openvino-gpu/version/2](https://ml.azure.com/registries/azureml/models/phi-4-openvino-gpu/version/2)

**License**: MIT