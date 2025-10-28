# 🧠 Impresso Datalab Workshops Wiki

## WS4 Luxembourg, 30-31 Oct 2025
Exploring potential uses of embeddings to advance the Impresso Web App and Datalab. 

☎️ 🪲 For communication and bugs, join our [Discord channels](https://discord.com/channels/1339181811271602187/1432312295945670716) #ws4-embeddings and #ws4-ws4-embeddings-errors

💾 [Google drive](https://drive.google.com/drive/folders/1lr3tOkjL9cz5XVTIPzbfr31Ny_lH270D): slides & word documents for notekeeping

<img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/7b6942f6-10ad-4844-8803-b91e332277d0" />
[Workshop Agenda](https://docs.google.com/document/d/1VD5z9V89RTWiRS8jb1K6k63o7EHYkJe4OeNs3QzlsWs/edit?usp=sharing)


### 🔧 Setup instructions
Please refer to the *development* platform of Impresso: https://dev.impresso-project.ch

1. **get your *development* Public API token**: log in with your *development* Impresso account and retrieve your token from:
https://dev.impresso-project.ch/datalab/token
2. **connect to the *development* Public API**: ensure that your notebooks point to the *development* version of the Impresso Public API:
```python
from impresso import connect

impresso_session = connect('https://dev.impresso-project.ch/public-api/v1')
```
### 📝 Documentation
- [Impresso Py](https://impresso.github.io/impresso-py/) 
- [Impresso Public API](https://dev.impresso-project.ch/public-api/v1/docs/) (*development* version) 
- [Impresso Hugging Face](https://huggingface.co/impresso-project)

#### Notebooks documenting embeddings
- [Tools](https://github.com/impresso/impresso-py/blob/embeddings-search/examples/notebooks/tools.ipynb)
- [Experiments](https://github.com/impresso/impresso-py/blob/embeddings-search/examples/notebooks/experiments.ipynb)
- [Images](https://github.com/impresso/impresso-py/blob/embeddings-search/examples/notebooks/images.ipynb)

#### Other notebooks documenting Impresso py
- [Notebooks Impresso-py repository](https://github.com/impresso/impresso-py/tree/main/examples/notebooks)

#### Known technical limitations

1. This is the first public exposure of the embeddings in the interface: expect a few rough edges.
2. The system works, but can be fragile at times (wrap code in try/except)
3. Embeddings of external documents is supported, but avoid very large texts. (max ~ 10,000 characters)
4. Mind the limit page size argument: Use a low value (3-5) when searching by embeddings
5. Rate limits may interrupt your code - avoid talking to Impresso in long for loops (add pauses time.sleep)
6. You will certainly experience query latency or time-outs - please be patient and retry (especially when you see code 418). 
7. Occasionally, the firewall might throw a spanner (talk to us if you see an error with HTML in it)
8. In short: Things should work, but please handle them gently - thanks !


### 📚 Workshop Notebooks
[Introduction - A Quick Overview of the Impresso Embedding API](https://github.com/impresso/impresso-datalab-notebooks/blob/main/workshop_resources/ws4-embeddings/Impresso_Intro_Embedding_API.ipynb)

[1. RAG & OCR](https://github.com/impresso/impresso-datalab-notebooks/blob/main/workshop_resources/ws4-embeddings/ImpressoRag.ipynb)

[2. Align multilingual data](https://github.com/impresso/impresso-datalab-notebooks/blob/main/workshop_resources/ws4-embeddings/MultiLingual.ipynb)

[3. Connecting your data to Impresso](https://github.com/impresso/impresso-datalab-notebooks/blob/main/workshop_resources/ws4-embeddings/docking2impresso.ipynb)

[4. Exploring Event Detection](https://github.com/impresso/impresso-datalab-notebooks/blob/main/workshop_resources/ws4-embeddings/EventDetectionGranularity.ipynb)

[5. What about multimodality?](link)


### Workshop Slides
[1_WS4_Impresso_Introduction](https://docs.google.com/presentation/d/1gMCzcG8qjaMZaVq_Ez7WbPg_2MWabr_gwkU2_7aGwH4/edit?slide=id.g38dd7ef33a4_0_922#slide=id.g38dd7ef33a4_0_922)

[2_WS4_Workshop_Instructions](https://docs.google.com/presentation/d/1fNPuKljJKqI2g0xhVhJbfjXcYdQLhwAgHpVmlCnnPOM/edit?slide=id.g39d5f99cfc3_1_138#slide=id.g39d5f99cfc3_1_138)
