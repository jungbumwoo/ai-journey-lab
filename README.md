# LangGraph 워크플로 학습

[main 브랜치로 이동](https://github.com/jungbumwoo/ai-journey-lab/tree/main)

LLM 호출과 도구 사용을 시작으로 LangGraph의 여러 워크플로 패턴을 실습하는 노트북 모음입니다. 각 노트북에는 구현 과정과 학습 메모가 포함되어 있습니다.

## 노트북

1. [LLM 호출과 기본 워크플로](workflows_agents_1_scratch.ipynb) — 메시지 전달, 구조화된 출력, 도구 호출, 순차 및 병렬 워크플로를 살펴봅니다.
2. [Routing](workflows_agents_2_routing.ipynb) — LLM의 분류 결과에 따라 실행 경로를 선택하고 모호한 입력을 처리하는 방법을 살펴봅니다.
3. [Orchestrator-Worker](workflows_agents_3_orchestrator.ipynb) — 보고서 작성을 여러 worker에 나누고 결과를 통합합니다.
4. [Evaluator-Optimizer](workflows_agents_4_evaluate.ipynb) — 농담을 생성하고 평가 피드백을 반영해 다시 작성하는 반복 흐름을 구현합니다.

## 실행 방법

Python 환경에서 필요한 패키지를 설치하고 Jupyter를 실행합니다.

```bash
python -m pip install jupyter langchain langchain-openai langgraph pydantic typing-extensions
jupyter notebook
```

노트북을 열어 위에서부터 셀을 실행합니다. OpenAI API 키가 환경 변수 `OPENAI_API_KEY`에 설정되어 있지 않으면 첫 설정 셀에서 입력을 요청합니다. 실습에는 OpenAI API 호출이 포함되며, 노트북에 지정된 모델에 대한 접근이 필요합니다.

