# Bart-children-pipeline

## Description
With the rapid advancement of Large Language Models, their role in educational contexts has gained increasing attention due to the text generation capabilities and their emerging value as tools for supporting students and teachers. One relevant application 
is the task of Text Simplification (TS), which aims to reduce text complexity to enhance readability and accessibility for users with limited linguistic abilities, such as children. Many approaches to Text Simplification focus on the English language with children as target user group, while they are limited for the Italian language. In this paper, to fill this gap, we introduce new resources designed for children aged 8 to 11, which will support the definition of the TS approach.
We build our dataset by collecting texts from both the Italian Wikipedia and Vikidia, which is an online encyclopedia written for a young audience. Subsequently, we fine-tune a pre-trained language model on our proposed resource to generate simplified versions of Wikipedia pages that align with Vikidia's linguistic style. The simplification process is further guided by a vocabulary built from Vikidia. This post-processing step enables the replacement of potentially complex terms in the output text with synonyms in the vocabulary that are accessible to children. The effectiveness of the system was evaluated through a qualitative human evaluation conducted by elementary school teachers, showing general positive assessments, alongside some divergent views and suggestions for refinement before the introduction of the educational context.

## Folder Structure

```
📦 Bart-children-pipeline
├── 📂 data          # Data with source information, dataset and vocabulary
├── 📂 generate_data   # Code to generate data 
├── 📂 models        # Models used
├── 📂 scraping       # Scraping code
└── README.md       # Project documentation
```

## Information

In subfolder we explain how to run the code and download external dataset

We used GPU A6000 to run training and inference phase.

## Links
- [Italian Wikipedia](https://it.wikipedia.org/wiki/Pagina_principale)
- [Italian Vikidia](https://it.vikidia.org/wiki/Pagina_principale)
- [Hugginface](https://huggingface.co/)
- [Spacy](https://spacy.io/models/it)
- [Italian_NER_Model](https://huggingface.co/osiria/bert-italian-uncased-ner)


