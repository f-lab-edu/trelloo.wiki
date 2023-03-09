## Sprint 1
### 보일러 플레이트 
- 최대한 재사용할 수 있는 상세한 보일러 플레이트 코드를 만듭니다.

#### 1. component
- 가장 공통으로 재사용할 수 있는 기본 컴포넌트를 정의하고, 컴포넌트 틀을 준비합니다.


|Board|List|Card|CardDetail|
|--|--|--|--|
|<img width="357" alt="스크린샷 2023-03-10 오전 12 18 41" src="https://user-images.githubusercontent.com/67543454/224069307-e0c420ea-5726-439a-90e9-a600ebe34dab.png">|<img width="286" alt="스크린샷 2023-03-10 오전 12 27 49" src="https://user-images.githubusercontent.com/67543454/224071936-60ccbec0-e372-4206-93f3-f38c7468f375.png">|<img width="264" alt="스크린샷 2023-03-10 오전 12 28 05" src="https://user-images.githubusercontent.com/67543454/224072015-e6f11c58-069f-408b-a8dd-0ccdf117647d.png">|<img width="358" alt="스크린샷 2023-03-10 오전 12 26 04" src="https://user-images.githubusercontent.com/67543454/224071417-9445f60b-b201-470b-a3ac-faf688d5eab8.png">|
||AddList|AddCard||
||<img width="273" alt="스크린샷 2023-03-10 오전 1 10 36" src="https://user-images.githubusercontent.com/67543454/224084077-88e02f00-733a-4dd7-9d2e-90a406d18c5d.png">|<img width="273" alt="스크린샷 2023-03-10 오전 1 10 07" src="https://user-images.githubusercontent.com/67543454/224084063-5b62ec7a-60a4-4c73-a135-3e8cf956b9ab.png">||


#### 1차 구현사항
- 리스트, 카드 드래그앤 드롭으로 이동
- 카드 클릭해 상세 영역 열기
- 리스트의 Add card 클릭해 새 카드 추가


<img width="845" alt="스크린샷 2023-03-10 오전 12 33 21" src="https://user-images.githubusercontent.com/67543454/224073505-6cab0f8b-c861-4de7-bfb4-dfa489f230f5.png">

#### utils
- clickaway
- modal: 전역, 사이드
- drag and drop

#### 2. storybook
- 기본 컴포넌트를 스토리북에 등록합니다.

#### 3. jest
- jest 설정