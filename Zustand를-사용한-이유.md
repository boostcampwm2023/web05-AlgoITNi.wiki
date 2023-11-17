## 상태관리 라이브러리 선택

마이크 on/off, 카메라 on/off옵션을 설정 화면과 Room내부에 접속해서도 변경할 수 있어야 하고 두 상태는 공유되는 상황이어야만 했음 ⇒ **`전역 상태 관리가 필요한 상황`**

![img](https://github.com/boostcampwm2023/web05-AlgoITNi/assets/99241871/0430a360-b1e0-4a77-8fbc-830d0486c8d8)|![img](https://github.com/boostcampwm2023/web05-AlgoITNi/assets/99241871/80ec6a62-f5c3-4969-95d1-10f28ce096f3)
---|---|

이에 따라 전역 상태관리 라이브러리 도입을 시도함

### 왜 Context API를 사용하지 않았나?

![Untitled](https://github.com/boostcampwm2023/web05-AlgoITNi/assets/99241871/459c1d73-fb65-40c8-877d-c6291ed3de8e)

⇒ Context API를 사용하는 상위 요소가 리렌더링 되면 React.memo가 없는 자식 컴포넌트는 모두 리렌더가 일어나버림!

 ⇒ **`치명적인 성능이슈가 될 수 있음`**

### 그럼 라이브러리는 무엇을 쓸까?

recoil과 zustand 중 고민을 함
  | recoil | zustand
-- | -- | --
번들사이즈 | 2.17MB | 187KB
상태관리 방식 | useState와 유사하게 상태 위주로 관리 | 상태와 상태를 변경하는 함수를 따로 작성하여 관리

이후에 상태를 변경하는 action이 많아지면 recoil역시도 custom Hook을 사용해서 관리하게되므로,

번들사이즈(사용자가 받는 js파일 사이즈)도 작고, 상태와 상태변경함수가 분리된 **`zustand를 선택`**!


