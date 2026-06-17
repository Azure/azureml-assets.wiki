# qwen3.5-2b-text-generic-gpu

## Overview 

This model is an optimized text-only version of Qwen3.5-2B to enable local inference on GPUs with WebGPU. This model uses RTN quantization.

# Model Description
- **Developed by:** Microsoft
- **Model type:** ONNX
- **License:** apache-2.0
- **Model Description:** This is a conversion of the Qwen3.5-2B text model for local inference on GPUs with WebGPU.
- **Disclaimer:** Model is only an optimization of the base model, any risk associated with the model is the responsibility of the user of the model. Please verify and test for your scenarios. There may be a slight difference in output from the base model with the optimizations applied. Note that optimizations applied are distinct from fine tuning and thus do not alter the intended uses or capabilities of the model.

# Base Model Information
See Hugging Face model [Qwen3.5-2B](https://huggingface.co/Qwen/Qwen3.5-2B) for details.


**Version**: 3

### Tags 

`capabilities : reasoning,tool-calling`  `supportsReasoning : true`  `reasoningStart : <think>`  `reasoningEnd : </think>`  `contextLength : 262144`  `minFLVersion : 1.2.0`  `disable-maap : true` 

**View in Studio**: [https://ml.azure.com/registries/azureml/models/qwen3.5-2b-text-generic-gpu/version/3](https://ml.azure.com/registries/azureml/models/qwen3.5-2b-text-generic-gpu/version/3)