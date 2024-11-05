일시: 2024-11-05

참석자: 정유진, 임형준, 노진환, 김도윤, 김정호

# 💡 현재 진행 상황 보고

K005_김도윤

- 라벨 검색
- DI 정리

K012_김정호

- 카메라 없어도 친구 도감 볼 수 있도록 Hardware require false

- 권한 요청 1회 취소 해도 2번 물어보는 것으로 알고 있는데 확인해보시면 좋을 것 같다.

K020_노진환

- 도감 저장 화면 UI  뼈대 구성

![image](https://github.com/user-attachments/assets/1af8e539-dbdc-4d14-b1c5-602f567e6e27)

K043_임형준

- Home UI 뼈대 만들기
![image](https://github.com/user-attachments/assets/62e8f8fc-29b9-48b8-b269-ab9cbeff04a2)
    
- compose navigation 기본적인 부분만 적용
    - 앱 시작 시 Home UI로 이동하는 부분만

K046_정유진

- 도감 UI  뼈대 구성 및 더미 데이터 넣기(Room 완성 되면 그곳에서 데이터 가져와야 함)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/2bbb8f29-3284-4acd-ad09-b4f86946ac99/7eca948e-726b-4455-ab1b-84f642905938/image.png)

# 💡발생 트러블

## Intent 카메라로 촬영 시 썸네일 리턴 문제

## 문제 상황

- 카메라로 사진 촬영시 반환되는 비트맵이 작은 크기의 썸네일용 비트맵

## 문제 해결 진행 예정

- 참고: https://m.blog.naver.com/zoooa16/223038106938
- 비트맵을 받아서 룸DB에 저장하는 방식이 아니라 내부 폴더에 저장할 필요 있음