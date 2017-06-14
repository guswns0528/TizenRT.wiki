### armv7-m
#### architecture
- 프로세서 코어 모듈
- mpu, 캐시, interrupt vector 설정, 전원 인가 후 첫 실행되는 모듈
- 부팅 후 캐시, mpu 등의 설정이 끝나면 RW data를 램에 적재
- 기본 설정 후 커널에 제어 넘겨줌

#### implementation
- Interrupt Vector Table을 구성하여 내부 exception과 외부 Interrupt발생시 호출할 Interrupt Service Routine을 연결한다.
- Reset Handler에서 Core의 기본 설정을 하고 kernel 모듈에 제어를 넘겨주도록 작성한다.
- Task 생성 요청시 인자로 넘어온 TCB에 스택 포인터, 프로그램 카운터를 설정해서 넘겨준다.

### stm32
#### architecture
- mcu internal peripheral 초기화 담당
  - gpio, internal irq, etc.
- mikroequail 모듈에서 사용할 gpio제어, uart제어 등을 할 함수를 제공
- stm32_gpio.c, stm32_serial.c, stm32_irq.c
#### implementation
- GPIO read/write함수를 외부에 제공한다. read/write영역에는 GPIO 핀들에 할당된 영역인 0x4002000-0x40022BFF에 데이터 시트에 제공된 대로 값을 읽고 써 처리한다.
- GPIO 설정하는 함수를 외부에 제공한다. GPIO설정은 GPIOx_AFR 레지스터를 통해서 한다.

### mikroquail
#### architecture
- 보드에 붙어 있는 주변장치들 초기화
- stm32모듈에서 제공하는 함수들을 이용해서 보드에 달려 있는 외부 장치를 mcu에 등록한다.
- 어느 gpio핀에 무엇이 연결되어 있는지, 어떤 인터럽트를 사용하는지 등을 설정한다.
- 이번 프로젝트에서는 보드에 달린 led, uart를 설정 후 사용하는 코드 들이 구현 된다.

#### implementation
- stm32모듈에서 제공하는 gpio 설정 함수를 통해 gpio초기화를 수행한다.
- stm32모듈에서 제공하는 gpio read/write함수를 통해 led와 연결된 핀에 전원을 인가해서 led를 제어한다.
- stm32 모듈에서 제공하는 serial통신 관련 함수를 사용해서 보드에 연결한 UART장치를 등록 및 pc와 송수신을 한다.