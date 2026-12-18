# AMD EDF에서 KV260 IMX219 사용하기

KV260의 J9에 연결한 IMX219 카메라용 설정입니다.

이 설정을 AMD EDF에 적용하는 방법은 [MainForm/meta-kv260-mipi-camera](https://github.com/MainForm/meta-kv260-mipi-camera) 저장소를 참고하세요.

## 디바이스 트리

`kv260-pl-firmware`에서 자동 생성한 `pl.dtso` 뒤에
[`imx219-user.dtsi`](device-tree/imx219-user.dtsi)를 포함해 오버레이를 빌드합니다.
`imx219_with_vcu_dpu.xsa`로 EDF 레이어의 SDT와 `pl.dtso`를 다시 생성하고
같은 설계의 `imx219_with_vcu_dpu.bit.bin`을 함께 배포하세요. 이전 VCU 전용
오버레이에는 이 DTSI가 참조하는 `dpuczdx8g_0` 레이블이 없습니다.

DPUCZDX8G 4.1 단일 코어(B3136)의 주소 영역(`0xa1000000`, 16 MiB)과
인터럽트(SPI 110, 레벨 High)는 생성된 노드를 사용합니다. AXI 제어와 데이터는
`m_axi_dpu_aclk`(200 MHz)를 공유하고 `dpu_2x_clk`는 400 MHz입니다.
DPU를 사용하려면 EDF에 해당 하드웨어와 호환되는 드라이버와 추론 런타임도 필요합니다.

SDT 2026.1이 생성한 VCU의 일부 기본값을 H.264 1920×1080, 8비트 4:2:0으로
수정하고 디코더 활성화 속성을 제거합니다. 30 fps 설정과 AL5E 인코더
(`0xa0100000`), SPI 109, 리셋 GPIO 83(EMIO 5), PLL 기준 클록(약 50 MHz)은
생성된 값을 유지합니다. 기존 카메라 연결과 캡처 DMA 설정도 유지합니다.

## 초기화 및 캡처

보드에 PL과 오버레이를 적용하고 카메라 스트리밍을 중지합니다.
보드에서 `media-ctl`, `v4l2-ctl`, `timeout`을 사용할 수 있는지 확인한 뒤
`edf/` 디렉터리에서 실행합니다.

```sh
# 기본 모드(640×480)로 캡처를 확인하고 프레임은 버립니다.
sh scripts/imx219-init.sh

# 1080p30 모드로 한 프레임을 새 파일에 저장합니다.
sh scripts/imx219-init.sh 1080p30 frame.nv12
```

첫 번째 인자로 `640`, `1080`(`1080p30`과 동일), `1080p30`, `1080p15`를 지원합니다.
두 번째 인자에 지정한 파일이 이미 있으면 스크립트가 중단됩니다.
