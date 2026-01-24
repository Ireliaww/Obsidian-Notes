---
date: 2026-01-18
tags:
  - RAG
  - LLM
---
--- 
# Text Embedding:
相同的文字对应的vector是相似的，看作是文本的DNA，直接搜词会搜不到
利用语义搜索解决了key word搜索的limitation
![[Screenshot 2026-01-18 at 2.08.22 PM.png]]
### Clustering:
kmeans算法

--- 
embedding算法：openai的api
cosine similarity

--- 
text embedding 搜索应用

--- 
Vector DB
query的时候快速能够找到相关的向量 ANN

Weaviate用起来比较麻烦
用Chroma和 Qdrant

--- 
RAG implementation
Unstructured-IO API --> 用来提取文字
![[Screenshot 2026-01-18 at 2.29.15 PM.png]]
chunking

User Query Pipeline
![[Screenshot 2026-01-18 at 2.30.55 PM.png]]
将用户的问题与DB中进行查找，找到最相似的文字发给大模型。把相关的chunk发给大模型来帮助回答问题。
	大规模处理
>1111

citation：
