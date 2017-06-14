## 디렉터리 구조
- nuttx/arch
  - 아키텍처별 구현이 들어있는 디렉토리
  - 프로세서/mcu로 구성
  - 프로세서에는 arm, avr, x86, z80 등이 있다.
  - mcu에는 각 프로세서를 코어로 사용하는 mcu들이 들어가 있다.
- nuttx/fs
  - NuttX에서 사용하는 file system module
  - FAT, SmartFS, NuttX Flash File System등을 지원
- nuttx/libc
  - NuttX에서 사용하는 c runtime library 구현
  - standard libc-like library
- nuttx/mm
  - NuttX memory management
  - 메모리 할당, 해제
  - 메모리 페이지 관리
  - 공유 메모리
  - MCU의 word크기에 따라 다른 메모리 모델 사용
- nuttx/drivers
  - 다양한 주변장치 driver들 구현
  - serial, uart, led, Ethernet, power management, etc.
- nuttx/configs
  - 보드 별 설정, 링커 스크립트 등이 존재

## 기타
- 아키텍처별로 특정 함수들을 export하면 nuttx 커널에서 export된 함수들을 호출해 사용하는 구조. 이런 함수들은 이름이 up_xxx형태로 되어 있다.
- NuttX커널에서 watchdog, timer, queue등을 구현해서 아키텍처 별 구현 시에 필요한 경우 가져다 사용 할 수 있다.