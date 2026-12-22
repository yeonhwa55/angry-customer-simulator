# 😡 진상 손님 시뮬레이터

화난 손님을 말이나 글로 응대하며 연습하는 고객응대 훈련 챗봇입니다.

## 기능
- 상황 4종, 난이도 3단계
- 응대에 따라 오르내리는 분노 게이지와 판정 이유
- 분노에 따라 말 속도·높이·크기가 달라지는 손님 목소리 (SSML)
- 마이크 응대 (음성 인식) 또는 타자 응대
- 종료 후 점수, 잘한 점, 고칠 점, 모범 답변

## 구성
음성 입력 → Azure AI Speech (빠른 전사) → Azure OpenAI (역할 연기·판정) → Azure AI Speech (TTS)

## 실행
    pip install -r requirements.txt
    cp .env.example .env   # 값 채우기
    streamlit run app.py

## 배포 (Streamlit Community Cloud)
1. 이 폴더를 GitHub 저장소에 올립니다 (.env 는 올리지 않습니다).
2. share.streamlit.io 에서 저장소와 app.py 를 고릅니다.
3. Advanced settings > Secrets 에 .env.example 의 항목을 `이름 = "값"` 형식으로 넣습니다.
