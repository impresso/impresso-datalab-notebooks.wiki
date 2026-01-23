## MAS-ALIS Impresso Presentation - Lausanne, 23.01.2026

- Please refer to the **Google Document** shared during the session on the slides for information.
- ☎️ 🪲 For communication and bugs, join our [Discord channels](https://discord.gg/d6pUSPwV) 

## 🔧 Setup instructions
You can use both **[prod](https://impresso-project.ch)** and **[dev](https://dev.impresso-project.ch)** instances with the accounts you received. Be careful, API tokens are dependent on instance (one for dev, one for prod).

1. **Get your Public API token**: log in with your Impresso account and retrieve your token from:
https://impresso-project.ch/datalab/token or https://dev.impresso-project.ch/datalab/token

2. **Connect to the Impresso Public API** using a notebook of your choice.

In case you use the dev instance, ensure that your notebooks point to the *development* version of the Impresso Public API:
```python
from impresso import connect

impresso = connect('https://dev.impresso-project.ch/public-api/v1')
```

### 📚 Suggested Notebooks
- See the list at [https://impresso-project.ch/datalab/](https://impresso-project.ch/datalab/)
- [CHR_researchcase_feminism](https://colab.research.google.com/drive/1doxEbj2Zz8cOTzll0JXWsAloQkI11Oa5?usp=sharing#scrollTo=vOovoqCLbKcL)
- [Introduction to Impresso Embedding](https://github.com/impresso/impresso-datalab-notebooks/blob/main/workshop_resources/ws4-embeddings/Impresso_Intro_Embedding_API.ipynb)

### Model Demonstration via HuggingFace Spaces:
- [Model 1 - Named Entity Recognition](https://huggingface.co/spaces/impresso-project/multilingual-named-entity-recognition)
- [Model 2 - Optical Character Recognition (OCR) Quality Assessment Demo](https://huggingface.co/spaces/impresso-project/ocrqa-demo)
- [Model 3 - Solr Normalization Pipeline Demo](https://huggingface.co/spaces/impresso-project/solr-normalization-demo)

### 📝 General Documentation
- [Impresso Py](https://impresso.github.io/impresso-py/) (Python module to interact with the API).
- Impresso Public API: [dev version](https://dev.impresso-project.ch/public-api/v1/docs/), [prod version](https://impresso-project.ch/public-api/v1/docs/).
- [Impresso Hugging Face](https://huggingface.co/impresso-project).