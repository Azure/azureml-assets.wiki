# Components

## Categories

- [Feature Store](components-Feature-Store-documentation)

- [Finetune](components-Finetune-documentation)

- [Foundational Models](components-Foundational-Models-documentation)

- [Foundational Models Finetune](components-Foundational-Models-Finetune-documentation)

- [Import model](components-Import-model-documentation)

- [Model](components-Model-documentation)

- [Model Evaluation](components-Model-Evaluation-documentation)

- [Model Monitoring](components-Model-Monitoring-documentation)

- [Models](components-Models-documentation)

- [Responsible AI](components-Responsible-AI-documentation)

- [Sample](components-Sample-documentation)

## All components

***

- [automl_classification](components-automl_classification)


  > Component that kicks off an AutoML job to train a classification model within an Azure Machine Learning pipeline. For more details, you can look at the component documentation [here](https://aka.ms/automl_components) (Preview).

- [automl_forecasting](components-automl_forecasting)


  > Component that kicks off an AutoML job to train a forecasting model within an Azure Machine Learning pipeline. For more details, you can look at the component documentation [here](https://aka.ms/automl_components) (Preview).

- [automl_image_classification](components-automl_image_classification)


  > Component that kicks off an AutoML job to train an image classification model within an Azure Machine Learning pipeline. For more details, you can look at the component documentation [here](https://aka.ms/automl_components) (Preview).

- [automl_image_classification_multilabel](components-automl_image_classification_multilabel)


  > Component that kicks off an AutoML job to train an multilabel image classification model within an Azure Machine Learning pipeline. For more details, you can look at the component documentation [here](https://aka.ms/automl_components) (Preview).

- [automl_image_instance_segmentation](components-automl_image_instance_segmentation)


  > Component that kicks off an AutoML job to train an image instance segmentation model within an Azure Machine Learning pipeline. For more details, you can look at the component documentation [here](https://aka.ms/automl_components) (Preview).

- [automl_image_object_detection](components-automl_image_object_detection)


  > Component that kicks off an AutoML job to train an image object detection model within an Azure Machine Learning pipeline. For more details, you can look at the component documentation [here](https://aka.ms/automl_components) (Preview).

- [automl_regression](components-automl_regression)


  > Component that kicks off an AutoML job to train a regression model within an Azure Machine Learning pipeline. For more details, you can look at the component documentation [here](https://aka.ms/automl_components) (Preview).

- [automl_text_classification](components-automl_text_classification)


  > Component that kicks off an AutoML job to train a NLP text classification model within an Azure Machine Learning pipeline. For more details, you can look at the component documentation [here](https://aka.ms/automl_components) (Preview).

- [automl_text_classification_multilabel](components-automl_text_classification_multilabel)


  > Component that kicks off an AutoML job to train a NLP text classification multilabel model within an Azure Machine Learning pipeline. For more details, you can look at the component documentation [here](https://aka.ms/automl_components) (Preview).

- [automl_text_ner](components-automl_text_ner)


  > Component that kicks off an AutoML job to train a NLP NE (Named Entity Recognition) model within an Azure Machine Learning pipeline. For more details, you can look at the component documentation [here](https://aka.ms/automl_components) (Preview).

- [compute_metrics](components-compute_metrics)


  > Calculate model performance metics, given ground truth and prediction data.

- [convert_model_to_mlflow](components-convert_model_to_mlflow)


  > Component converts Huggingface models to MLFlow model packaging format

- [data_drift_compute_metrics](components-data_drift_compute_metrics)


  > Compute data drift metrics given a baseline and a deployment's model data input.

- [data_drift_signal_monitor](components-data_drift_signal_monitor)


  > Computes the data drift between a baseline and production data assets.

- [data_quality_compute_metrics](components-data_quality_compute_metrics)


  > Compute data quality metrics leveraged by the data quality monitor.

- [data_quality_data_statistics](components-data_quality_data_statistics)


  > Compute data statistics leveraged by the data quality monitor.

- [data_quality_metrics_joiner](components-data_quality_metrics_joiner)


  > Join baseline and target data quality metrics into a single output.

- [data_quality_signal_monitor](components-data_quality_signal_monitor)


  > Computes the data quality of a target dataset with reference to a baseline.

- [deploy_model](components-deploy_model)


  > Deploy a model to a workspace. The component works on compute with [MSI](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-create-manage-compute-instance?tabs=python) attached.

- [download_model](components-download_model)


  > Downloads a publicly available model

- [evaluate_model](components-evaluate_model)


  > Evaluate MLFlow models for supported task types.

- [export_data_database](components-export_data_database)


  > Component that export data from uri_file data asset to database within an Azure Machine Learning pipeline. For more details, you can look at the component documentation [here](https://aka.ms/ai-components) (Preview).

- [feature_attribution_drift_compute_metrics](components-feature_attribution_drift_compute_metrics)


  > Feature attribution drift using model monitoring.

- [feature_attribution_drift_signal_monitor](components-feature_attribution_drift_signal_monitor)


  > Computes the feature attribution between a baseline and production data assets.

- [feature_importance_metrics](components-feature_importance_metrics)


  > Feature importance for model monitoring.

- [feature_retrieval](components-feature_retrieval)


  > Retrieval component to be used to retrieve offline features from feature store.

- [hello_command](components-hello_command)


  > Command Component that takes in a string input message and prints it out.

- [hello_pipeline](components-hello_pipeline)


  > Pipeline Component that takes in a string input message and passes it to the Hello World Command Component to be printed out.

- [import_data_database](components-import_data_database)


  > Component that import data from database as mltable data asset within an Azure Machine Learning pipeline. For more details, you can look at the component documentation [here](https://aka.ms/ai-components) (Preview).

- [import_data_file_system](components-import_data_file_system)


  > Component that import data from external file_system as uri_folder data asset within an Azure Machine Learning pipeline. For more details, you can look at the component documentation [here](https://aka.ms/ai-components) (Preview).

- [import_model](components-import_model)


  > Import a model into a workspace or a registry

- [microsoft_azureml_rai_tabular_causal](components-microsoft_azureml_rai_tabular_causal)


  > Add Causal to RAI Insights Dashboard [Learn More](https://aka.ms/RAIComponents)

- [microsoft_azureml_rai_tabular_counterfactual](components-microsoft_azureml_rai_tabular_counterfactual)


  > Add Counterfactuals to RAI Insights Dashboard [Learn More](https://aka.ms/RAIComponents)

- [microsoft_azureml_rai_tabular_erroranalysis](components-microsoft_azureml_rai_tabular_erroranalysis)


  > Add Error Analysis to RAI Insights Dashboard [Learn More](https://aka.ms/RAIComponents)

- [microsoft_azureml_rai_tabular_explanation](components-microsoft_azureml_rai_tabular_explanation)


  > Add Explanation to RAI Insights Dashboard [Learn More](https://aka.ms/RAIComponents)

- [microsoft_azureml_rai_tabular_insight_constructor](components-microsoft_azureml_rai_tabular_insight_constructor)


  > RAI Insights Dashboard Constructor [Learn More](https://aka.ms/RAIComponents)

- [microsoft_azureml_rai_tabular_insight_gather](components-microsoft_azureml_rai_tabular_insight_gather)


  > Gather RAI Insights Dashboard [Learn More](https://aka.ms/RAIComponents)

- [microsoft_azureml_rai_tabular_score_card](components-microsoft_azureml_rai_tabular_score_card)


  > Generate rai insight score card [Learn More](https://aka.ms/RAIComponents)

- [mlflow_model_local_validation](components-mlflow_model_local_validation)


  > Validates if a MLFLow model can be loaded on a compute and is usable for inferencing.

- [model_data_collector_preprocessor](components-model_data_collector_preprocessor)


  > Filters the data based on the window provided.

- [model_evaluation_pipeline](components-model_evaluation_pipeline)


  > Pipeline component for model evaluation for supported tasks. \ Generates predictions on a given model, followed by computing model performance metrics to score the model quality for supported tasks.

- [model_monitor_compute_histogram](components-model_monitor_compute_histogram)


  > Compute a histogram given an input data and associated histogram buckets.

- [model_monitor_compute_histogram_buckets](components-model_monitor_compute_histogram_buckets)


  > Compute histogram buckets given up to two datasets.

- [model_monitor_create_manifest](components-model_monitor_create_manifest)


  > Creates the model monitor metric manifest.

- [model_monitor_evaluate_metrics_threshold](components-model_monitor_evaluate_metrics_threshold)


  > Evaluate the metrics against the threshold provided in the model monitor.

- [model_monitor_feature_selector](components-model_monitor_feature_selector)


  > Selects features to compute signal metrics on.

- [model_monitor_output_metrics](components-model_monitor_output_metrics)


  > Output the computed model monitor metrics to the default datastore.

- [model_prediction](components-model_prediction)


  > Generate predictions on a given mlflow model for supported tasks.

- [prediction_drift_signal_monitor](components-prediction_drift_signal_monitor)


  > Computes the prediction drift between a baseline and a target data assets.

- [question_answering_datapreprocess](components-question_answering_datapreprocess)


  > Component to preprocess data for question answering task. See [docs](https://aka.ms/azureml/components/question_answering_datapreprocess) to learn more.

- [question_answering_finetune](components-question_answering_finetune)


  > Component to finetune Hugging Face pretrained models for extractive question answering task. The component supports optimizations such as LoRA, Deepspeed and ONNXRuntime for performance enhancement. See [docs](https://aka.ms/azureml/components/question_answering_finetune) to learn more.

- [question_answering_model_import](components-question_answering_model_import)


  > Component to import PyTorch / MLFlow model. See [docs](https://aka.ms/azureml/components/question_answering_model_import) to learn more.

- [question_answering_pipeline](components-question_answering_pipeline)


  > Pipeline Component to finetune Hugging Face pretrained models for extractive question answering task. The component supports optimizations such as LoRA, Deepspeed and ONNXRuntime for performance enhancement. See [docs](https://aka.ms/azureml/components/question_answering_pipeline) to learn more.

- [rai_text_insights](components-rai_text_insights)


  > 

- [rai_vision_insights](components-rai_vision_insights)


  > 

- [register_model](components-register_model)


  > Register a model to a workspace or a registry. The component works on compute with [MSI](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-create-manage-compute-instance?tabs=python) attached.

- [sample_component](components-sample_component)


  > 

- [summarization_datapreprocess](components-summarization_datapreprocess)


  > Component to preprocess data for summarization task. See [docs](https://aka.ms/azureml/components/summarization_datapreprocess) to learn more.

- [summarization_finetune](components-summarization_finetune)


  > Component to finetune Hugging Face pretrained models for summarization task. The component supports optimizations such as LoRA, Deepspeed and ONNXRuntime for performance enhancement. See [docs](https://aka.ms/azureml/components/summarization_finetune) to learn more.

- [summarization_model_import](components-summarization_model_import)


  > Component to import PyTorch / MLFlow model. See [docs](https://aka.ms/azureml/components/summarization_model_import) to learn more.

- [summarization_pipeline](components-summarization_pipeline)


  > Pipeline Component to finetune Hugging Face pretrained models for summarization task. The component supports optimizations such as LoRA, Deepspeed and ONNXRuntime for performance enhancement. See [docs](https://aka.ms/azureml/components/summarization_pipeline) to learn more.

- [text_classification_datapreprocess](components-text_classification_datapreprocess)


  > Component to preprocess data for single label classification task. See [docs](https://aka.ms/azureml/components/text_classification_datapreprocess) to learn more.

- [text_classification_finetune](components-text_classification_finetune)


  > Component to finetune Hugging Face pretrained models for text classification task. The component supports optimizations such as LoRA, Deepspeed and ONNXRuntime for performance enhancement. See [docs](https://aka.ms/azureml/components/text_classification_finetune) to learn more.

- [text_classification_model_import](components-text_classification_model_import)


  > Component to import PyTorch / MLFlow model. See [docs](https://aka.ms/azureml/components/text_classification_model_import) to learn more.

- [text_classification_pipeline](components-text_classification_pipeline)


  > Pipeline component to finetune Hugging Face pretrained models for text classification task. The component supports optimizations such as LoRA, Deepspeed and ONNXRuntime for performance enhancement. See [docs](https://aka.ms/azureml/components/text_classification_pipeline) to learn more.

- [token_classification_datapreprocess](components-token_classification_datapreprocess)


  > Component to preprocess data for token classification task. See [docs](https://aka.ms/azureml/components/token_classification_datapreprocess) to learn more.

- [token_classification_finetune](components-token_classification_finetune)


  > Component to finetune Hugging Face pretrained models for token classification task. The component supports optimizations such as LoRA, Deepspeed and ONNXRuntime for performance enhancement. See [docs](https://aka.ms/azureml/components/token_classification_finetune) to learn more.

- [token_classification_model_import](components-token_classification_model_import)


  > Component to import PyTorch / MLFlow model. See [docs](https://aka.ms/azureml/components/token_classification_model_import) to learn more.

- [token_classification_pipeline](components-token_classification_pipeline)


  > Pipeline component to finetune Hugging Face pretrained models for token classification task. The component supports optimizations such as LoRA, Deepspeed and ONNXRuntime for performance enhancement. See [docs](https://aka.ms/azureml/components/token_classification_pipeline) to learn more.

- [train_image_classification_model](components-train_image_classification_model)


  > Component to finetune AutoML legacy models for image classification.

- [train_instance_segmentation_model](components-train_instance_segmentation_model)


  > Component to finetune AutoML legacy models for instance segmentation.

- [train_object_detection_model](components-train_object_detection_model)


  > Component to finetune AutoML legacy models for object detection.

- [translation_datapreprocess](components-translation_datapreprocess)


  > Component to preprocess data for translation task. See [docs](https://aka.ms/azureml/components/translation_datapreprocess) to learn more.

- [translation_finetune](components-translation_finetune)


  > Component to finetune Hugging Face pretrained models for translation task. The component supports optimizations such as LoRA, Deepspeed and ONNXRuntime for performance enhancement. See [docs](https://aka.ms/azureml/components/translation_finetune) to learn more.

- [translation_model_import](components-translation_model_import)


  > Component to import PyTorch / MLFlow model. See [docs](https://aka.ms/azureml/components/translation_model_import) to learn more.

- [translation_pipeline](components-translation_pipeline)


  > Pipeline component to finetune Hugging Face pretrained models for translation task. The component supports optimizations such as LoRA, Deepspeed and ONNXRuntime for performance enhancement. See [docs](https://aka.ms/azureml/components/translation_pipeline) to learn more.