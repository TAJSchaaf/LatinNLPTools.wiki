# Model background
Stanza is a Python NLP package that applies neural networks to text analysis tasks, including tokenisation, lemmatisation, POS, and NER. Seventy languages are supported with pre-trained models, and users can train their own models as well. 

# Installation
Stanza can be installed with a pip command in Terminal with `pip install stanza`.
Once the library has been imported to a python file, a language model can be selected and a neural pipeline constructed.

```
import stanza
stanza.download('en') # download English model
nlp = stanza.Pipeline('en') # initialise English neural pipeline
```

For more information, visit [https://stanfordnlp.github.io/stanza/](https://stanfordnlp.github.io/stanza/)
# Usage

Stanza offers five pre-trained Latin language models. Each model is trained on a different UD data set: 
* ITTB model: [Index Thomisticus Treebank](https://github.com/UniversalDependencies/UD_Latin-ITTB), medieval Latin
* LLCT model: [Late Latin Charter Treebank](https://github.com/UniversalDependencies/UD_Latin-LLCT), medieval Latin
* PROEIL model: [PROEIL Treebank](https://github.com/UniversalDependencies/UD_Latin-PROIEL), medieval and classical Latin
* Perseus model: [Ancient Latin Treebank](https://github.com/UniversalDependencies/UD_Latin-Perseus), classical Latin
* UDante model: [Latin texts of Dante Alighieri](https://github.com/UniversalDependencies/UD_Latin-UDante), medieval Latin

Comparison of model performances is available [here](https://stanfordnlp.github.io/stanza/performance.html).

I decided to use the ITTB Latin model for this project, as it had one of the highest performances and is trained on medieval Latin, which my data sets consist of. 