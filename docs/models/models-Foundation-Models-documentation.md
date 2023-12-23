# Foundation Models

## Models in this category

***

- [AutoML-Image-Classification](models-AutoML-Image-Classification)


  > Automated Machine Learning, or AutoML, is a process that automates the repetitive and time-consuming tasks involved in developing machine learning models. This helps data scientists, analysts, and developers to create models more efficiently and with higher quality, resulting in increased product...

- [AutoML-Image-Instance-Segmentation](models-AutoML-Image-Instance-Segmentation)


  > Automated Machine Learning, or AutoML, is a process that automates the repetitive and time-consuming tasks involved in developing machine learning models. This helps data scientists, analysts, and developers to create models more efficiently and with higher quality, resulting in increased product...

- [AutoML-Image-Object-Detection](models-AutoML-Image-Object-Detection)


  > Automated Machine Learning, or AutoML, is a process that automates the repetitive and time-consuming tasks involved in developing machine learning models. This helps data scientists, analysts, and developers to create models more efficiently and with higher quality, resulting in increased product...

- [AutoML-Named-Entity-Recognition](models-AutoML-Named-Entity-Recognition)


  > Automated Machine Learning, or AutoML, is a process that automates the repetitive and time-consuming tasks involved in developing machine learning models. This helps data scientists, analysts, and developers to create models more efficiently and with higher quality, resulting in increased product...

- [AutoML-Text-Classification](models-AutoML-Text-Classification)


  > Automated Machine Learning, or AutoML, is a process that automates the repetitive and time-consuming tasks involved in developing machine learning models. This helps data scientists, analysts, and developers to create models more efficiently and with higher quality, resulting in increased product...

- [bert-base-cased](models-bert-base-cased)


  > BERT is a transformers model pretrained on a large corpus of English data in a self-supervised fashion. This means it was pretrained on the raw texts only, with no humans labelling them in any way (which is why it can use lots of publicly available data) with an automatic process to generate inpu...

- [bert-base-uncased](models-bert-base-uncased)


  > BERT is a transformers model pretrained on a large corpus of English data in a self-supervised fashion. This means it
was pretrained on the raw texts only, with no humans labeling them in any way (which is why it can use lots of
publicly available data) with an automatic process to generate input...

- [bert-large-cased](models-bert-large-cased)


  > BERT is a transformers model pretrained on a large corpus of English data in a self-supervised fashion. This means it was pretrained on the raw texts only, with no humans labelling them in any way (which is why it can use lots of publicly available data) with an automatic process to generate inpu...

- [bert-large-uncased](models-bert-large-uncased)


  > BERT is a transformers model pretrained on a large corpus of English data in a self-supervised fashion. This means it
was pretrained on the raw texts only, with no humans labelling them in any way (which is why it can use lots of
publicly available data) with an automatic process to generate inpu...

- [camembert-base](models-camembert-base)


  > CamemBERT is a state-of-the-art language model for French based on the RoBERTa model.

It is now available on Hugging Face in 6 different versions with varying number of parameters, amount of pretraining data and pretraining data source domains.

# Training Details

## Training Data
OSCAR or Open...

- [compvis-stable-diffusion-v1-4](models-compvis-stable-diffusion-v1-4)


  > Stable Diffusion is a latent text-to-image diffusion model capable of generating photo-realistic images given any text input. The **Stable-Diffusion-v1-4** checkpoint was initialized with the weights of the Stable-Diffusion-v1-2 checkpoint and subsequently fine-tuned on 225k steps at resolution 5...

- [databricks-dolly-v2-12b](models-databricks-dolly-v2-12b)


  > Databricks' `dolly-v2-12b`, an instruction-following large language model trained on the Databricks machine learning platform that is licensed for commercial use. Based on `pythia-12b`, Dolly is trained on ~15k instruction/response fine tuning records [`databricks-dolly-15k`](https://github.com/d...

- [deci-decidiffusion-v1-0](models-deci-decidiffusion-v1-0)


  > __Deci/DeciDiffusion-v1-0__ DeciDiffusion 1.0 is a diffusion-based text-to-image generation model. While it maintains foundational architecture elements from Stable Diffusion, such as the Variational Autoencoder (VAE) and CLIP's pre-trained Text Encoder, DeciDiffusion introduces significant enhan...

- [deepset-minilm-uncased-squad2](models-deepset-minilm-uncased-squad2)


  > # Training Details

## Hyperparameters

```
seed=42
batch_size = 12
n_epochs = 4
base_LM_model = "microsoft/MiniLM-L12-H384-uncased"
max_seq_len = 384
learning_rate = 4e-5
lr_schedule = LinearWarmup
warmup_proportion = 0.2
doc_stride=128
max_query_length=64
grad_acc_steps=4
```

## Evaluation Res...

- [deepset-roberta-base-squad2](models-deepset-roberta-base-squad2)


  > This is the [roberta-base](https://huggingface.co/roberta-base) model, fine-tuned using the [SQuAD2.0](https://huggingface.co/datasets/squad_v2) dataset. It's been trained on question-answer pairs, including unanswerable questions, for the task of Question Answering. 

# Training Details

## Hype...

- [distilbert-base-cased-distilled-squad](models-distilbert-base-cased-distilled-squad)


  > The DistilBERT model was proposed in the blog post [Smaller, faster, cheaper, lighter: Introducing DistilBERT, adistilled version of BERT](https://medium.com/huggingface/distilbert-8cf3380435b5), and the paper [DistilBERT, adistilled version of BERT: smaller, faster, cheaper and lighter](https://...

- [distilbert-base-uncased](models-distilbert-base-uncased)


  > DistilBERT is a transformers model, smaller and faster than BERT, which was pretrained on the same corpus in a
self-supervised fashion, using the BERT base model as a teacher. This means it was pretrained on the raw texts only,
with no humans labelling them in any way (which is why it can use lot...

- [distilbert-base-uncased-distilled-squad](models-distilbert-base-uncased-distilled-squad)


  > DistilBERT model was proposed in the blog post [Smaller, faster, cheaper, lighter: Introducing DistilBERT, adistilled version of BERT](https://medium.com/huggingface/distilbert-8cf3380435b5), and the paper [DistilBERT, adistilled version of BERT: smaller, faster, cheaper and lighter](https://arxi...

- [distilbert-base-uncased-finetuned-sst-2-english](models-distilbert-base-uncased-finetuned-sst-2-english)


  > **DistilBERT base uncased finetuned SST-2** model is a fine-tune checkpoint of [DistilBERT-base-uncased](https://huggingface.co/distilbert-base-uncased), fine-tuned on SST-2.
This model reaches an accuracy of 91.3 on the dev set (for comparison, Bert bert-base-uncased version reaches an accuracy ...

- [distilgpt2](models-distilgpt2)


  > DistilGPT2 (short for Distilled-GPT2) is an English-language model pre-trained with the supervision of the 124 million parameter version of GPT-2. DistilGPT2, which has 82 million parameters, was developed using [knowledge distillation](#knowledge-distillation) and was designed to be a faster, li...

- [distilroberta-base](models-distilroberta-base)


  > **distilroberta-base** is a distilled version of the [RoBERTa-base model](https://huggingface.co/roberta-base). It follows the same training procedure as [DistilBERT](https://huggingface.co/distilbert-base-uncased).
The code for the distillation process can be found [here](https://github.com/hugg...

- [facebook-deit-base-patch16-224](models-facebook-deit-base-patch16-224)


  > This model is a more efficiently trained Vision Transformer (ViT). The Vision Transformer (ViT) is a transformer encoder model that is pre-trained and fine-tuned on a large collection of images in a supervised fashion. It is presented with images as sequences of fixed-size patches, which are line...

- [facebook-sam-vit-base](models-facebook-sam-vit-base)


  > The Segment Anything Model (SAM) is an innovative image segmentation tool capable of creating high-quality object masks from simple input prompts. Trained on a massive dataset comprising 11 million images and 1.1 billion masks, SAM demonstrates strong zero-shot capabilities, effectively adapting ...

- [facebook-sam-vit-huge](models-facebook-sam-vit-huge)


  > The Segment Anything Model (SAM) is an innovative image segmentation tool capable of creating high-quality object masks from simple input prompts. Trained on a massive dataset comprising 11 million images and 1.1 billion masks, SAM demonstrates strong zero-shot capabilities, effectively adapting ...

- [facebook-sam-vit-large](models-facebook-sam-vit-large)


  > The Segment Anything Model (SAM) is an innovative image segmentation tool capable of creating high-quality object masks from simple input prompts. Trained on a massive dataset comprising 11 million images and 1.1 billion masks, SAM demonstrates strong zero-shot capabilities, effectively adapting ...

- [finiteautomata-bertweet-base-sentiment-analysis](models-finiteautomata-bertweet-base-sentiment-analysis)


  > Repository: [https://github.com/finiteautomata/pysentimiento/](https://github.com/finiteautomata/pysentimiento/)

Model trained with SemEval 2017 corpus (around ~40k tweets). Base model is [BERTweet](https://github.com/VinAIResearch/BERTweet), a RoBERTa model trained on English tweets.

Uses `POS...

- [google-vit-base-patch16-224](models-google-vit-base-patch16-224)


  > The Vision Transformer (ViT) is a BERT-like transformer encoder model which is pretrained on a large collection of images in a supervised fashion, such as ImageNet-21k. The ImageNet dataset comprises 1 million images and 1000 classes at a resolution of 224x224, which the model was fine-tuned on. ...

- [gpt2](models-gpt2)


  > GPT-2 is a transformers model pretrained on a very large corpus of English data in a self-supervised fashion. This means it was pretrained on the raw texts only, with no humans labelling them in any way (which is why it can use lots of publicly available data) with an automatic process to generat...

- [gpt2-large](models-gpt2-large)


  > GPT-2 Large is the 774M parameter version of GPT-2, a transformer-based language model created and released by OpenAI. The model is a pretrained model on English language using a causal language modeling (CLM)

# Training Details

See the [associated paper](https://d4mucfpksywv.cloudfront.net/bet...

- [gpt2-medium](models-gpt2-medium)


  > GPT-2 Medium is the **355M parameter** version of GPT-2, a transformer-based language model created and released by OpenAI. The model is a pretrained model on English language using a causal language modeling (CLM) objective. 

# Training Details

See the [associated paper](https://d4mucfpksywv.c...

- [mask_rcnn_swin-t-p4-w7_fpn_1x_coco](models-mask_rcnn_swin-t-p4-w7_fpn_1x_coco)


  > This paper presents a new vision Transformer, called Swin Transformer, that capably serves as a general-purpose backbone for computer vision. Challenges in adapting Transformer from language to vision arise from differences between the two domains, such as large variations in the scale of visual ...

- [microsoft-beit-base-patch16-224-pt22k-ft22k](models-microsoft-beit-base-patch16-224-pt22k-ft22k)


  > The BEiT is a vision transformer that is similar to the BERT model, but is also capable of image analysis. The model is pre-trained on a large collection of images, and uses patches to analyze images. It uses relative position embeddings and mean-pooling to classify images, and can be used to ext...

- [microsoft-deberta-base](models-microsoft-deberta-base)


  > [DeBERTa](https://arxiv.org/abs/2006.03654) (Decoding-enhanced BERT with Disentangled Attention) improves the BERT and RoBERTa models using disentangled attention and enhanced mask decoder. With those two improvements, DeBERTa out perform RoBERTa on a majority of NLU tasks with 80GB training data...

- [microsoft-deberta-base-mnli](models-microsoft-deberta-base-mnli)


  > [DeBERTa](https://arxiv.org/abs/2006.03654) (Decoding-enhanced BERT with Disentangled Attention) improves the BERT and RoBERTa models using disentangled attention and enhanced mask decoder. It outperforms BERT and RoBERTa on  majority of NLU tasks with 80GB training data. 

Please check the [offi...

- [microsoft-deberta-large](models-microsoft-deberta-large)


  > [DeBERTa](https://arxiv.org/abs/2006.03654) (Decoding-enhanced BERT with Disentangled Attention) improves the BERT and RoBERTa models using disentangled attention and enhanced mask decoder. With those two improvements, DeBERTa out perform RoBERTa on a majority of NLU tasks with 80GB training data...

- [microsoft-deberta-large-mnli](models-microsoft-deberta-large-mnli)


  > [DeBERTa](https://arxiv.org/abs/2006.03654) (Decoding-enhanced BERT with Disentangled Attention) improves the BERT and RoBERTa models using disentangled attention and enhanced mask decoder. It outperforms BERT and RoBERTa on  majority of NLU tasks with 80GB training data. 

Please check the [offi...

- [microsoft-deberta-xlarge](models-microsoft-deberta-xlarge)


  > [DeBERTa](https://arxiv.org/abs/2006.03654) (Decoding-enhanced BERT with Disentangled Attention) improves the BERT and RoBERTa models using disentangled attention and enhanced mask decoder. With those two improvements, DeBERTa out perform RoBERTa on a majority of NLU tasks with 80GB training data...

- [microsoft-Orca-2-13b](models-microsoft-Orca-2-13b)


  > Orca 2 is a finetuned version of LLAMA-2. Orca 2’s training data is a synthetic dataset that was created to enhance the small model’s reasoning abilities. All synthetic training data was moderated using the Microsoft Azure content filters. More details about the model can be found in the [Orca 2 ...

- [microsoft-Orca-2-7b](models-microsoft-Orca-2-7b)


  > Orca 2 is a finetuned version of LLAMA-2. Orca 2’s training data is a synthetic dataset that was created to enhance the small model’s reasoning abilities. All synthetic training data was moderated using the Microsoft Azure content filters. More details about the model can be found in the [Orca 2 ...

- [microsoft-swinv2-base-patch4-window12-192-22k](models-microsoft-swinv2-base-patch4-window12-192-22k)


  > The Swin Transformer is a type of Vision Transformer used in both image classification and dense recognition tasks. It builds hierarchical feature maps by merging image patches in deeper layers and has linear computation complexity to input image size due to computation of self-attention only wit...

- [mistralai-Mistral-7B-Instruct-v01](models-mistralai-Mistral-7B-Instruct-v01)


  > # **Model Details**

The Mistral-7B-Instruct-v0.1 Large Language Model (LLM) is a instruct fine-tuned version of the [Mistral-7B-v0.1](https://huggingface.co/mistralai/Mistral-7B-v0.1) generative text model using a variety of publicly available conversation datasets.

For full details of this mod...

- [mistralai-Mistral-7B-v01](models-mistralai-Mistral-7B-v01)


  > # **Model Details**

The Mistral-7B-v0.1 Large Language Model (LLM) is a pretrained generative text model with 7 billion parameters. 
Mistral-7B-v0.1 outperforms Llama 2 13B on all benchmarks tested.

For full details of this model please read [paper](https://arxiv.org/abs/2310.06825) and [releas...

- [mistralai-Mixtral-8x7B-v01](models-mistralai-Mixtral-8x7B-v01)


  > # **Model Details**

The Mixtral-8x7B-v0.1 Large Language Model (LLM) is a pretrained generative text model with 7 billion parameters. 
Mixtral-8x7B-v0.1 outperforms Llama 2 70B on most benchmarks with 6x faster inference.

For full details of this model please read [release blog post](https://mi...

- [mmd-3x-deformable-detr_refine_twostage_r50_16xb2-50e_coco](models-mmd-3x-deformable-detr_refine_twostage_r50_16xb2-50e_coco)


  > `deformable-detr_refine_twostage_r50_16xb2-50e_coco` model is from <a href="https://github.com/open-mmlab/mmdetection/tree/v3.1.0" target="_blank">OpenMMLab's MMDetection library</a>. This model is reported to obtain <a href="https://github.com/open-mmlab/mmdetection/blob/3.x/configs/deformable_d...

- [mmd-3x-mask-rcnn_swin-t-p4-w7_fpn_1x_coco](models-mmd-3x-mask-rcnn_swin-t-p4-w7_fpn_1x_coco)


  > This paper presents a new vision Transformer, called Swin Transformer, that capably serves as a general-purpose backbone for computer vision. Challenges in adapting Transformer from language to vision arise from differences between the two domains, such as large variations in the scale of visual ...

- [mmd-3x-sparse-rcnn_r101_fpn_300-proposals_crop-ms-480-800-3x_coco](models-mmd-3x-sparse-rcnn_r101_fpn_300-proposals_crop-ms-480-800-3x_coco)


  > `sparse-rcnn_r101_fpn_300-proposals_crop-ms-480-800-3x_coco` model is from <a href="https://github.com/open-mmlab/mmdetection/tree/v3.1.0" target="_blank">OpenMMLab's MMDetection library</a>. This model is reported to obtain <a href="https://github.com/open-mmlab/mmdetection/blob/3.x/configs/spar...

- [mmd-3x-sparse-rcnn_r50_fpn_300-proposals_crop-ms-480-800-3x_coco](models-mmd-3x-sparse-rcnn_r50_fpn_300-proposals_crop-ms-480-800-3x_coco)


  > `sparse-rcnn_r50_fpn_300-proposals_crop-ms-480-800-3x_coco` model is from <a href="https://github.com/open-mmlab/mmdetection/tree/v3.1.0" target="_blank">OpenMMLab's MMDetection library</a>. This model is reported to obtain <a href="https://github.com/open-mmlab/mmdetection/blob/3.x/configs/spars...

- [mmd-3x-vfnet_r50-mdconv-c3-c5_fpn_ms-2x_coco](models-mmd-3x-vfnet_r50-mdconv-c3-c5_fpn_ms-2x_coco)


  > `vfnet_r50-mdconv-c3-c5_fpn_ms-2x_coco` model is from <a href="https://github.com/open-mmlab/mmdetection/tree/v3.1.0" target="_blank">OpenMMLab's MMDetection library</a>. This model is reported to obtain <a href="https://github.com/open-mmlab/mmdetection/blob/3.x/configs/vfnet/metafile.yml#L46" t...

- [mmd-3x-vfnet_x101-64x4d-mdconv-c3-c5_fpn_ms-2x_coco](models-mmd-3x-vfnet_x101-64x4d-mdconv-c3-c5_fpn_ms-2x_coco)


  > `vfnet_x101-64x4d-mdconv-c3-c5_fpn_ms-2x_coco` model is from <a href="https://github.com/open-mmlab/mmdetection/tree/v3.1.0" target="_blank">OpenMMLab's MMDetection library</a>. This model is reported to obtain <a href="https://github.com/open-mmlab/mmdetection/blob/3.x/configs/vfnet/metafile.yml...

- [mmd-3x-yolof_r50_c5_8x8_1x_coco](models-mmd-3x-yolof_r50_c5_8x8_1x_coco)


  > `yolof_r50_c5_8x8_1x_coco` model is from <a href="https://github.com/open-mmlab/mmdetection/tree/v2.28.2" target="_blank">OpenMMLab's MMDetection library</a>. This model is reported to obtain <a href="https://github.com/open-mmlab/mmdetection/blob/3.x/configs/yolof/metafile.yml#L21" target="_blan...

- [mmeft](models-mmeft)


  > Multimodal Early Fusion Transformer, MMEFT, is a transformer-based model tailored for processing both structured and unstructured data.

It can be used for multi-class and multi-label multimodal classification tasks, and is capable of handling datasets with features from diverse modes, including ...

- [ocsort_yolox_x_crowdhuman_mot17-private-half](models-ocsort_yolox_x_crowdhuman_mot17-private-half)


  > `ocsort_yolox_x_crowdhuman_mot17-private-half` model is from <a href="https://github.com/open-mmlab/mmtracking/tree/v0.14.0" target="_blank">OpenMMLab's MMTracking library</a>. This model is <a href="https://github.com/open-mmlab/mmtracking/blob/master/configs/mot/ocsort/metafile.yml#L24" target=...

- [OpenAI-CLIP-Image-Text-Embeddings-ViT-Base-Patch32](models-OpenAI-CLIP-Image-Text-Embeddings-ViT-Base-Patch32)


  > The `CLIP` model was developed by OpenAI researchers to learn about what contributes to robustness in computer vision tasks and to test the ability of models to generalize to arbitrary image classification tasks in a zero-shot manner. The model uses a ViT-B/32 Transformer architecture as an image...

- [OpenAI-CLIP-Image-Text-Embeddings-ViT-Large-Patch14-336](models-OpenAI-CLIP-Image-Text-Embeddings-ViT-Large-Patch14-336)


  > The `CLIP` model was developed by researchers at OpenAI to learn about what contributes to robustness in computer vision tasks. The model was also developed to test the ability of models to generalize to arbitrary image classification tasks in a zero-shot manner. It was not developed for general ...

- [OpenAI-CLIP-ViT-Base-Patch32](models-OpenAI-CLIP-ViT-Base-Patch32)


  > The `CLIP` model was developed by OpenAI researchers to learn about what contributes to robustness in computer vision tasks and to test the ability of models to generalize to arbitrary image classification tasks in a zero-shot manner. The model uses a ViT-B/32 Transformer architecture as an image...

- [OpenAI-CLIP-ViT-Large-Patch14](models-OpenAI-CLIP-ViT-Large-Patch14)


  > The `CLIP` model was developed by OpenAI researchers to learn about what contributes to robustness in computer vision tasks and to test the ability of models to generalize to arbitrary image classification tasks in a zero-shot manner. The model uses a ViT-L/14 Transformer architecture as an image...

- [roberta-base](models-roberta-base)


  > RoBERTa is a transformers model pretrained on a large corpus of English data in a self-supervised fashion. This means
it was pretrained on the raw texts only, with no humans labelling them in any way (which is why it can use lots of
publicly available data) with an automatic process to generate i...

- [roberta-large](models-roberta-large)


  > RoBERTa is a transformers model pretrained on a large corpus of English data in a self-supervised fashion. This means
it was pretrained on the raw texts only, with no humans labelling them in any way (which is why it can use lots of
publicly available data) with an automatic process to generate i...

- [roberta-large-mnli](models-roberta-large-mnli)


  > **roberta-large-mnli** is the [RoBERTa large model](https://huggingface.co/roberta-large) fine-tuned on the [Multi-Genre Natural Language Inference (MNLI)](https://huggingface.co/datasets/multi_nli) corpus. The model is a pretrained model on English language text using a masked language modeling ...

- [roberta-large-openai-detector](models-roberta-large-openai-detector)


  > **RoBERTa large OpenAI Detector** is the GPT-2 output detector model, obtained by fine-tuning a RoBERTa large model with the outputs of the 1.5B-parameter GPT-2 model. The model can be used to predict if text was generated by a GPT-2 model. This model was released by OpenAI at the same time as Op...

- [runwayml-stable-diffusion-inpainting](models-runwayml-stable-diffusion-inpainting)


  > Stable Diffusion Inpainting is a latent text-to-image diffusion model capable of generating photo-realistic images given any text input, with the extra capability of inpainting the pictures by using a mask.

The **Stable-Diffusion-Inpainting** was initialized with the weights of the Stable-Diffus...

- [runwayml-stable-diffusion-v1-5](models-runwayml-stable-diffusion-v1-5)


  > Stable Diffusion is a latent text-to-image diffusion model capable of generating photo-realistic images given any text input. The **Stable-Diffusion-v1-5** checkpoint was initialized with the weights of the Stable-Diffusion-v1-2 checkpoint and subsequently fine-tuned on 595k steps at resolution 5...

- [Salesforce-BLIP-2-opt-2-7b-image-to-text](models-Salesforce-BLIP-2-opt-2-7b-image-to-text)


  > `BLIP-2` is a model consisting of three components: a CLIP-like image encoder, a Querying Transformer (Q-Former), and a large language model. The image encoder and language model are initialized from pre-trained checkpoints and kept frozen while training the Querying Transformer. The model's goal...

- [Salesforce-BLIP-2-opt-2-7b-vqa](models-Salesforce-BLIP-2-opt-2-7b-vqa)


  > `BLIP-2` is a model consisting of three components: a CLIP-like image encoder, a Querying Transformer (Q-Former), and a large language model. The image encoder and language model are initialized from pre-trained checkpoints and kept frozen while training the Querying Transformer. The model's goal...

- [Salesforce-BLIP-image-captioning-base](models-Salesforce-BLIP-image-captioning-base)


  > The `BLIP` framework is a new Vision-Language Pre-training (VLP) framework that can be used for both vision-language understanding and generation tasks. BLIP effectively utilizes noisy web data by bootstrapping the captions, where a captioner generates synthetic captions and a filter removes the ...

- [Salesforce-BLIP-vqa-base](models-Salesforce-BLIP-vqa-base)


  > `BLIP` is a new Vision-Language Pre-training (VLP) framework that excels in both understanding-based and generation-based tasks. It effectively utilizes noisy web data by bootstrapping the captions, where a captioner generates synthetic captions and a filter removes the noisy ones. BLIP achieves ...

- [sparse_rcnn_r101_fpn_300_proposals_crop_mstrain_480-800_3x_coco](models-sparse_rcnn_r101_fpn_300_proposals_crop_mstrain_480-800_3x_coco)


  > `sparse_rcnn_r101_fpn_300_proposals_crop_mstrain_480-800_3x_coco` model is from <a href="https://github.com/open-mmlab/mmdetection/tree/v2.28.2" target="_blank">OpenMMLab's MMDetection library</a>. This model is reported to obtain <a href="https://github.com/open-mmlab/mmdetection/blob/e9cae2d078...

- [sparse_rcnn_r50_fpn_300_proposals_crop_mstrain_480-800_3x_coco](models-sparse_rcnn_r50_fpn_300_proposals_crop_mstrain_480-800_3x_coco)


  > `sparse_rcnn_r50_fpn_300_proposals_crop_mstrain_480-800_3x_coco` model is from <a href="https://github.com/open-mmlab/mmdetection/tree/v2.28.2" target="_blank">OpenMMLab's MMDetection library</a>. This model is reported to obtain <a href="https://github.com/open-mmlab/mmdetection/blob/e9cae2d0787...

- [stabilityai-stable-diffusion-2-1](models-stabilityai-stable-diffusion-2-1)


  > This `stable-diffusion-2-1` model is fine-tuned from [stable-diffusion-2](https://huggingface.co/stabilityai/stable-diffusion-2) (`768-v-ema.ckpt`) with an additional 55k steps on the same dataset (with `punsafe=0.1`), and then fine-tuned for another 155k extra steps with `punsafe=0.98`.

The mod...

- [stabilityai-stable-diffusion-2-inpainting](models-stabilityai-stable-diffusion-2-inpainting)


  > This `stable-diffusion-2-inpainting` model is resumed from [stable-diffusion-2-base](https://huggingface.co/stabilityai/stable-diffusion-2-base) (`512-base-ema.ckpt`) and trained for another 200k steps. Follows the mask-generation strategy presented in [LAMA](https://github.com/saic-mdal/lama) wh...

- [stabilityai-stable-diffusion-xl-refiner-1-0](models-stabilityai-stable-diffusion-xl-refiner-1-0)


  > [SDXL](https://arxiv.org/abs/2307.01952) consists of an [ensemble of experts](https://arxiv.org/abs/2211.01324) pipeline for latent diffusion: 
In a first step, the base model (available here: https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) is used to generate (noisy) latents, wh...

- [t5-base](models-t5-base)


  > The developers of the Text-To-Text Transfer Transformer (T5) [write](https://ai.googleblog.com/2020/02/exploring-transfer-learning-with-t5.html): 

> With T5, we propose reframing all NLP tasks into a unified text-to-text-format where the input and output are always text strings, in contrast to B...

- [t5-large](models-t5-large)


  > The developers of the Text-To-Text Transfer Transformer (T5) [write](https://ai.googleblog.com/2020/02/exploring-transfer-learning-with-t5.html): 

> With T5, we propose reframing all NLP tasks into a unified text-to-text-format where the input and output are always text strings, in contrast to B...

- [t5-small](models-t5-small)


  > The developers of the Text-To-Text Transfer Transformer (T5) [write](https://ai.googleblog.com/2020/02/exploring-transfer-learning-with-t5.html): 

> With T5, we propose reframing all NLP tasks into a unified text-to-text-format where the input and output are always text strings, in contrast to B...

- [tiiuae-falcon-40b](models-tiiuae-falcon-40b)


  > # Description
Falcon-40B is a large language model (LLM) developed by the Technology Innovation Institute (TII) with 40 billion parameters. It is a causal decoder-only model trained on 1 trillion tokens from the RefinedWeb dataset, enhanced with curated corpora. Falcon-40B supports English, Germa...

- [tiiuae-falcon-40b-instruct](models-tiiuae-falcon-40b-instruct)


  > # Description
Falcon-40B-Instruct is a large language model with 40 billion parameters, developed by TII. It is a causal decoder-only model fine-tuned on a mixture of Baize data and is released under the Apache 2.0 license. This model is optimized for inference and features FlashAttention and mul...

- [tiiuae-falcon-7b](models-tiiuae-falcon-7b)


  > # Description
Falcon-7B is a large language model with 7 billion parameters. It is a causal decoder-only model developed by TII and trained on 1,500 billion tokens of RefinedWeb dataset, which was enhanced with curated corpora. The model is available under the Apache 2.0 license. It outperforms c...

- [tiiuae-falcon-7b-instruct](models-tiiuae-falcon-7b-instruct)


  > # Description
Falcon-7B-Instruct is a large language model with 7 billion parameters, developed by TII. It is a causal decoder-only model and is released under the Apache 2.0 license. This model is optimized for inference and features FlashAttention and multiquery architectures. It is primarily d...

- [vfnet_r50_fpn_mdconv_c3-c5_mstrain_2x_coco](models-vfnet_r50_fpn_mdconv_c3-c5_mstrain_2x_coco)


  > `vfnet_r50_fpn_mdconv_c3-c5_mstrain_2x_coco` model is from <a href="https://github.com/open-mmlab/mmdetection/tree/v2.28.2" target="_blank">OpenMMLab's MMDetection library</a>. This model is reported to obtain <a href="https://github.com/open-mmlab/mmdetection/blob/e9cae2d0787cd5c2fc6165a6061f92f...

- [vfnet_x101_64x4d_fpn_mdconv_c3-c5_mstrain_2x_coco](models-vfnet_x101_64x4d_fpn_mdconv_c3-c5_mstrain_2x_coco)


  > `vfnet_x101_64x4d_fpn_mdconv_c3-c5_mstrain_2x_coco` model is from <a href="https://github.com/open-mmlab/mmdetection/tree/v2.28.2" target="_blank">OpenMMLab's MMDetection library</a>. This model is reported to obtain <a href="https://github.com/open-mmlab/mmdetection/blob/e9cae2d0787cd5c2fc6165a6...

- [yolof_r50_c5_8x8_1x_coco](models-yolof_r50_c5_8x8_1x_coco)


  > `yolof_r50_c5_8x8_1x_coco` model is from <a href="https://github.com/open-mmlab/mmdetection/tree/v2.28.2" target="_blank">OpenMMLab's MMDetection library</a>. This model is reported to obtain <a href="https://github.com/open-mmlab/mmdetection/blob/e9cae2d0787cd5c2fc6165a6061f92fa09e48fb1/configs/...