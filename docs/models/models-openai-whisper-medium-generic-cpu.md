# openai-whisper-medium-generic-cpu

## Overview 

This model is an optimized version of Whisper Medium for local inference. Optimized models are published here in ONNX format to run on CPU devices, including server platforms, desktops, and mobile, with the precision best suited to each of these targets.

> Review the [original model card](https://huggingface.co/openai/whisper-medium) for details on training data, evaluation metrics, license, intended uses, limitations, and bias before using the model.

# Model Description
- **Developed by:** Microsoft
- **Model type:** ONNX
- **License:** apache-2.0
- **Model Description:** This is a conversion of the whisper-medium model for local inference.
- **Disclaimer:** Model is only an optimization of the base model, any risk associated with the model is the responsibility of the user of the model. Please verify and test for your scenarios. There may be a slight difference in output from the base model with the optimizations applied. Note that optimizations applied are distinct from fine tuning and thus do not alter the intended uses or capabilities of the model.

# Base Model Information
See Hugging Face model [Whisper Medium](https://huggingface.co/openai/whisper-medium) for details.

**Version**: 3

### Tags 

`foundryLocal`  `license : apache-2.0`  `licenseDescription : This model is provided under the License Terms available at https://www.apache.org/licenses/LICENSE-2.0.html.`  `author : Microsoft`  `inputModalities : audio`  `outputModalities : text`  `task : automatic-speech-recognition`  `maxOutputTokens : 2048`  `alias : whisper-medium`  `directoryPath : v3`  `promptTemplate : {"prompt": "<|startoftranscript|> <|en|> <|transcribe|> <|notimestamps|>"}`  `contextLength : 448`  `capabilities`  `supportsReasoning`  `reasoningStart`  `reasoningEnd`  `minFLVersion : 0.0.0`  `disable-maap : true` 

**View in Studio**: [https://ml.azure.com/registries/azureml/models/openai-whisper-medium-generic-cpu/version/3](https://ml.azure.com/registries/azureml/models/openai-whisper-medium-generic-cpu/version/3)

**License**: apache-2.0