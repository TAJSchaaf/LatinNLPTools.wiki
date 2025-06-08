# LatinCy
# Stanza

## Model background
Stanza is a [Python NLP package](https://stanfordnlp.github.io/stanza/) that applies neural networks to text analysis tasks, including tokenisation, lemmatisation, POS, and NER. Seventy languages are supported with pre-trained models, and users can train their own models as well. 

## Installation
Stanza can be installed with a pip command in Terminal with `$ pip install stanza`.
Once the library has been imported to a python file, a language model can be selected and a neural pipeline constructed.

```
import stanza
stanza.download('la') # download Latin model
nlp = stanza.Pipeline('la') # initialise Latin neural pipeline
```

## Usage

Stanza offers five pre-trained Latin language models. Each model is trained on a different UD data set: 
* ITTB model: [Index Thomisticus Treebank](https://github.com/UniversalDependencies/UD_Latin-ITTB), medieval Latin
* LLCT model: [Late Latin Charter Treebank](https://github.com/UniversalDependencies/UD_Latin-LLCT), medieval Latin
* PROEIL model: [PROEIL Treebank](https://github.com/UniversalDependencies/UD_Latin-PROIEL), medieval and classical Latin
* Perseus model: [Ancient Latin Treebank](https://github.com/UniversalDependencies/UD_Latin-Perseus), classical Latin
* UDante model: [Latin texts of Dante Alighieri](https://github.com/UniversalDependencies/UD_Latin-UDante), medieval Latin

Comparison of model performances is available [here](https://stanfordnlp.github.io/stanza/performance.html).

For my experiment, I used the ITTB model, as it has the highest performance rating across tasks and consists of medieval Latin, like my datasets. 

# The Classical Language Toolkit (CLTK)

## Background
CLTK is an [NLP Python library](http://cltk.org) designed to support low-resource classical languages like Latin and Greek. For Latin analysis, CLTK relies on Stanza's neural pipeline and ITTB model to provide [certain functionalities](https://cltk.pythonhumanities.com/02_starting.html?highlight=stanza). 

## Installation
CLTK can be installed through pip in Terminal with `$ pip install cltk`.

## Usage

# UDPipe
# Treetagger
# Collatinus

