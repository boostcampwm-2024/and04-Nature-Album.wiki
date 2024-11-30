일시: 2024-11-27

참석자: 정유진, 임형준, 노진환, 김도윤, 김정호

# 💡 현재 진행 상황 보고

K005_김도윤

- 동기화 서버에서 로컬에 저장
- TODO
    - 동기화 작업 완료 후 현재 시간 저장
    - 최근 동기화 시간 UI에 적용
    - 문서화
    

K012_김정호

- service 에서 사진 보내면 유해성 검사하기
    - 유해성 단계 → 평범,어른,섹시,포르노가 있는데
        - 섹시랑 포르노일 때 검열
- TODO
    - workmanager 에도 추가
    

K020_노진환

- 친구 선택 및 지도 보기
- TODO
    - 오전 : 문서화
    - 오후 :
        
        지도 컴포저블 리팩토링
        
        마이페이지 친구에 지도,도감 버튼 추가
        
        프로젝트 전체 구조 파악 및 모듈화 준비
        
        사진 저장 취소시 저장된 사진 삭제 → 보류
        
        db에 저장되는 uri 수정 → 보류
        

K043_임형준

- MyPage 동기화 버튼 누르면 즉시 동기화 (기능은 도윤님 기능 그대로 이용)
- splash 애니메이션 시도
    - 진짜 화면만 만들고 Lottie 뒤적거리고… 여러 문서 찾아보고 실패 ⇒ 우선순위 낮게
    - feature/ui-composable-splash
- TODO
    - 리팩토링 관련
        - 라벨 색 변경 관련
        - gemini 프롬프트 튜닝 한국어
    - 사진 찍고 photoSave Screen으로 넘어갈 때 로딩 부분 관련
        - photoSave Screen으로 넘어가고서 라벨에서 로딩하면 어떨지 제안
        - AI 제한 시간 생각해보기
    - 라벨이 고정돼서 바뀌지 않는 문제
    - AI 대기 시간 알잘딱하기

K046_정유진

- 친구 요청 FCM 구현 완료
    
    https://github.com/boostcampwm-2024/and04-Nature-Album/pull/167
    
- TODO
    - 정호님께 권한 설정에 대해서 여쭈어보기
    - PR리뷰 및 머지
    - addSnapshotListener 적용 시켜 친구 Tab UI 반영 개선 PR 요청
    - 마무리 된 친구 기능 dev에 PR 요청
    - 올라가지 않는 키보드 외면하기

# 💡오늘 진행

- PR 리뷰 11시 30분까지 진행 흐 머지 진행

![image](https://github.com/user-attachments/assets/8896e6e4-143f-46fa-95d0-3e78f3e687c6)


- 멘토링 일지 작성 6시 ~ 7시 → 멘토님께 전달

문서화 이번 주 토요일까지(이래도 밀리니깐)

<img width="811" alt="image" src="https://github.com/user-attachments/assets/7b16eaac-ad9e-4277-9423-8c59622fa269">