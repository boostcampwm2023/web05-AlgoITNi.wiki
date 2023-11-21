# 문제 상황

로컬에 있는 파일을 업로드 해야 하는 상황

파일을 읽어서 텍스트를 추출한 뒤 state 변경 등의 방법을 이용해 현재 에디터에 적용해야 한다

단, `input[type="file"]`은 사용하고 싶지 않다.. (못생겼다)

## FileReader

[[FileReader - Web API | MDN]](https://developer.mozilla.org/ko/docs/Web/API/FileReader)

`FileReader` 객체는 웹 애플리케이션이 비동기적으로 데이터를 읽기 위하여 읽을 파일을 가리키는`File` 혹은 `Blob` 객체를 이용해 파일의 내용을(혹은 raw data버퍼로) 읽고 사용자의 컴퓨터에 저장하는 것을 가능하게 해준다.

이때, `File` 객체는 아래와 같은 방법을 통해 얻을 수 있다.

1. input 태그를 이용해 사용자가 선택한 파일들의 결과로 반환된 `FileList` 객체
2. 드래그 앤 드랍으로 반환된 `DataTransfer`객체
3. `HTMLCanvasElement`의 `mozGetAsFile()` API로 부터 얻을 수 있다.

`FileReader`에서 사용할 수 있는 이벤트 핸들러는 크게 아래와 같다.

1. `FileReader.onabort` → 읽기 동작이 중단될 때 발생
2. `FileReader.onerror` → 읽기 동작에 에러가 생길 때마다 발생
3. `FileReader.onload` → 읽기 동작이 성공적으로 완료 되었을 때마다 발생

### 해결 방향

1. `FileReader`를 이용해 파일을 읽을 수 있도록 한다
2. `FileReader`에서 사용할 File 객체는 input을 이용해 선택할 수 있도록 한다
3. input이 DOM에 남는것을 원하지 않기 때문에 동적으로 추가하고 제거한다

## 코드

```tsx
const handleUploadLocalCodeFile = () => {
  const input = document.createElement('input');

  input.type = 'file';
  input.onchange = (e) => {
    const file = (e.target as HTMLInputElement).files?.[0];
    if (file) {
      const reader = new FileReader();
      reader.onload = (e) => {
        setPlainCode((e.target?.result as string) || '');
        input.remove();
      };

      reader.readAsText(file);
    }
  };

  input.click();
};
```

1. `<input>`을 생성한다
2. input의 타입을 `file`로 설정해 파일을 올릴 수 있도록 한다
3. 파일이 올라갈 때 실행될 `onchange` 핸들러를 설정한다
4. reader에 파일 읽기를 성공했을 때 실행할 함수를 설정한다
5. 파일 읽기가 성공적이라면 `plainCode`의 상태를 변경하고 임시로 생성한 input 엘리먼트를 제거할 수 있도록 한다.