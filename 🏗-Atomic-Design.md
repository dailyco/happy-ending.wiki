## Atomic Design
모든 물질은 원자로 이루어져있고, 원자 단위를 서로 결합하여 분자를 형성하고 차례로 더 복잡한 유기체로 결합하여 우주의 모든 물질을 창조한다는 것을 기반으로한 디자인 시스템 방법론  

### Josh Duck - HTML Periodic Table
<img src="https://bradfrost.com/wp-content/uploads/2012/11/Screen-Shot-2012-11-13-at-5.15.05-PM.png" alt="periodic_table" width="400"><br/>
웹의 원자요소를 보기 쉽게 나누어 놓은 테이블

### Atomic Design 이란
<img src="https://bradfrost.com/wp-content/uploads/2013/06/atomic-design.png" alt="atomic_design" width="400"><br/>
Atomic design은 디자인 시스템을 만드는 하나의 방법론으로서 5개의 구분된 단계가 있다.
 
* Atoms (원자)
* Molecules (분자)
* Organisms (유기체)
* Templates
* Pages

#### Atoms
<img src="https://bradfrost.com/wp-content/uploads/2013/06/atoms.jpg" alt="atom" width="200"><br/>
* 물질의 기본 빌딩 블록
* 웹 인터페이스에 적용
* 컬러, 폰트, 애니메이션과 같은 인터페이스에서 보이지 않는 추상적 요소 포함
* ex) 폼의 텍스트 레이블, 인풋 필드, 버튼, ...(HTML 태그)

#### Molecules
<img src="https://bradfrost.com/wp-content/uploads/2013/06/molecule.jpg" alt="molecule" width="200"><br/>
* 결합된 원자 그룹
* 화합물의 가장 작은 단위
* 그 자체의 특성을 가지고 있음
* "한 가지만하고 그거 하나만 잘해라"의 사고방식 권고
* 원자에 비해 복잡
* ex) 폼(form)

#### Organisms
<img src="https://bradfrost.com/wp-content/uploads/2013/06/organism2.jpg" alt="organism" width="300"><br/>
* 분자를 결합하여 형성 → 서로 결합되어 있는 분자 그룹
* 비교적 복잡
* 인터페이스에서 구분된 영역 형성
* 컴포넌트가 독립적이고(standalone), 기동성있고(portable), 재사용(usable) 가능하게 제작
* ex) 마스터 헤드(주요 분자가 다양한 분자로 형성된), 제품 그리드(반복되는 동일한 분자로 형성된)

#### Templates
<img src="https://bradfrost.com/wp-content/uploads/2013/06/template1.jpg" alt="organism" width="250"><br/>
* 페이지 구성을 위한 꿰메어진 유기체 그룹으로 구성
* 구체적, 상대적으로 추상적인 분자와 원자에 대한 맥락 제공
* HTML 와이어 프레임으로 시작 → 완성도 높은 최종 산출물

#### Pages
<img src="https://bradfrost.com/wp-content/uploads/2013/06/page1.jpg" alt="page" width="250"><br/>
* 템플릿의 특정 인스턴스
* 사용자가 보는 디자인을 정확/구체적으로 구현
* 실체가 있기 때문에 가장 구현 완성도가 높은 레벨
* 사용자 맥락에서 분자, 유기체, 템플릿을 수정하여 더 나은 디자인 맥락으로 개선 가능
* 템플릿의 변형 테스트 가능
<br/>

## Reference
* [Atomic Design (EN)](https://bradfrost.com/blog/post/atomic-web-design/)
* [Atomic Design (KR)](https://brunch.co.kr/@ultra0034/63)
