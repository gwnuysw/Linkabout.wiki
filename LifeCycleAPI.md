# react component의 life cycle API

이 API 는 컴포넌트가 여러분의 브라우저에서 나타날때, 사라질때, 그리고 업데이트 될 때, 호출되는 API 입니다.

- 컴포넌트 초기 생성
  - constructor

    컴포넌트가 새로 만들어질 때마다 이 함수가 호출됩니다.
  - componentDidMount

    주로 D3, masonry 처럼 DOM 을 사용해야하는 외부 라이브러리 연동을 하거나, 해당 컴포넌트에서 필요로하는 데이터를 요청하기 위해 axios, fetch 등을 통하여 ajax 요청을 하거나, DOM 의 속성을 읽거나 직접 변경하는 작업을 진행합니다.
- 컴포넌트 업데이트
