# Impresso Datalab Workshop Wiki

## CHR Impresso Workshop - Luxembourg, 12.12.2025

### Exploring potential uses of embeddings to advance the Impresso Web App and Datalab

- ☎️ 🪲 For communication and bugs, join our [Discord channels](https://discord.gg/A5zbAp86) 

- 💾 [Google drive](https://drive.google.com/drive/folders/1lr3tOkjL9cz5XVTIPzbfr31Ny_lH270D): slides & word documents for note keeping

- 🗓️ [Workshop Agenda](https://docs.google.com/document/d/1VD5z9V89RTWiRS8jb1K6k63o7EHYkJe4OeNs3QzlsWs/edit?tab=t.0)

- 📹 [Workshop slides](https://docs.google.com/presentation/d/1ylse0XyCMSMCKKpjYfXRSHkhPysVBt4Gpm5B5bfSp40/edit?usp=sharing)

### 🔧 Setup instructions
Please refer to the *development* platform of Impresso: https://dev.impresso-project.ch

1. **Get your *development* Public API token**: log in with your *development* Impresso account and retrieve your token from:
https://dev.impresso-project.ch/datalab/token
2. **Connect to the *development* Public API**: ensure that your notebooks point to the *development* version of the Impresso Public API:
```python
from impresso import connect

impresso_session = connect('https://dev.impresso-project.ch/public-api/v1')
```

### 📚 Workshop Notebooks
- [CHR_researchcase_feminism](https://colab.research.google.com/drive/1doxEbj2Zz8cOTzll0JXWsAloQkI11Oa5?usp=sharing#scrollTo=vOovoqCLbKcL)
- [Introduction to Impresso Embedding](https://github.com/impresso/impresso-datalab-notebooks/blob/main/workshop_resources/ws4-embeddings/Impresso_Intro_Embedding_API.ipynb)

### 📝 General Documentation
- [Impresso Py](https://impresso.github.io/impresso-py/) 
- [Impresso Public API](https://dev.impresso-project.ch/public-api/v1/docs/) (*development* version) 
- [Impresso Hugging Face](https://huggingface.co/impresso-project)

### Further documentation
