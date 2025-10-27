🧠 Impresso Datalab Notebooks Wiki

(Work in Progress)

# 🧪 Workshops

## WS4 Luxembourg, 30-31 Oct 2025
We are proposing experiments during this workshop. Please refer to the *development* platform of Impresso:[dev.impresso-project.ch](https://dev.impresso-project.ch)

### Setup instructions
1. **get your *development* Public API token**: log in with your *development* Impresso account and retrieve your token from:
https://dev.impresso-project.ch/datalab/token
2. **connect to the *development* Public API**: ensure that your notebooks point to the *development* version of the Impresso Public API:
```python
from impresso import connect

impresso_session = connect('https://dev.impresso-project.ch/public-api/v1')
```
### 📚 Workshop Notebooks

[1. Linking Resources to internal](link)

[2. Align multilingual data](link)

[3. Multimodality](link)

[4. Multimodality](link)

Special challenge:
[5. Opening new perspectives: OCR and RAG]()
