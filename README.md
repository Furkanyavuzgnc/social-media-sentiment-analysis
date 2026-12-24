# Social Media Sentiment Analysis

[Türkçe](README.tr.md)

Associate degree graduation thesis in Computer Programming, Haliç University Vocational School, Istanbul (2025).

**Author:** Furkan Yavuz Genç
**Advisor:** Sara Naghib Zadeh

This project processes the responses to a 100-person survey on social media use with three sentiment analysis tools: TextBlob, VADER and Hugging Face Transformers. It then compares the results by the participants' self-reported level of social media addiction. The survey, the thesis and the code comments are in Turkish.

## Contents

| Path | Description |
|---|---|
| `kod/genel.ipynb` | Analysis of the whole survey, charts, and export of the results to Excel |
| `kod/tek.ipynb` | Analysis of a single selected row |
| `veri/README.md` | The data file and columns the code expects |
| `tez/bitirme_projesi_tez.pdf` | The thesis (in Turkish) |
| `makale/README.md` | About the conference paper based on this project |
| `KAYNAKCA.md` | References |

## Setup

Developed with Python 3.10.

```
pip install -r requirements.txt
```

1. Save your survey file as `veri/anketcevaplari.xlsx` (see [veri/README.md](veri/README.md) for the format).
2. Run the notebooks from the `kod/` folder. Run `genel.ipynb` first, because it downloads the VADER lexicon.

The Hugging Face model is downloaded on the first run.

## Data

The survey data is not shared, to protect the participants' privacy. The saved notebook outputs were removed for the same reason.

## Known limitations

- TextBlob and VADER were built for English. They labelled all of the Turkish survey responses as neutral.
- `pipeline("sentiment-analysis")` is called without a model name, so it loads an English model (`distilbert-base-uncased-finetuned-sst-2-english`). This model only returns `POSITIVE` and `NEGATIVE`, and its labels for Turkish responses should not be considered reliable.
- The next step is to use a sentiment model trained for Turkish.

## Publication

Nagib Zadeh, S., Yaman Atcı, Ş., Genç, F. Y. (2025). *Social Media Analysis with Natural Language Processing*. 11th International Palandoken Scientific Studies Congress, 20-21 June 2025, Erzurum, Türkiye, pp. 498-509. ISBN 978-625-378-254-2.

More about the paper: [makale/README.md](makale/README.md)
