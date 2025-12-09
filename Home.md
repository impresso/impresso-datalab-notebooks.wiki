# Impresso Datalab Workshop Wiki

## CHR Impresso Workshop - Luxembourg, 09.12.2025

- ☎️ 🪲 For communication and bugs, join our [Discord channels](https://discord.gg/d6pUSPwV) 

- 💾 [Word document for note keeping](https://docs.google.com/document/d/1HDUMu7TtPEGPl31VCMVWjcZAITF4USBUNznnksDX5vQ/edit?usp=sharing) 

- 📹 [Workshop slides](https://docs.google.com/presentation/d/1ylse0XyCMSMCKKpjYfXRSHkhPysVBt4Gpm5B5bfSp40/edit?usp=drive_link)


## 🗓️ Workshop Agenda

09:30-10:30: Introduction to Impresso Web App & Datalab

10:30-11:00: Presentation of the Research case and splitting in groups

11:00-11:30: Coffee break

11:30-12:45: Working through the Research case

12:45-13:00: Group presentation of the research case results


## 🔧 Setup instructions
Please refer to the *development* platform of Impresso: https://dev.impresso-project.ch

1. **Get your *development* Public API token**: log in with your *development* Impresso account and retrieve your token from:
https://dev.impresso-project.ch/datalab/token
2. **Connect to the *development* Public API**: ensure that your notebooks point to the *development* version of the Impresso Public API:
```python
from impresso import connect

impresso = connect('https://dev.impresso-project.ch/public-api/v1')
```

### 📚 Workshop Notebooks
- [CHR_researchcase_feminism](https://colab.research.google.com/drive/1doxEbj2Zz8cOTzll0JXWsAloQkI11Oa5?usp=sharing#scrollTo=vOovoqCLbKcL)
- [Introduction to Impresso Embedding](https://github.com/impresso/impresso-datalab-notebooks/blob/main/workshop_resources/ws4-embeddings/Impresso_Intro_Embedding_API.ipynb)

### 📝 General Documentation
- [Impresso Py](https://impresso.github.io/impresso-py/) 
- [Impresso Public API](https://dev.impresso-project.ch/public-api/v1/docs/) (*development* version) 
- [Impresso Hugging Face](https://huggingface.co/impresso-project)

