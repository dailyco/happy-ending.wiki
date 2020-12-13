## 오늘의 목표 & 오늘 한 일
- [x] Organism-ResponseSection 구현 방법에 대한 고민
- [ ] Organism-ResponseSection 구현
- [ ] Template 2개 완성 시키기

<br/>

## 공유할 내용
- Organism-ResponseSection 구현 방법

  ResponseSection는 `SelectionBox` || `(Full TextField || Multi TextField Sentence || Single TextField Sentence || GraveStone || Info ) + Button` 으로 구성되어 있다.

  원래는 Molecules에서 생성된 component 를 파라미터(props)로 받아 버튼만 더해 반환(return)하는 것을 생각했는데, 우리가 만들고자 하는 automic design에 맞지 않는 듯한 느낌...

  그럼 ResponseSection을 어떻게 구성시키고 구현해야 할까?

  ⇒ 생각해 볼 수 있는 해결책은 (A)아예 해당 ResponseSection을 구성하는 Molecules들을 따로 분리해 새로운 이름을 붙여 Organisms을 생성하는 방법이 있을 것 같다.