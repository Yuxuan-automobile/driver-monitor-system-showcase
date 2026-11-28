# DMS 駕駛監測系統

**Driver Monitoring System · 雙鏡頭駕駛行為分析研究原型**

`Python` · `YOLO` · `MediaPipe` · `OpenCV` · `PyTorch` · `CUDA` · `FFmpeg`

駕駛分心與疲勞可能同時表現在眼部、頭部姿態和手部操作。單一視角容易受遮擋、反光及動作影響。本專題分別觀察駕駛臉部與車輛操作區域，研究如何辨識值得注意的行為、保留無法判讀的狀態，並透過原片複核追查警報。

DMS is a dual-camera research prototype for driver monitoring. It supports live monitoring, recording, and offline review of eye, mouth, head-pose, and hand activity. Reviewers can revisit flagged segments and compare the results of different detector revisions.

**研究用途與安全聲明 / Research and safety notice**

本系統僅供研究、教學與技術展示，尚未完成車規級安全驗證。請勿將它用作正式車輛安全設備、自動駕駛控制或醫療狀態判定工具。

This prototype is intended for research, education, and demonstration. It has not completed automotive-grade safety validation and must not be used as a vehicle safety device, for automated driving control, or to assess medical conditions.

## 系統功能

| 工作模式 | 功能 |
| --- | --- |
| 即時分析 | 雙鏡頭預覽、眼部及頭部姿態監測、手部操作區域觀察、多級警報 |
| 即時錄影／分析 | 監測並儲存兩路影像，支援條件下可保留攝影機音軌 |
| 離線運算 | 雙路校時、套用車輛區域設定、調整分析解析度、播放及標記待複核片段 |

## 系統架構

```mermaid
flowchart LR
    F["臉部鏡頭"] --> A["眼部、嘴部與頭部分析"]
    H["手部鏡頭"] --> B["手部與車輛操作區域分析"]
    A --> C["狀態與多級警報"]
    B --> C
    C --> D["即時工作區與錄影"]
    C --> E["離線報表與原片複核"]
```

[高階架構及分析流程](docs/architecture.md) · [功能與目前限制](docs/features.md)

## 驗證成果

三場錄影中，在可由人工判讀且兩版本共同比較的區間，確認的第 3 級長時間閉眼誤報 **163 → 0**，三個已標記的真實案例均保留。一般持續閉眼誤報 **35 → 1**。這批結果以已複核區間為範圍，全片與新場景的準確率仍待評估。

上述數字是已複核區間的**誤報事件數**。整體誤報率仍未知。

[測試範圍、誤報比較及運算耗時](docs/performance.md)

## 開發進度與展示

- [功能演進](docs/development-history.md)
- [後續研究](docs/roadmap.md)
- [截圖與示範影片](assets/README.md)待素材授權確認後補上。

## 作者與著作權

**專題作者 / Project author** · GitHub [Yuxuan-automobile](https://github.com/Yuxuan-automobile)

研究原型目前用於專題驗證與錄影複核。 [著作權與第三方材料](COPYRIGHT.md)
