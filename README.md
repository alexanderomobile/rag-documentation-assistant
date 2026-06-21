# RAG Documentation Assistant

**Консольный RAG-ассистент по технической документации** для внутренней базы знаний.

> Showcase: документация и схемы. **Исходный код — в приватном репозитории.**

## Задача

Ответы сотрудников только по загруженной документации, без галлюцинаций, с кэшем повторов.

## Стек

Python · OpenAI GPT-4o-mini · ChromaDB · SQLite · RAGAS

## Функциональные блоки

Smart Chunking · Retriever (TOP_K) · Prompt Layer · Cache · Evaluation

## Архитектура

![Architecture](assets/rag-assistant-diagram.svg)

## Запуск

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

**Статус:** ✅ Production-ready

**Case Study:** [portfolio](https://github.com/alexanderomobile/portfolio/blob/main/case-studies/01-rag-documentation-assistant.md)

[@alexanderomobile](https://github.com/alexanderomobile)
