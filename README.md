# KV260 Arducam IMX219

AMD Kria KV260의 J9 커넥터에 연결한 Arducam IMX219에서 영상을 받아 DDR에 저장하는 Vivado 프로젝트입니다. FPGA에서 Bayer RAW10 데이터를 NV12로 변환하고, AMD EDF Linux에서 V4L2로 프레임을 캡처합니다.

하드웨어를 빌드하려면 [Vivado 프로젝트 복원](#vivado-프로젝트-복원)부터 시작하세요. 이미 비트스트림을 준비했다면 [AMD EDF 적용 및 캡처](#amd-edf-적용-및-캡처)로 이동하세요.

## 영상 처리 경로

```text
Arducam IMX219 (J9)
    │ MIPI CSI-2 · 2 lanes · RAW10
    ▼
MIPI CSI-2 RX
    ▼
AXI4-Stream Subset Converter  ──  RAW10 → RAW8
    ▼
Demosaic                     ──  Bayer → RGB
    ▼
Gamma LUT                    ──  감마 보정
    ▼
Video Processing SS (CSC)    ──  RGB → YUV 4:4:4
    ▼
Video Processing SS (Scaler) ──  YUV 4:4:4 → YUV 4:2:0
    ▼
Video Frame Buffer Write     ──  NV12 → DDR
```

[블록 디자인](src/bd/design_1.tcl)은 최대 1920×1080으로 구성되어 있습니다. Demosaic 입력에는 RAW10의 상위 8비트(`tdata[9:2]`)를 사용합니다. 따라서 Linux에서 캡처한 NV12 파일에는 센서의 하위 2비트가 남아 있지 않습니다.

## Vivado 프로젝트 복원

### 1. 개발 환경 준비

| 항목 | 프로젝트 설정 |
| --- | --- |
| Vivado | 2026.1 기준으로 블록 디자인 Tcl 생성 |
| 대상 디바이스 | `xck26-sfvc784-2LV-c` |
| 보드 정의 | KV260 SOM 2.0, KV260 Carrier 1.3 |
| 최상위 모듈 | `design_1_wrapper` |

Vivado에서 [프로젝트 설정](project_info.tcl)에 지정된 보드 정의를 사용할 수 있는지 확인하세요.

### 2. 소스와 서브모듈 받기

```sh
git clone --recurse-submodules https://github.com/MainForm/kv260_arducam_imx219_hw.git
cd kv260_arducam_imx219_hw
```

이미 저장소를 받았는데 `scripts/`가 비어 있다면 저장소 루트에서 `git submodule update --init --recursive`를 실행하세요. 이 디렉터리에는 프로젝트 복원에 사용하는 [Digilent Vivado Scripts](https://github.com/MainForm/digilent-vivado-scripts)가 들어 있습니다.

### 3. 프로젝트 생성 및 비트스트림 빌드

Linux 빌드 PC에서 Vivado 환경을 설정한 뒤 저장소 루트에서 아래 명령을 실행하세요. 터미널에서 `vivado` 명령을 찾을 수 없다면 Vivado 설치 디렉터리의 `settings64.sh`를 `source`로 불러오세요.

```bash
vivado -mode batch -source scripts/checkout.tcl \
    -tclargs -x "$PWD/proj/kv260_arducam_hw.xpr" -b
```

`-b` 옵션을 사용하면 프로젝트를 생성한 뒤 합성, 구현, 비트스트림 생성까지 진행합니다. 프로젝트만 복원하려면 마지막의 `-b`를 생략하세요. 생성된 `proj/kv260_arducam_hw.xpr`을 Vivado에서 열면 설계를 확인하고 **Generate Bitstream**으로 빌드할 수 있습니다.

### 4. 비트스트림을 포함한 XSA 내보내기

비트스트림 생성이 완료되면 같은 Linux 터미널에서 저장소 루트를 기준으로 다음 명령을 실행하세요. Vivado GUI에 프로젝트가 열려 있다면 먼저 닫으세요.

```bash
vivado -mode batch -source scripts/export_xsa.tcl \
    -tclargs -x "$PWD/proj/kv260_arducam_hw.xpr"
```

기본 출력 파일은 `hw_handoff/design_1_wrapper.xsa`입니다. 같은 이름의 파일이 있으면 덮어씁니다.

## AMD EDF 적용 및 캡처

AMD EDF에 하드웨어와 디바이스 트리를 적용하는 절차는 [MainForm/meta-kv260-mipi-camera](https://github.com/MainForm/meta-kv260-mipi-camera)를 참고하세요. 이 저장소의 [사용자 디바이스 트리](edf/device-tree/imx219-user.dtsi)는 자동 생성된 `pl.dtso` 뒤에 포함하도록 작성했습니다.

보드에 PL과 오버레이를 적용한 다음 카메라 스트리밍을 중지하세요. 보드에 복사한 `edf/` 디렉터리에서 다음 명령을 실행하면 처음 5프레임을 건너뛰고 한 프레임을 저장합니다.

```sh
sh scripts/imx219-init.sh 1080p30 frame.nv12
```

| [초기화 스크립트](edf/scripts/imx219-init.sh) 인자 | 해상도 | 설정 |
| --- | --- | --- |
| `640` | 640×480 | 인자 생략 시 기본값 |
| `1080`, `1080p30` | 1920×1080 | 30 fps 목표 |
| `1080p15` | 1920×1080 | 15 fps 목표 |

스크립트는 IMX219와 캡처 장치가 함께 연결된 미디어 그래프를 찾아 설정합니다. 출력 파일을 생략하면 캡처 후 프레임을 버립니다. 필요한 Linux 도구와 실행 예제는 [EDF 안내서](edf/README.md)를 참고하세요.

## 저장소 구성

| 경로 | 용도 |
| --- | --- |
| [repo/local/dpu/](repo/local/dpu/) | AMD(Xilinx) Vitis AI 3.0용 DPUCZDX8G v4.1 IP 저장소 ([공식 배포 안내](https://github.com/Xilinx/Vitis-AI/blob/v3.0/dpu/README.md), [원본 배포 파일](https://www.xilinx.com/bin/public/openDownload?filename=DPUCZDX8G_ip_repo_VAI_v3.0.tar.gz)) |
| [src/bd/design_1.tcl](src/bd/design_1.tcl) | IP 설정과 블록 간 연결 복원 |
| [src/constraints/design_1_pin.xdc](src/constraints/design_1_pin.xdc) | 카메라 활성화 및 팬 제어 핀 제약 |
| [project_info.tcl](project_info.tcl) | 디바이스, 보드, 프로젝트 속성 설정 |
| [post_build.tcl](post_build.tcl) | 빌드 후 처리용 스크립트. 기본 상태에서는 추가 작업 없음 |
| `scripts/` | Vivado 프로젝트 복원 및 XSA 내보내기용 서브모듈 |
| `proj/` | 로컬에서 생성한 Vivado 프로젝트와 빌드 결과 |
| `hw_handoff/` | 내보낸 XSA 파일 |
| [edf/](edf/README.md) | AMD EDF용 디바이스 트리와 보드에서 실행할 셸 스크립트 |
