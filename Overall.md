## `armv7-m`
### architecture
- 프로세서 코어 모듈
- MPU, 캐시, Interrupt Vector를 설정하는, 전원이 연결되면 처음으로 실행되는 모듈
- 부팅 후 캐시, MPU 등의 설정이 끝나면 RW data를 램에 적재
- 기본 설정 후 커널에 제어 넘겨줌

### implementation
- Interrupt Vector Table을 구성하여 내부 Exception과 외부 Interrupt가 발생하면 호출할 Interrupt Service Routine을 연결한다.
- Reset Handler에서 Core의 기본 설정을 하고 kernel 모듈에 제어를 넘겨주도록 작성한다.
- Task 생성 요청시 인자로 넘어온 TCB에 스택 포인터, 프로그램 카운터를 설정해서 넘겨준다.

## `stm32`
### architecture
- MCU Internal Peripheral 초기화 담당
  - GPIO, Internal IRQ, etc.
- `mikroequail` 모듈에서 사용하게 될 GPIO 제어, UART 제어 등을 수행하는 함수를 제공
- `stm32_gpio.c`, `stm32_serial.c`, `stm32_irq.c`

### implementation
- GPIO read/write 함수를 외부에 제공한다. read/write 영역에는 GPIO 핀들에 할당된 영역인 0x4002000-0x40022BFF에 데이터 시트에 제공된 대로 값을 읽고 써서 처리한다.
- GPIO를 설정하는 함수를 외부에 제공한다. GPIO 설정은 `GPIOx_AFR` 레지스터를 통해서 한다.

## `mikroequail`
### architecture
- 보드에 붙어 있는 주변장치들을 초기화
- `stm32` 모듈에서 제공하는 함수들을 이용해서 보드에 달려 있는 외부 장치를 MCU에 등록한다.
- 어느 GPIO 핀에 무엇이 연결되어 있는지, 어떤 인터럽트를 사용하는지 등을 설정한다.
- 이번 프로젝트에서는 보드에 달린 LED, UART를 설정 후 사용하는 코드 들이 구현된다.

### implementation
- `stm32` 모듈에서 제공하는 GPIO 설정 함수를 통해 GPIO 초기화를 수행한다.
- `stm32` 모듈에서 제공하는 GPIO read/write 함수를 통해 LED와 연결된 핀에 전원을 연결해서 LED를 제어한다.
- `stm32` 모듈에서 제공하는 시리얼 통신 관련 함수를 사용해서 보드에 연결한 UART 장치를 등록하고 PC와 송수신을 한다.