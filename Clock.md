- Reference Manual 6.3.2 참고
  - f(VCO clock) = f(PLL clock input) × (PLLN / PLLM)
  - f(PLL general clock output) = f(VCO clock) / PLLP
  - f(USB OTG FS, SDIO, RNG clock output) = f(VCO clock) / PLLQ

- 초기화 과정에서 커널 시작 전 clock을 설정하고 각각에 공급해야한다
  - ahb는 보통 시스클락에 맞추고 apb1, 2는 디바이더 값 따라서 달라진다.
    - usart 1, 6 : apb2 - hclk/2
    - 나머지 : apb1 - hclk/4