<html><head></head><body><h1>YouTIL AI Wiki 🤖</h1>
<h3><a href="">서비스 바로가기</a></h3>
<p><a href="https://github.com/100-hours-a-week/1-team-YouTIL-AI">AI Repository</a></p>

## 설계 문서
### 1단계: [Big Bang 방식 수작업 배포](./Cloud-Assignment-1)

### 2단계: [CI(지속적 통합) 파이프라인 구축](./Cloud-Assignment-2)

### 3단계: [CD(지속적 배포) 파이프라인 구축](./Cloud-Assignment-3)

## 📌 목차
> - [사용 기술](#사용-기술)
> - [설계 문서](#설계-문서)
>   - [단계1. 모델 API 설계](./AI-Assignment-1)
>   - [단계2. 모델 추론 성능 최적화](./AI-Assignment-2)
>   - [단계3. 서비스 아키텍처 모듈화](./AI-Assignment-3)
> - [트러블 슈팅](#트러블-슈팅)

## 사용 기술
구분 | 도구 | 비고
---|---|-----
base model | Qwen, Gemma, Phi | 각각 코드 해석, til 생성, 질문 생성
vector DB | Qdrant | 추가 예정
stack | PyTorch, LangChain, RAG, LoRA | 추가 예정
serving | vLLM, Fast API |
dev environment | GCP, Nvidia | Docker, Kubernetes
