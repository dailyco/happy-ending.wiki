## 오늘의 목표 & 오늘 한 일
- [x] Organisms - Selection Response (Selection Box) 구현에 대한 고민
- [ ]  Organisms - Selection Response (Selection Box) 구현
- [x]  Organisms - Full TextField Response (Full TextField + Button) 구현
- [x]  Organisms - Multi TextField Response (Multi TextField Sentence + Button) 구현
- [x]  Organisms - Single TextField Response (Single TextField Sentence + Button) 구현
- [x]  Organisms - GraveStone Response (GraveStone + Button) 구현
- [x]  Organisms - Info Response (Info + Button) 구현
- [x]  TextResponse Template 구현
- [x]  Image Template 구현

<br/>

## 공유할 내용
1. Organisms - Selection Response (Selection Box)
* Q) Selection Box와 Selection Response는 똑같은데 굳이 만들어줘야 할까?
* A) Molecules/FullTextField 또한 TextField 만을 반환하는 역할 (for Molecules에서의 통일성)  
  ⇒ SingleTextField, MultiTextField 모두 Molecules에 존재하는데, 혼자 Atom 가져와 사용하는 것은 통일성이 떨어진다고 생각
<br/>

2. Organisms - GraveStone Response (GraveStone + Button)
* Original) GraveStone의 구성: TextField + Span + Span + TextField
* Change) GraveStone의 구성: TextField + Span + Span + TextArea  
  ⇒ 이에 따라 Atoms에 TextArea 추가 생성

<img src="https://github.com/dailyco/happy-ending/blob/develop/src/assets/wiki/grave-stone.png" alt="grave-stone" width="500"><br/><br/>
들어갈 내용이 여러 줄이 될 수 있다고 생각해서 TextArea로 변경
<br/>

3. D_Question 컴포넌트 이름 수정 필요

<img src="https://github.com/dailyco/happy-ending/blob/develop/src/assets/wiki/react-warning.png" alt="grave-warning" width="600"><br/><br/>
TextResponse Template 생성중 위와 같은 경고를 띄워서 어떤 경고인지 찾아보니, 컴포넌트의 명명법에 관한 경고 → PascalCase를 사용하라는 것  
D_Question의 이름을 수정할 필요성이 있다! 석진이랑 이야기 해보자 ⇒ Dquestion으로 바꾸기!
<br/>

4. Template 정리 필요

<img src="https://github.com/dailyco/happy-ending/blob/develop/src/assets/wiki/design1.jpeg" alt="design1" width="600"><br/>
<img src="https://github.com/dailyco/happy-ending/blob/develop/src/assets/wiki/design2.jpeg" alt="design2" width="600"><br/>

- 개별 템플릿  
  [ 1p, 2p, 3p, 4p, 5p, 7p, 14p, 16p, 16-1p, 16-2p, 17p, 24p, 25p, 27p ]
    - [ 1p ] Img + Span
    - [ 2p ] P + Span
    - [ 3p ] H3 + P + Span
    - [ 4p ] InfoResponse + P
    - [ 5p ] D-Question + Span + Span + Span
    - [ 7p ] D-Question + ImgScript + ImgScript
    - [ 14p ] D-Question + ItemBox + Button
    - [ 16p ] D-Question + Button
    - [ 16-1p ] (?) Button ⇒ 미확정
    - [ 16-2p ] (?) Button ⇒ 미확정
    - [ 17p ] D-Question + Img*5
    - [ 24p ] D-Question + GraveStoneResponse
    - [ 25p ] H3 + Span*4

- FullTextFieldTemplate (D-Question + FullTextResponse)  
  [ 7-1p, 7-2p, 12-1p, 12-2p, 13p, 19p, 19-1p, 19-2p, 21p ]
    - 특이 사항: 19p, 19-1p, 19-2p에서 Music API 사용
    - D-Question + SingleTextResponse  
      [ 8-1-1p, 8-2-1p ]
    - D-Question + MultiTextResponse
      [ 8-1-2p, 8-2-2p ]
    - D-Question + SelectionResponse
      [ 6p, 8p, 8-1p, 8-2p, 20p ]
        - SelectionBox 2개 : [ 6p, 8p, 8-1p, 8-2p ]
        - SelectionBox 4개 : [ 20p ]
    - D-Question + Span
      [ 10p, 11p, 23p, 26p ]
    - Image
      [ 9p, 15p, 18p, 22p, 26p ]
<br/>

## 오늘 배운 내용
- react/jsx-pascal-case warning  
  [eslint/ jsx-pascal-case 경고에 관한 공식 문서](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-pascal-case.md)