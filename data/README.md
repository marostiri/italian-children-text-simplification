# Bart-children-pipeline

## Folder Structure

```
📦 Data
├── 📂 Final     # Contains entire VITIC-D(candidate_full_80.csv), splitted VITIC-D, and will contain VITIC-V (cleaned_every_set_total.pickle) after the run of generete-vocab-from-prebuilt-viki.ipynb
├── 📂 Source   # contains zip for uncleand (normal) and cleaned (cleaned) web pages scraped, txt with all final part of URLs collected (link_final.txt) and Vikidia vocab used to build in an easy way VITIC-V
└── README.md       # Project documentation
```
## Usage

You have to download Terence and ItAOA.
For terence:
 after downloading the folder, when you unzip it, put in 'Source'
For ItAoA:
 after downloading the folder, create a Folder 'ItAoA' in 'Source', then add only the file 'itAoA.xlsx'
For VITIC-V:
 after the dowload of Terence and ItAoA, run 'generate_data/generete-vocab-from-prebuilt-viki.ipynb' using Final as destionation for cleaned_every_set_total.pickle(VITIC-V)

## Links
- [terence](http://www.italianlp.it/resources/terence-and-teacher/) License: I will use the downloaded resource for research purposes only. I will not distribute the data or part of them either in original or modified form.
- [ItAoA](https://osf.io/3trg2/files/osfstorage) License: CC-By Attribution 4.0 International
- [Vikidia](https://it.vikidia.org/wiki/Pagina_principale) License: CC-BY-SA 3.0
