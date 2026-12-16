# AMD EDF에서 KV260 IMX219 사용하기

KV260의 J9에 연결한 IMX219 카메라용 설정입니다.

이 설정을 AMD EDF에 적용하는 방법은 [MainForm/meta-kv260-mipi-camera](https://github.com/MainForm/meta-kv260-mipi-camera) 저장소를 참고하세요.

## 디바이스 트리

`kv260-pl-firmware`에서 자동 생성한 `pl.dtso` 뒤에
[`imx219-user.dtsi`](device-tree/imx219-user.dtsi)를 포함해 오버레이를 빌드합니다.
생성된 PL 연결과 리셋 GPIO, 클록, 캡처 DMA 설정은 유지합니다.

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
