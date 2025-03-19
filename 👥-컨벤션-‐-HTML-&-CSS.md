## 네이밍 룰

케밥 케이스 | kebab-case

<br />

## 테일윈드 적용

HTML 파일 마크업에 직접 적용하는 방식 보다는, CSS 파일에 @them, @layer components { @apply: ; } 구조를 주로 활용한다.

<br />

## 반응형 규격

### 모바일

모바일 규격에서는 콘텐츠를 반응형으로 구현한다.

- min-width: 300px
- max-width: 1023px

<br />

### 웹

웹 규격에서는 콘텐츠를 고정형으로 구현한다.

- min-width: 1024px

웹 규격에서 주요 콘텐츠의 가로 너비를 1050px 로 고정, 제한한다.

- w-[1050px]