# F1Score-Evaluator

## Overview 

| 	| |
| -- | -- |
| Score range |	Float [0-1] |
| What is this metric? | Measures the ratio of the number of shared words between the model generation and the ground truth answers. |
| How does it work? | The F1-score computes the ratio of the number of shared words between the model generation and the ground truth. Ratio is computed over the individual words in the generated response against those in the ground truth answer. The number of shared words between the generation and the truth is the basis of the F1 score: precision is the ratio of the number of shared words to the total number of words in the generation, and recall is the ratio of the number of shared words to the total number of words in the ground truth. |
| When to use it? |	Use the F1 score when you want a single comprehensive metric that combines both recall and precision in your model's responses. It provides a balanced evaluation of your model's performance in terms of capturing accurate information in the response. |
| What does it need as input? | Question, Ground Truth Answer, Generated Answer |


**Version**: 1

### Tags 

`Preview`  `hiddenlayerscanned` 

**View in Studio**: [https://ml.azure.com/registries/azureml/models/F1Score-Evaluator/version/1](https://ml.azure.com/registries/azureml/models/F1Score-Evaluator/version/1)

#### Properties

**is-promptflow**: True

**is-evaluator**: True

**show-artifact**: True

**_default-display-file**: ./evaluator/flow/flow.dag.yaml