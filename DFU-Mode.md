## STM32 DfuSe
보드의 Internal Flash에 바이너리를 쓸 때 사용하며, 사용 전에 보드를 조작해 DFU mode로 진입해야 한다.

### STSW-STM32080 설치
Windows에서 동작하는 DfuSe 유틸리티이다. [여기][stm32080]에서 맨 아래에 있는
Get Software 버튼을 눌러 인스톨러를 다운로드할 수 있다.

[stm32080]: http://www.st.com/en/development-tools/stsw-stm32080.html

### Quail Board에서 DFU mode로 진입하기
1. 컴퓨터에 USB를 연결한 뒤 보드의 Boot, Reset 버튼을 모두 누른다. 여기서 LED가 모두 꺼진다.
2. Reset 버튼을 먼저 뗀다.

이 과정을 진행하면 보드가 연결된 컴퓨터에서 해당 보드를 인식하기 시작한다.

### 이미지 플래시 준비
TizenRT의 빌드 결과로 생성된 `tinyara.bin`을 보드로 플래시하려면 먼저 DfuSe가 사용하는
`.dfu` 포맷으로 변환해야 한다.

1. 설치된 Dfu file manager를 실행한다.
2. 첫 번째 라디오 버튼(GENERATE)을 선택한 뒤 OK를 누른다.
3. 오른쪽의 Multi BIN... 버튼을 눌러 이미지 선택창을 연다.
   1. File 항목 오른쪽의 ... 버튼을 눌러 `tinyara.bin` 파일을 선택한다.
   2. 바이너리의 기준 주소는 `0x08000000`이다. Address의 내용을 `08000000`으로 수정한다.
   3. Add to list를 눌러 플래시 목록에 추가한 뒤 OK를 눌러 빠져나온다.
4. Generate를 눌러 `.dfu` 파일을 생성한다.

### 이미지 플래시
`.dfu` 파일을 만들었다면 이 파일을 사용해 이미지를 보드에 플래시할 수 있다.

1. 설치된 DfuSe Demo를 실행한다.
2. DFU mode 진입에 성공한 보드가 연결되어 있다면 Available DFU Devices에 나타난다.
3. Upgrade or Verify Action 안의 Choose...를 클릭하여 앞에서 생성한 `.dfu` 파일을 선택한다.
4. 새로 활성화된 Upgrade 버튼을 누르면 플래시가 시작된다.