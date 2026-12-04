# Smart4412 Blackjack

H-smart4412 계열 보드에서 실행하는 블랙잭 게임입니다.

2023년 IoT 프로그래밍 팀 프로젝트로 개발했습니다.

- C, Linux
- [소스 코드](src/main.c)
- [발표 자료·최종 보고서](docs)

## 장치

| 장치 | 용도 |
|---|---|
| 택트 스위치 | Hit·Stand·재시작 입력 |
| FND | 플레이어·딜러 점수 표시 |
| 문자 LCD | 카드·게임 진행 안내 |
| 도트 매트릭스 | 승패 표시 |

## 게임

카드를 배분한 뒤 버튼으로 Hit 또는 Stand를 선택합니다. 딜러는 점수에 따라 행동하며, 게임 결과를 LCD와 도트 매트릭스에 표시합니다.

44장 덱과 원페어 판정 등 변형 규칙을 사용했습니다.

## 시연

  [![Video Label](https://img.youtube.com/vi/PqMq_knkyJ0/0.jpg)](https://youtu.be/PqMq_knkyJ0)

  *일반적으로 게임 진행 후 승리*

  [![Video Label](https://img.youtube.com/vi/B4s2kBhI-HY/0.jpg)](https://youtu.be/B4s2kBhI-HY)

  *특수 규칙(원 페어)가 적용된 게임 진행*

## 실행

대상 보드와 장치 드라이버 필요. 보드에 맞는 툴체인으로 빌드한 뒤 실행.

## 출처 및 참고

- [블랙잭(카드게임)](https://namu.wiki/w/블랙잭(카드게임))

- [H-smart4412TKU를 이용한 가위바위보 베팅머신 구현](https://syki66.github.io/blog/2020/06/15/H-smart4412TKU.html)

- [SnakeGameWithSmart4412](https://github.com/jinwoo1225/SnakeGameWithSmart4412) \- Snake Game

- [배열로 구현한 리스트](https://modernalchemist.tistory.com/38)

  
