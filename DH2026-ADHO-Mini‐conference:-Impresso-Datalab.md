# Impresso Datalab: Embedding Newspapers and Radio Archives for Multimodal and Multilingual Data Analysis

### :mag: Feedback survey: https://docs.google.com/forms/d/e/1FAIpQLSepd0TflB_pC_Bxzf5BpFPcNiwbGs54Q-IXW69wc2s3Nz13Uw/viewform

## 📚 Workshop materials
💾 [Google drive](https://drive.google.com/drive/folders/1N5BpAkCbSJio3ljpbhCPO7hrQpb0P810?usp=sharing)

🎥 [Presentation](https://docs.google.com/presentation/d/1WzesoJLj0oSdkZkwxDbkNsbj_7Oq7EpCni3K1g-_XuQ/edit?usp=sharing)


## 🗓️ Workshop Agenda
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-f31c5d1b-7fff-1a05-d86b-74992d0a0617"><div dir="ltr" style="margin-left:0pt;" align="left">
Time | Activities
-- | --
09:00 – 10:30 | Introductions + Introduction to Impresso Project + Set the goal for the day
10:30 – 11:00 | ☕ Coffee Break
11:00 – 12:30 | Introduction to the Impresso Web App + Hands-on activity on embeddings 
12:30 – 14:00 | 🍽️ Lunch
14:00 – 15:30 | Introduction to the Impresso Datalab + Experimenting with cross-lingual and multimodal search through codebooks 
15:30 – 16:00 | ☕ Coffee Break
16:00 – 17:00 | Wrap-up discussion: value and limitations of embeddings + Survey
</div><br /></b>

## :newspaper: Web App activity 

Impresso Web App: https://impresso-project.ch/app/

1. **Create a collection**
- Create a collection using your name as title 
- Search for articles that are representative of the theme you want to study
- Add relevant articles to your personal collection

2. **Search for similar articles**
- Choose one of the articles in your collection and search for similar articles using embeddings
- Read through the six outputs and document your results (add to spreadsheet: content item id and url)
- Explain in a few words why you think these articles are similar

## 🔧 Impresso Datalab activity

1. **Get your Public API token**: log in with your Impresso account and retrieve your token from:
https://impresso-project.ch/datalab/token

2. **Connect to the Public API**: 
```python
!pip install impresso
from impresso import connect
client = connect()
```

3. **Reflection**
- Is cross-lingual embeddings useful to your research?
- Is multimodal embeddings useful to your research?
- How does it differ from keyword search? 
- Would you use embeddings to retrieve documents for your research?

## 📝 General Documentation
- [Impresso project website](https://impresso-project.ch/)
- [Impresso FAQ](https://impresso-project.ch/app/faq)
- [Impresso Python library](https://impresso.github.io/impresso-py/) 
- [Impresso Public API](https://impresso-project.ch/public-api/v1/docs/) 
- [Impresso Hugging Face](https://huggingface.co/impresso-project)
- [Impresso LREC2026](https://infoscience.epfl.ch/entities/publication/a60d46fb-c2b2-4aed-9c13-dbacb2053596)


 
