# Bart-children-pipeline

## Folder Structure

```
📦 generate_data
├── analysis-and-generate-vocab.ipynb       # create the VITIC-V from scratch (before, you have to add in the repo ItAoA and Terence)
├── clearing_files.ipynb   # Clean pages in 'data/source/normal' and put in 'data/source/cleaned'
├── generete-vocab-from-prebuilt-viki.ipynb # Generate the VITIC-V starting from Vikidia vocab (before, you have to add in the repo ItAoA and Terence)
├── generate_dataset.ipynb     # Generate the VITIC-D from Vikidia cleaned pages 
└── README.md       # Project documentation
```
## Usage

Before, you must:
- run pip install
- set variable 'PATH_' at the beginning of the code
- download terence and itAoA as descibed in README in 'data'
