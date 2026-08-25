
### Todo
*이메일 수신 리스트:
```
{
  "_comment": "receiver의 이메일 주소는 회사 이메일의 경우에 회사 방화벽에서 이메일의 수신자체를 막거나, 스팸함으로 분류되는 경우가 많습니다.",
  "smtp_host": "smtp.gmail.com",
  "smtp_port": 587,
  "sender": "leemgs@gmail.com",
  "receivers": [
    "geunsik.lim@gmail.com",
    "geunsik.lim@samsung.com"
  ],
  "_comment_receivers_by_type": "리포트 종류별 '추가' 수신자입니다(합집합 방식). 위의 공통 'receivers'는 3종 모두 항상 수신하며, 각 종류(morning=조간, evening=석간, consolidated=통합정리)에 적은 주소가 여기에 추가로 합쳐집니다(중복 제거). 예: receivers=[A,B], morning=[C]이면 조간 수신자는 A,B,C.",
  "receivers_by_type": {
    "morning": ["dongwook.kang@samsung.com", "myeongyu.kim@samsung.com", "sunny.youm@samsung.com", "heesik.jeon@samsung.com"],
    "evening": [],
    "consolidated": []
  }
}
```

* 미션: 모니터링 하려는 소송 기사 및  법률 소송 사건들을 빠르고 정확하게 감지하기 위해 기존 검색 기능의 개선 방법을 소개 및 제안해줘. 
```bash
# 미션 설명: 검색의 정확도와 중복 제거를 위해 Hybrid search 방법이 좋은거 같아요. 아래의 참고 내용을 열람해줘. 
그리고나서 기존의 검색 구현 방법에서 더 추가하면  최근의 소송건들을 놓치지 않으면서도 시기 적절하게 대응하기 위하여  
빠르게 감지/검색할수 있는 방법을 연구/설계/개발해야 한다. 

# 참고 내용: 키워드 검색:BM25, Elasticsearch, OpenSearch, Solr, Whoosh, Pyserini, FlashText, RapidFuzz
벡터 검색:FAISS, Chroma, Milvus, Qdrant, Weaviate, Pinecone, HNSWLIB, Annoy, NMSLIB, pgvector
하이브리드 검색:Hybrid Search, EnsembleRetriever, Haystack, LlamaIndex
Reranker:BGE Reranker, Cohere Rerank, Jina Reranker, CrossEncoder
최고 성능 Retrieval:ColBERT, SPLADE
(용도별 Hybrid Search 구성 방법) 
입문/실습:BM25, Chroma
중소규모 실무:FAISS, BM25, Reranker
엔터프라이즈:Qdrant, Hybrid Search, BGE Reranker
최고 성능 연구용:ColBERT, SPLADE, Hybrid Retrieval
```

* courtlistenr의 의미검색 기능 도입하기 
```bash
기다림은 끝났습니다! 의미 검색은 현재 CourtListener에서 이용할 수 있습니다. 이미 API에 포함되어 있으며, 이제 웹사이트에서 자연어를 사용해 판례를 직접 검색할 수 있습니다. 키워드와 자연어 검색을 전환하려면 &/? 토글을 클릭하세요.



https://free.law/2026/05/04/semantic-search-on-courtlistener/


의미검색 방법
1) ?를 체크한다. 
2) "오늘 날자 기준으로 최근 3일 동안 비인가 데이타셋을 이용하여 AI 모델 학습을 하였기 때문에 (기존 소송건의 업데이트 이외에) 원고들이 법원에  소장을 발행한 사건들이 있나요?" 프롬프트를 제출한다. 
3) 결과를 받는다. 

사용 방법
검색창에 간단한 토글 기능을 추가했습니다: 키워드와 의미 검색을 전환할 수 있는 & / ? 아이콘을 클릭하세요. 
마지막 선택은 저장되어 있으니, 돌아와도 같은 모드로 유지됩니다.
& — 키워드 검색 (당신이 알고 사랑하는 기본 검색)
? — 의미 탐색(자연어)


```
### Done
기능 구현을 완료한 내용들은 여기에 위치 시킵니다. 

===================