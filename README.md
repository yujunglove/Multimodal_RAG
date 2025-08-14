# Multimodal RAG (Retrieval-Augmented Generation)

## 프로젝트 개요
이 프로젝트는 **다중 모달리티**를 지원하는 고급 RAG(Retrieval-Augmented Generation) 시스템입니다. 텍스트, 이미지, 테이블, 차트 등 다양한 형태의 데이터를 통합하여 처리하고, 더욱 정확하고 포괄적인 정보 검색 및 질의응답을 제공합니다.

## 🎯 주요 기능
- 🖼️ **이미지 분석**: 문서 내 이미지, 차트, 그래프 자동 인식 및 분석
- 📊 **테이블 처리**: 복잡한 표 구조 파싱 및 데이터 추출
- 📄 **텍스트 처리**: 다양한 문서 형식 지원 (PDF, DOCX, HTML 등)
- 🔍 **멀티모달 검색**: 텍스트와 이미지를 동시에 고려한 검색
- 💬 **통합 질의응답**: 여러 모달리티의 정보를 종합한 답변 생성
- 🧠 **컨텍스트 융합**: 다양한 데이터 타입 간의 관계 이해

## 🛠 기술 스택
- **Python**: 3.8+
- **LangChain**: 멀티모달 RAG 파이프라인 구축
- **OpenAI GPT-4V**: 비전 기능을 포함한 언어 모델
- **CLIP**: 이미지-텍스트 임베딩
- **Unstructured**: 문서 파싱 및 구조화
- **ChromaDB/FAISS**: 벡터 저장소
- **PIL/OpenCV**: 이미지 처리
- **Transformers**: 다양한 모달리티 모델

## 📁 프로젝트 구조
```
Multimodal_RAG/
├── PRJ04_W2_005_Multimodal_RAG (1).ipynb      # 메인 노트북
├── .gitignore                                 # Git 무시 파일
├── README.md                                  # 프로젝트 문서
└── .venv/                                     # 가상환경
```

## 🚀 시작하기

### 1. 환경 설정
```bash
# 가상환경 생성 및 활성화
python -m venv .venv
source .venv/bin/activate  # macOS/Linux
# 또는
.venv\Scripts\activate  # Windows

# 필요한 패키지 설치
pip install langchain openai jupyter
pip install unstructured[all-docs]  # 문서 처리
pip install chromadb faiss-cpu      # 벡터 저장소
pip install clip-by-openai          # 이미지-텍스트 임베딩
pip install pillow opencv-python    # 이미지 처리
pip install transformers torch      # 모델 처리
pip install python-dotenv pandas numpy
```

### 2. 환경 변수 설정
```bash
# .env 파일 생성
OPENAI_API_KEY=your_openai_api_key_here
```

### 3. 노트북 실행
```bash
jupyter notebook
# 메인 노트북 파일 열기
```

## 🔧 주요 구성 요소

### 1. 문서 로딩 및 파싱
```python
from unstructured.partition.auto import partition
from langchain.document_loaders import UnstructuredFileLoader

# 다양한 형식의 문서 로드
elements = partition(filename="document.pdf")
```

### 2. 멀티모달 임베딩
```python
import clip
import torch

# 이미지와 텍스트의 공통 임베딩 공간
model, preprocess = clip.load("ViT-B/32", device="cuda")
```

### 3. 이미지 분석
```python
from PIL import Image
import cv2

# 이미지에서 텍스트 및 구조 추출
def analyze_image(image_path):
    image = Image.open(image_path)
    # OCR, 객체 감지, 차트 분석 등
    return extracted_info
```

### 4. RAG 파이프라인
```python
from langchain.chains import RetrievalQA
from langchain.vectorstores import Chroma

# 멀티모달 검색 체인 구성
qa_chain = RetrievalQA.from_chain_type(
    llm=gpt4_vision,
    chain_type="stuff",
    retriever=multimodal_retriever
)
```

## 📋 지원하는 모달리티

### 텍스트 모달리티
- **문서 형식**: PDF, DOCX, HTML, Markdown, TXT
- **구조화**: 제목, 단락, 목록, 인용문
- **언어**: 다국어 지원 (한국어, 영어 등)

### 이미지 모달리티
- **이미지 형식**: JPG, PNG, GIF, TIFF, BMP
- **차트/그래프**: 막대 차트, 선형 차트, 파이 차트
- **다이어그램**: 플로우차트, 조직도, 시스템 다이어그램
- **사진**: 실물 사진, 스크린샷

### 테이블 모달리티
- **표 인식**: 복잡한 테이블 구조 파싱
- **데이터 추출**: 셀 내용 및 관계 추출
- **스타일 보존**: 병합 셀, 테두리, 색상 정보

### 혼합 모달리티
- **인포그래픽**: 텍스트와 이미지가 결합된 콘텐츠
- **주석이 있는 이미지**: 캡션, 라벨이 포함된 이미지
- **리치 문서**: 다양한 요소가 포함된 복합 문서

## 🔍 사용 예시

### 기본 질의응답
```python
# 다양한 질문 유형
questions = [
    "문서에 포함된 차트에서 2023년 매출은 얼마인가요?",
    "이미지에 나타난 제품의 특징을 설명해주세요.",
    "표에서 가장 높은 수치는 무엇인가요?",
    "다이어그램의 프로세스 흐름을 설명해주세요."
]

# 멀티모달 RAG를 통한 답변
for question in questions:
    answer = multimodal_rag.invoke({"question": question})
    print(f"Q: {question}")
    print(f"A: {answer}")
```

### 고급 검색
```python
# 모달리티별 필터링된 검색
def search_by_modality(query, modality_type="all"):
    if modality_type == "image":
        # 이미지 기반 검색
        results = image_retriever.search(query)
    elif modality_type == "table":
        # 테이블 기반 검색
        results = table_retriever.search(query)
    else:
        # 통합 검색
        results = multimodal_retriever.search(query)
    return results
```

### 이미지 분석 및 질의
```python
# 이미지에 대한 상세 분석
def analyze_and_query_image(image_path, question):
    # 이미지 로드 및 전처리
    image = load_and_preprocess(image_path)
    
    # GPT-4V를 사용한 이미지 분석
    analysis = gpt4_vision.analyze(image, question)
    
    # 관련 텍스트 정보와 결합
    context = retrieve_related_text(analysis)
    
    # 최종 답변 생성
    answer = generate_comprehensive_answer(analysis, context, question)
    return answer
```

## 🎯 활용 사례

### 1. 기업 보고서 분석
- **재무 차트**: 수익, 비용, 성장률 분석
- **조직도**: 회사 구조 및 인사 정보
- **제품 카탈로그**: 제품 이미지 및 사양

### 2. 연구 논문 처리
- **그래프/차트**: 실험 결과 및 데이터 분석
- **다이어그램**: 시스템 아키텍처, 프로세스 플로우
- **표**: 실험 데이터, 비교 분석

### 3. 교육 자료 분석
- **교과서**: 텍스트, 이미지, 표가 혼합된 콘텐츠
- **프레젠테이션**: 슬라이드의 다양한 요소 분석
- **문제집**: 문제와 해답, 해설 이미지

### 4. 의료 문서 처리
- **의료 이미지**: X-ray, MRI, CT 스캔 분석
- **진료 기록**: 텍스트와 이미지가 결합된 기록
- **연구 데이터**: 임상 시험 결과 및 차트

## 🔬 핵심 기술

### 1. 멀티모달 임베딩
- **CLIP**: 이미지와 텍스트의 공통 표현 학습
- **ALIGN**: 대규모 이미지-텍스트 쌍 학습
- **LayoutLM**: 문서 레이아웃 이해

### 2. 이미지 처리
- **OCR**: 이미지 내 텍스트 추출
- **Object Detection**: 객체 인식 및 위치 파악
- **Chart Recognition**: 차트 타입 분류 및 데이터 추출

### 3. 문서 구조 분석
- **Layout Analysis**: 문서 레이아웃 이해
- **Table Detection**: 표 인식 및 파싱
- **Section Classification**: 섹션별 내용 분류

### 4. 정보 융합
- **Cross-Modal Attention**: 모달리티 간 관계 학습
- **Hierarchical Retrieval**: 계층적 정보 검색
- **Context Integration**: 다양한 컨텍스트 통합

## 📈 성능 최적화

### 1. 효율적인 인덱싱
```python
# 모달리티별 별도 인덱스 구성
text_index = create_text_index(text_chunks)
image_index = create_image_index(image_embeddings)
table_index = create_table_index(table_data)
```

### 2. 캐싱 전략
```python
# 이미지 임베딩 캐싱
@lru_cache(maxsize=1000)
def get_image_embedding(image_path):
    return clip_model.encode_image(load_image(image_path))
```

### 3. 병렬 처리
```python
# 다중 모달리티 병렬 검색
from concurrent.futures import ThreadPoolExecutor

def parallel_multimodal_search(query):
    with ThreadPoolExecutor() as executor:
        text_future = executor.submit(search_text, query)
        image_future = executor.submit(search_images, query)
        table_future = executor.submit(search_tables, query)
        
        results = {
            'text': text_future.result(),
            'image': image_future.result(),
            'table': table_future.result()
        }
    return integrate_results(results)
```

## ⚠️ 주의사항
- 이미지 파일 크기가 클 경우 처리 시간 증가
- GPU 메모리 부족 시 배치 크기 조정 필요
- 저작권이 있는 이미지 사용 시 라이센스 확인
- 개인정보가 포함된 문서 처리 시 보안 고려

## 🔮 향후 개선 계획
- [ ] 동영상 모달리티 지원 추가
- [ ] 오디오 데이터 처리 기능
- [ ] 실시간 스트리밍 처리
- [ ] 3D 모델 및 점군 데이터 지원
- [ ] 더 빠른 임베딩 모델 적용
- [ ] 웹 인터페이스 개발
- [ ] 모바일 앱 지원

## 📚 참고 자료
- [LangChain Multimodal Documentation](https://python.langchain.com/docs/use_cases/multimodal)
- [OpenAI GPT-4V Documentation](https://platform.openai.com/docs/guides/vision)
- [CLIP Paper](https://arxiv.org/abs/2103.00020)
- [Unstructured Library](https://github.com/Unstructured-IO/unstructured)
- [ChromaDB Documentation](https://docs.trychroma.com/)

## 🤝 기여하기
이 프로젝트에 기여하고 싶으시다면:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 라이센스
이 프로젝트는 교육 목적으로 제작되었습니다.

## 👤 개발자
- **김유정** - 메인 개발자
- 연락처: GitHub Issues를 통해 문의해주세요

## 🙏 감사의 말
- OpenAI의 GPT-4V 모델 제공
- LangChain 커뮤니티의 지속적인 발전
- CLIP 모델을 제공한 OpenAI 연구팀
- Unstructured 라이브러리 개발팀

---

*이 프로젝트는 텍스트, 이미지, 테이블 등 다양한 모달리티를 통합하여 더욱 풍부하고 정확한 정보 검색 및 질의응답을 제공하는 차세대 RAG 시스템입니다.*
