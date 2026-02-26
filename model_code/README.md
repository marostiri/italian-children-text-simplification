# Bart-children-pipeline

## Folder Structure

```
📦 ProjectName
├── eval-models.ipynb     # Code to evaluate models
├── eval.ipynb     # Code to evaluate from CSV
├── post-process.ipynb   # Code to generate post-processed text
├── training.ipynb        # Code to training models
└── README.md       # Project documentation
```

## Usage

If you want to train models, you have to:
- Have the dataset in 'data/final'
- set variable 'PATH_' at the beginning of the code
  
If you want to post-process text, you have to:
- Unzip models in 'models' folder or train one using 'training.ipynb'
- Have the dataset and vocabulary in 'data/final' 
- set variable 'PATH_' at the beginning of the code
  
If you want to evalute models, you have to:
- Unzip models in 'models' folder or train one using 'training.ipynb'
- Have the dataset in 'data/final'
- set variable 'PATH_' at the beginning of the code

## Prompt used for post-process:

| Italian Prompt | English Prompt |
|---|---|
| Sei un esperto di sinonimi italiani adatti<br>per bambini dalla terza alla quinta elementare.<br>Data questa frase di riferimento '\(context\) \(sentence\)',<br>dimmi 3 sinonimi \(grammatical\) \(category\) '\(term\)'. | You are an expert on Italian synonyms suitable<br>for children from third to fifth grade.<br>Given this reference sentence '\(context\) \(sentence\)', tell me 3 synonyms \(grammatical\) \(category\) '\(term\)'. |

## Information

We used GPU A6000 to run training and inference phase.
