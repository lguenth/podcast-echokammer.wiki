## NLP

* Einführung in die [Vorverarbeitung von Texten mit Python und NLTK](https://textmining.wp.hs-hannover.de/Preprocessing.html)
* Lemmatisierer und POS-Tagger fürs Deutsche: [HanoverTagger](https://github.com/wartaal/HanTa/blob/master/Demo.ipynb)
  * POS-Tagger brauchen wir vermutlich nicht, aber Lemmatisierer
* Alternative: Spacy hat auch [Modelle fürs Deutsche](https://spacy.io/models/de/)
  ```
  #pip install spacy
  #python -m spacy download de

  import spacy
  nlp = spacy.load('de_core_news_sm')

  mywords = "Das ist schon sehr schön mit den Expertinnen und Experten"

  for t in nlp.tokenizer(mywords):
      print("Tokenized: %s | Lemma: %s" %(t, t.lemma_))
  ```

## XML und Python
* [Introduction to the python lxml library](https://stackabuse.com/introduction-to-the-python-lxml-library/)

## Datenmanagement
* speichern von Pandas Dataframes als echte CSV-Dateien und als [Pickle](https://docs.python.org/3/library/pickle.html)
* Korpora (d.h. Listen) ggf auch als Pickle speichern, um Daten besser miteinander teilen zu können (Reproduzierbarkeit, leichteres Abrufen, diesdas)