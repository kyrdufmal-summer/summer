# TIL — 2026-12-09 | Advanced RAG CH01 후속 검증 · CH02 LangChain 기초

> 같은 날짜의 [기존 TIL](2026-12-09.md)을 보존하고 오후 학습 및 후속 증거를 별도 기록한다. 화면 관찰, 전달받은 보고, 강의안의 기대 결과를 구분한다.

## 1. 오늘 한 일과 핵심 질문

- CH01: 개인 DB 적재와 LIVE 질의 흐름을 정리하고 LangSmith 실행 기록을 관찰했다.
- React 사용자 화면과 FastAPI의 역할, Vercel 공개 MOCK과 로컬 LIVE 분리 이유를 학습했다.
- CH02: 16개 빌딩블록 중 강사가 확인한 6개를 기준으로 현재 학습 위치를 파악하고 LangChain 메시지 Fixture를 실행했다.
- 핵심 질문: 작동하는 AI 서비스를 어떻게 재사용 가능한 실행 체인으로 구성하고, 각 단계의 결과를 검증할 것인가?

## 2. 전체 구조와 데이터 흐름

강사 확인 범위(사용자 전달): React·Vercel, FastAPI, LLM API, PDF·Embedding, Supabase·pgvector, LangSmith. 이는 학습 범위 확인이지 모든 기능의 운영 검증 완료를 의미하지 않는다.

```text
적재: PDF → 텍스트 추출 → 청킹 → 임베딩 → 개인 DB
질의: 사용자 화면 → FastAPI → 질문 임베딩 → 벡터 검색
      → 검색 근거와 프롬프트 구성 → 모델 → 응답 반환
관측: 계측된 실행 단계 → LangSmith (승인된 경우)
```

PDF 적재는 모델 재학습이 아니라 검색 가능한 지식 창고를 만드는 작업이다. React는 사용자 인터페이스, Swagger는 API 개발·검증 도구, FastAPI는 요청 처리 경계다. 화면 디자인 변경 후에도 API 계약이 유지되어야 한다.

## 3. 수행 작업 및 검증 증거

| 항목 | 상태 | 증거 수준 |
|---|---|---|
| PDF 3페이지, 청크 3개, 1536차원 임베딩, 배치 요청 1회 및 개인 테이블 3행 저장 | 보고됨 | 당일 작업 보고; DB 직접 재조회하지 않음 |
| LIVE 질문 및 LangGraph Trace | 화면 확인 | 공유된 LangSmith 화면에서 live=true, 답변 및 실행 트리 관찰 |
| React–FastAPI MOCK 연동 | 화면상 PASS | 공유 화면의 모델 호출 0회 및 안전 안내 표시 |
| M01~M04 및 Vercel MOCK 배포 | 보고됨 | 사용자 전달 설명; 독립 재실행 없음 |
| CH02 메시지 Fixture | 화면 확인 | 터미널에 system/human 및 mode=FIXTURE model_api_calls=0 표시 |
| 공식 개발셋 기준선 9-B-3 | HOLD | 강사 개발 질문 세트 미수령이라는 전달 보고 |
| CH02 나머지 STEP 및 통합 회귀 | 미확인 | 실행 증거 없음 |

### LangSmith에서 관찰한 단일 실행

| 단계 | 표시 시간 |
|---|---:|
| LangGraph 전체 | 8.42초 |
| route | 0.00초 |
| retrieve | 4.76초 |
| prevention | 3.65초 |
| ChatOpenAI (하위 Run) | 3.46초 |

검색 단계가 이 실행에서 가장 오래 걸렸다. 하위 Run 시간은 상위 Run에 포함되므로 합산하면 중복된다. 단일 실행만으로 평균 지연이나 병목 원인을 확정할 수 없다. 답변과 근거 필드가 표시되었으나 원문 대조에 따른 정확도 검증은 별도다. Trace ID 및 문서 본문은 공개 기록에서 제외한다.

## 4. CH02 학습: LangChain

기존 Python 기능을 공통 Runnable 인터페이스로 연결하는 것이 목표다. 검색 전략 개선은 후속 장의 범위다.

```python
# 개념 예시: 실제 실행 결과가 아님
chain = prompt | model | parser
result = chain.invoke({"question": "합성 질문"})
```

- Prompt: 변수와 지시를 메시지로 구성한다. System/Human/AI는 메시지 역할이며 접근 권한을 대체하지 않는다.
- Model: 메시지를 받아 응답 객체를 반환한다.
- Parser: 응답을 애플리케이션이 사용할 형식으로 변환한다.
- LCEL의 |: Runnable 조합 연산이다. 입력 dict → ChatPromptValue → AIMessage → 문자열 계열 출력의 경계를 관찰한다.
- Structured Output: JSON 문법, Pydantic 스키마, 근거 정확성은 서로 다른 검증이다. 형식이 맞아도 수량이 틀릴 수 있다.
- Adapter: 제공자 차이를 공통 계약으로 감싼다. 실제 모델 호환성은 별도 검증한다.
- invoke / batch / ainvoke / stream: 단건 / 다건 / 비동기 / 조각 전달. 비동기가 자동으로 빨라지는 것은 아니며 Fixture stream은 실제 토큰 스트리밍이 아니다.

## 5. 시행착오와 해결

| 문제 | 원인 | 해결 및 확인 기준 |
|---|---|---|
| 6개 기술이 왜 필요한지 이해하기 어려움 | 설치·실행 순서와 전체 아키텍처를 혼동 | 적재·질의·관측 흐름을 분리하고 각 부품의 입출력을 설명 |
| LangSmith 화면의 의미 혼동 | 답변 성공과 관측·평가를 동일시 | Input/Output/Run/Latency를 분리하고 검색 근거 원문 대조 계획 수립 |
| Fixture와 MOCK 혼동 | 둘 다 외부 모델을 호출하지 않는 테스트 경로 | 기존 API MOCK은 API 계약, LCEL Fixture는 실제 Runnable 인터페이스와 가상 응답 검증 |
| 기준선 완료 여부 혼동 | 단일 성공과 개발셋 평가를 혼동 | 공식 개발셋 미수령은 HOLD, 임시 복합질문 평가와 분리 |
| 학습 지도와 실제 구현 혼동 | 기존 코드에서 LangGraph가 실행된 사실을 학습 완료로 오인 | 강사 확인 범위·코드 구현·실행 증거를 각각 관리 |

## 6. 명령어와 목적

실제 화면에서 확인한 명령: `python lesson17_lab.py messages`. 결과는 system/human 메시지와 `mode=FIXTURE model_api_calls=0`이었다. 추적 비활성화 설정도 화면에서 확인했다.

다음은 강의안의 후속 명령이며 실행 완료로 기록하지 않는다.

| 명령 | 목적 |
|---|---|
| python lesson17_lab.py prompt | 템플릿 변수 치환 |
| python lesson17_lab.py stages | 단계별 자료형 관찰 |
| python lesson17_lab.py compare | 직접 Python과 LCEL의 합성 결과 비교 |
| python lesson17_lab.py invalid | 스키마 오류 거부 확인 |
| python lesson17_lab.py batch / async / stream | 실행 방식 비교 (각각 별도 명령) |
| python -m unittest -v test_lesson17_lab | CH02 자동 테스트 |
| python -m pytest -q | 승인된 Starter Kit에서 기존 API 회귀 |

## 7. 다음 단계 및 포트폴리오

- CH02 STEP 03~14를 Fixture 우선으로 진행하고 예상/실측 출력, 종료 상태, 호출 수를 기록한다.
- 기존 API, 개인 DB 읽기 전용 검증, Vercel Preview health/MOCK/UI를 확인한다. CH02 운영 API 연결은 별도 증거가 필요하다.
- 공식 개발셋 수령 후 기준선을 측정한다. 임시 평가 스크립트는 호출 범위·비용·DB 변경 여부를 먼저 확인한다.
- 기존 HTML 학습 시뮬레이터에 빌딩블록 지도, 데이터 흐름, LCEL 입출력, Trace 분석 및 이해도 퀴즈를 추가하는 요청을 정리했다. 실제 HTML 수정 완료는 미확인이다.

포트폴리오 관점의 역량 증거는 API 경계 이해, 벡터 검색 데이터 흐름 설계, 실행 모드 격리, Trace 기반 장애 분석, 검증 수준 구분이다. 검색 정확도 개선, 운영 배포 안정성, 모델 교체 호환성은 아직 입증하지 않았다.

## 8. 이해도 확인

1. Fixture에서 PASS가 나와도 실제 모델 품질을 보장하지 않는 이유는?
2. 검색 근거가 맞는데 답변이 틀리면 어느 단계를 조사해야 하는가?
3. LangChain 없이도 같은 기능을 구현할 수 있는가? 공통 인터페이스의 이점은?
4. 스키마 검증을 통과한 잘못된 수량을 어떻게 발견할 것인가?
5. 공식 개발셋 없이 기준선 완료를 주장하면 왜 안 되는가?

참고: 당일 공유된 Chapter 02 강의안, 터미널 및 LangSmith 화면, [기존 당일 TIL](2026-12-09.md). 비밀값, 개인 접속정보, 실제 문서 본문은 기록하지 않았다.
