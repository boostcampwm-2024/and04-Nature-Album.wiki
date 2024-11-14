일시: 2024-11-11

참석자: 정유진, 임형준, 노진환, 김도윤, 김정호

# 💡 월요일 진행

- 목표: Figma에 있는 것 전부

## Figma UI 디자인 마무리&RoomDB : 형준, 유진

- 미적 감각을 살려 Home Screen UI/UX 디자인
- 디자인 된 Home Screen 구현

- Splash + Animation
- Room DB Table 빠른 수정 → 코드 2줄만 추가하면 끝나는 부분
    - Location을 위도, 경도 2필드로 나눠서 저장해야함. ←  Double 자료형
        
        <img width="551" alt="SS" src="https://github.com/user-attachments/assets/88c548cd-5d23-499a-8055-c25c8ae390c0">
        
    - datetime에 convert 사용 고려

- detail 화면

## 도감 폴더 확인 + 사진 선택 등 화면 → 정호, 도윤

- UI 화면 구성 먼저
- 기능 구현

<img src = "https://github.com/user-attachments/assets/5f7207f2-5b8c-4887-ad0e-a38b562e49c7" width ="50%"></img>

## 도감 저장 화면 상태 관리 → 진환

![image](https://github.com/user-attachments/assets/1cae2830-4126-457d-81dc-3738e49ed787)

- Configuration change 대응
- 위치정보, 날짜정보 저장 형식(문자열) : yyyy.