# 😡 진상 손님 시뮬레이터

화난 손님을 말이나 글로 응대하며 연습하는 고객응대 훈련 챗봇입니다.

## 기능
- 상황 4종, 난이도 3단계
- 응대에 따라 오르내리는 분노 게이지와 판정 이유
- 감정 연기 음성(MAI-Voice)과 분노에 따라 달라지는 감정 세기·속도 (SSML)
- 난이도에 따라 튀어나오는 돌발 요구, 콜센터 첫 출근 스토리와 애니메이션
- 헤드셋 버튼으로 말하기 또는 타자 응대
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
