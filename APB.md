![MCU](http://pds15.egloos.com/pds/200906/07/90/c0098890_4a2b967986811.jpg)
- AHB/APB bridge : APB1과 APB2가 있고 AHB와 APB버스 2개 간 full sync connection 제공.
- APB의 peripheral frequency를 설정할 수 있다.
- AHB와 APB peripheral의 메모리 주소 매뉴얼 2.3의 표를 참고.
- 디바이스 리셋 후 peripheral을 사용하기 위해 RCC_AHBxENR 또는 RCC_APBxENR register의 clock을 enable해야함.
- RCC_XXX register map : reference manual 7.3.24
Reference Manual 2.1.11 참고