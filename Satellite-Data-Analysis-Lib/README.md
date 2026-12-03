# satprep

위성영상 전처리, 품질 분석, 해상도 향상, 다중시기 합성을 위한 연구용 라이브러리입니다.

## 코드 공개 상태

현재 개발 중이며, 소스 코드와 관련 파일은 허가된 공동연구자만 열람하거나 다운로드할 수 있습니다. 아래에는 폴더와 파일 이름만 표시합니다.

## 프로젝트 파일 구조

```text
Satellite-Data-Analysis-Lib/
├── README.md [공개]
├── docs/
│   └── assets/
│       ├── satprep_grid_quality.gif [비공개]
│       ├── satprep_super_resolution.gif [비공개]
│       └── satprep_temporal_composite.gif [비공개]
├── satprep/
│   ├── cli/
│   │   ├── __init__.py [비공개]
│   │   └── main.py [비공개]
│   ├── export/
│   │   ├── __init__.py [비공개]
│   │   ├── coco.py [비공개]
│   │   ├── geotiff.py [비공개]
│   │   ├── report.py [비공개]
│   │   ├── torchgeo.py [비공개]
│   │   └── yolo.py [비공개]
│   ├── fusion/
│   │   ├── __init__.py [비공개]
│   │   ├── composite.py [비공개]
│   │   ├── registration.py [비공개]
│   │   ├── shadow_fusion.py [비공개]
│   │   └── temporal_stack.py [비공개]
│   ├── grid/
│   │   ├── __init__.py [비공개]
│   │   ├── chip.py [비공개]
│   │   ├── sampler.py [비공개]
│   │   └── tiler.py [비공개]
│   ├── io/
│   │   ├── __init__.py [비공개]
│   │   ├── metadata.py [비공개]
│   │   ├── raster.py [비공개]
│   │   └── stac.py [비공개]
│   ├── quality/
│   │   ├── __init__.py [비공개]
│   │   ├── blur.py [비공개]
│   │   ├── classifier.py [비공개]
│   │   ├── cloud.py [비공개]
│   │   ├── entropy.py [비공개]
│   │   ├── report.py [비공개]
│   │   ├── shadow.py [비공개]
│   │   ├── sharpness.py [비공개]
│   │   ├── utils.py [비공개]
│   │   └── visibility.py [비공개]
│   ├── restoration/
│   │   ├── __init__.py [비공개]
│   │   ├── deblur.py [비공개]
│   │   ├── pansharpen.py [비공개]
│   │   ├── super_resolution.py [비공개]
│   │   └── upscale.py [비공개]
│   └── __init__.py [비공개]
├── tests/
│   ├── __init__.py [비공개]
│   ├── test_fusion.py [비공개]
│   ├── test_quality.py [비공개]
│   ├── test_raster.py [비공개]
│   ├── test_super_resolution.py [비공개]
│   ├── test_tiler.py [비공개]
│   └── test_upscale.py [비공개]
├── .gitignore [비공개]
├── LICENSE [비공개]
└── pyproject.toml [비공개]
```
