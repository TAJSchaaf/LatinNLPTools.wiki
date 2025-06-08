
#### Table of Contents

[1. LatinCY](#latincy)

[2. Stanza](#stanza)

[3. CLTK](#cltk)

[4. UDPipe](#udpipe)

[5. Treetagger](#tree)

[6. Collatinus](#collat)

<a name="latincy"/>

# 1. LatinCy

<a name="stanza"/>

# 2. Stanza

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

<a name="cltk"/>

# 3. The Classical Language Toolkit (CLTK)

## Background
CLTK is an [NLP Python library](http://cltk.org) designed to support low-resource classical languages like Latin and Greek. For Latin analysis, CLTK relies on Stanza's neural pipeline and ITTB model to provide [certain functionalities](https://cltk.pythonhumanities.com/02_starting.html?highlight=stanza). 

## Installation
CLTK can be installed through pip in Terminal with `$ pip install cltk`.

Once installed, the NLP function should be imported to build a pipeline. 
```
from cltk import NLP
cltk_nlp = NLP(language="lat") # Load default Latin pipeline
```

## Usage
In order for CLTK to analyse Latin text, it requires access to a lexicon. While running the analyse function, a prompt appeared in my terminal to download the lexicon to my computer for use. The lexicon ([Charlton T. Lewis’s An Elementary Latin Dictionary (1890)](https://docs.cltk.org/en/latest/cltk.lexicon.html)) appeared automatically in the CLTK resources folder `cltk_data` after approximately three minutes of downloading time. 

<a name="udpipe"/>

# 4. UDPipe

<a name="tree"/>

# 5. Treetagger

<a name="collat"/>

# 6. Collatinus

