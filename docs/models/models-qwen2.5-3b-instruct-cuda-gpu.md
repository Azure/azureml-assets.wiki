# qwen2.5-3b-instruct-cuda-gpu

## Overview 

This model is an optimized version of Qwen2.5-3B-Instruct to enable local inference on CUDA GPUs. This model uses RTN quantization.

# Model Description
- **Developed by:** Microsoft
- **Model type:** ONNX
- **License:** apache-2.0
- **Model Description:** This is a conversion of the Qwen2.5-3B-Instruct for local inference on CUDA GPUs.
- **Disclaimer:** Model is only an optimization of the base model, any risk associated with the model is the responsibility of the user of the model. Please verify and test for your scenarios. There may be a slight difference in output from the base model with the optimizations applied. Note that optimizations applied are distinct from fine tuning and thus do not alter the intended uses or capabilities of the model.

# Base Model Information
See Hugging Face model [Qwen2.5-3B-Instruct](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct) for details.

**Version**: 2

### Tags 

`foundryLocal : hide`  `license : apache-2.0`  `licenseDescription : This model is provided under the License Terms available at <https://huggingface.co/Qwen/Qwen2.5-3B-Instruct/blob/main/LICENSE>.`  `author : Microsoft`  `inputModalities : text`  `outputModalities : text`  `task : chat-completion`  `maxOutputTokens : 2048`  `alias : qwen2.5-3b`  `directoryPath : v2`  `promptTemplate : {"system": "<|system|>\n{Content}<|end|>", "user": "<|user|>\n{Content}<|end|>", "assistant": "<|assistant|>\n{Content}<|end|>", "prompt": "<|user|>\n{Content}<|end|>\n<|assistant|>"}`  `supportsToolCalling : true`  `toolCallStart : <tool_call>`  `toolCallEnd : </tool_call>`  `toolRegisterStart : <tools>`  `toolRegisterEnd : </tools>`  `toolResponseStart : <tool_response>`  `toolResponseEnd : </tool_response>`  `capabilities : tool-calling`  `supportsReasoning`  `reasoningStart`  `reasoningEnd`  `contextLength : 32768`  `minFLVersion : 0.0.0`  `disable-maap : True` 

**View in Studio**: [https://ml.azure.com/registries/azureml/models/qwen2.5-3b-instruct-cuda-gpu/version/2](https://ml.azure.com/registries/azureml/models/qwen2.5-3b-instruct-cuda-gpu/version/2)

**License**: apache-2.0