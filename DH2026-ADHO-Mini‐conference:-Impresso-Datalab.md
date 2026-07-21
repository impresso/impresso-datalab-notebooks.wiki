# Impresso Datalab: Embedding Newspapers and Radio Archives for Multimodal and Multilingual Data Analysis

## 📚 Workshop materials
💾 [Google drive](https://drive.google.com/drive/folders/17nU9Zr5JPBfMtnQCTEysWbE581Wfryvj?usp=drive_link)

🎥 [Presentation](https://docs.google.com/presentation/d/1JqA5A9EKe-OO7WYyJyvUmV-BLdx5DbpkSkKMvMxcfL8/edit?usp=sharing)


## 🗓️ Workshop Agenda
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-f31c5d1b-7fff-1a05-d86b-74992d0a0617"><div dir="ltr" style="margin-left:0pt;" align="left">
Time | Activities
-- | --
09:00 – 10:30 | Introductions + Introduction to Impresso Project + Set the goal for the day
10:30 – 11:00 | ☕ Coffee Break
11:00 – 12:30 | Embeddings through the Web App: Introduction to the Impresso Web App + Hands-on activity 
12:30 – 14:00 | 🍽️ Lunch
14:00 – 15:30 | Embeddings through the Datalab: Introduction to the Impresso Datalab + Experimenting with embeddings through notebooks 
15:30 – 16:30 | ☕ Coffee Break
16:30 – 18:00 | Wrap-up discussion: value and limitations of embeddings + Survey
</div><br /></b>

## :newspaper: Web App activity 

Impresso Web App: https://impresso-project.ch/app/

1. Create a collection
- Create a collection using your name as title 
- Search for articles that are representative of the theme you want to study
- Add relevant articles to your personal collection
2. Search for similar articles
- Choose one of the articles in your collection and search for similar articles using embeddings
- Read through the six outputs and document your results (add to spreadsheet: content item id and url)
- Explain in a few words why you think these articles are similar
3. Reflection 
- How does the embedding model understand similarity? 
- Do you think embedding-based search can be useful in your own research? 
- How does it differ from keyword search? 
- Are there cases where keywords and facets remain more efficient to search for documents? 

## 🔧 Datalab setup instructions
Please refer to the Impresso Datalab: https://impresso-project.ch/datalab/

1. **Get your Public API token**: log in with your Impresso account and retrieve your token from:
https://impresso-project.ch/datalab/token
2. **Connect to the Public API**: 
```python
!pip install impresso
from impresso import connect
client = connect()
```

## 📝 General Documentation
- [Impresso project website](https://impresso-project.ch/)
- [Impresso FAQ](https://impresso-project.ch/app/faq)
- [Impresso Python library](https://impresso.github.io/impresso-py/) 
- [Impresso Public API](https://impresso-project.ch/public-api/v1/docs/) 
- [Impresso Hugging Face](https://huggingface.co/impresso-project)



 
