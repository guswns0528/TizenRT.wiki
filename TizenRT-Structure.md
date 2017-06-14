## 디렉터리 구조
- TizenRT/os
    - 커널 구현, 드라이버, 아키텍처별 코드
    - 내부는 nuttx의 커널, 드라이버, 아키텍처별 코드 구조와 같음
- TizenRT/build
    - 빌드 결과물, 빌드 config
    - TizenRT/build/configs : nuttx/configs에 대응

## 유의할 것
- nuttx에서 대부분의 커널 기능이 넘어와서 up_xxxx로 된 함수를 아키텍처별로 작성해서 export해야 한다.
- 보드 별 설정이 build 디렉토리 아래로 분리되어있다.
- 포팅 과정에서 TizenRT/os/arch아래 보드 별 HAL구현에 시간이 많이 소모
- nuttx에 다양한 아키텍처 구현이 들어있는 반면 TizenRT에서는 삼성전자에서 사용중인 개발보드와 Artic052에 대한 구현만 존재.
- 삼성의 개발보드는 s5j칩셋. 코드 분석 결과 cortex-r4기반 mcu.
- 이 프로젝트에서는 STM32F427 mcu를 사용.


