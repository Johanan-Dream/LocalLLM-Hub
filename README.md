# LocalLLM-Hub

LocalLLM Hub는 로컬 macOS 환경에서 Docker를 사용해 
여러 LLM(OpenAI, Anthropic, Google Gemini)을 하나의 UI로 통합하여  
**Self-hosted AI Tooling 프로젝트**입니다.

구독형 AI 서비스 대신 API 기반 사용량 과금 구조를 선택하여, 비용·운영·확장성을 고려한 구조로 설계하고 운영하고 있습니다.

---

## Background

일상적인 개발 작업과 문서 정리, 아이디어 정리에 AI를 자주 사용하면서  
월 단위 구독형 서비스의 비용과 사용 패턴 사이에 괴리가 있다고 느꼈습니다.

또한 특정 벤더나 플랫폼에 종속되지 않고,  
필요에 따라 모델을 선택해 사용할 수 있는 환경이 필요했습니다.

LocalLLM Hub는 이러한 요구를 충족하기 위해  
**개인 개발 환경에서 직접 사용하기 위한 목적**으로 구성되었습니다.

---

## Architecture Overview

- 개인 MacBook을 로컬 서버처럼 활용
- Docker 기반으로 OpenWebUI 실행
- LLM 연산은 외부 API(OpenAI, Anthropic, Gemini)에 위임
- 대화 기록 및 설정은 로컬 볼륨에 영구 저장

UI와 연산을 분리하여 로컬 리소스 사용을 최소화하면서도,  
필요 시 클라우드 환경으로 이전할 수 있도록 구조를 유지하고 있습니다.

---

## Data Flow

1. OpenWebUI에서 프롬프트 입력
2. GPT / Claude / Gemini 중 모델 선택
3. 선택된 LLM Provider로 API 요청
4. 응답 수신 및 UI 출력
5. 대화 이력 및 메타데이터 로컬 저장

---

## Features

- 단일 UI에서 다중 LLM 선택 가능
- 모델별 대화 세션 관리 및 기록 저장
- Docker Volume 기반 대화 이력 영구 보존
- 고정 비용 없는 사용량 기반 과금
- 로컬 환경과 서버 환경 간 실행 방식 일관성 유지

---

## Tech Stack

- **OS**: macOS
- **Container**: Docker, Docker Compose
- **UI**: OpenWebUI
- **LLM APIs**: OpenAI, Anthropic, Google Gemini
- **Storage**: Docker Volume (Local)

---

## Operational Perspective

이 프로젝트는 기능 개발보다는  
**지속적으로 사용하는 환경을 안정적으로 운영하는 것**에 초점을 둡니다.

- 컨테이너 기반 서비스 실행 및 종료 관리
- UI / 연산 / 비용 책임 분리
- 사용량에 따른 비용 제어
- 벤더 종속 최소화
- 로컬 환경에서의 운영 흐름 관리

---

## Limitations

- 외부 LLM API에 의존하는 구조
- 오프라인 환경에서는 사용 불가
- 대규모 동시 사용을 고려한 구조는 아님

다만 개인 사용 및 소규모 환경에서는  
비용과 관리 측면에서 합리적인 선택이라고 판단하고 있습니다.

---

## Future Improvements

- **비용 모니터링 대시보드 추가**
  - OpenAI / Claude 비용 API를 주기적으로 수집하여 **일별·월별(MTD) 비용**을 저장 및 시각화
  - Gemini는 Google Cloud Billing 데이터를 기반으로 **월별 비용 집계** 및 **월말 예상 청구(Projection)** 제공
  - 목적: 사용량 기반 과금 환경에서 비용을 지속적으로 추적하고, 운영 관점에서 비용을 제어할 수 있도록 개선
- 클라우드 환경(EC2, GCP VM 등)/ 개인 서버로 이전
- RAG 기반 개인 문서 검색 연동
- 사용자 인증 및 접근 제어
- 사용량 및 비용 모니터링 기능 추가
- 필요 시 팀 단위 사용 환경으로 확장

---


