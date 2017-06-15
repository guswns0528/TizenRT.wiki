## GPIO
- upper-half driver : file operation에 해당. 이미 구현되어 있다.
- lower-half driver : upper-half driver에서 사용한다. 구현 필요.
  - set : stm32_gpiowrite 함수를 사용하여 값을 쓴다.
  - get : stm32_gpioread 함수를 사용하여 값을 읽는다.
  - pull : pull up 저항을 사용할지 pull down 저항을 사용할지 선택.
  - setdir : in, out direction을 설정
  - enable : rising edge, falling edge에서 interrupt 발생 여부 선택.
- HAL : lower-half driver에서 사용한다. 구현 필요.

## Serial(UART)
- upper-half driver : file operation에 해당. 이미 구현되어 있다.
- lower-half driver : upper-half driver에서 사용한다. 구현 필요.
  - setup : 장비 속도, parity 2bit stop, 핀을 af 모드 등을 설정한다.
  - shutdown : 핀 모드를 원래대로 돌린다.
  - attach : 장비를 interrupt driven mode로 사용하도록 설정
  - detach : 장비를 interrupt 받지 않도록 설정
  - txready : transmit buffer가 가득찼는지 여부 확인
  - recieve : USART_DR 에서 값을 받아온다.
  - send : USART_DR 에 값을 쓴다.
- HAL : lower-half driver에서 사용한다. 구현 필요.