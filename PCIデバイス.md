## PCIバスドライバ

![mermaid-diagram-2022-07-28-075705](https://user-images.githubusercontent.com/16733673/181386489-c7404b9b-986d-428a-bf10-d8f17302c1ab.svg)

<details><summary>サンプルコード</summary><div>

```mermaid
graph TD
    host[Host Driver<br/>OS] ---|xHCI| pci(PCI pass driver<br/>PCI Bus)
    pci --> usb[Target Driver<br/>USB Device]
```

</div></details>

### PCI

- Peripheral Component Interconnect
- 部品とマザーボードをつなぐための規格
- 後継はPCIe。PCIと互換性あり。

## USBドライバ

大まかに2つの種類がある

| 種類 | 説明 |
| --- | --- |
| ターゲットドライバ | 個々のUSB機器に搭載する |
| ホストドライバ | USBを使用するコンピュータ（USBホスト）に搭載する。OSの一部 |

### ホストドライバ

<img width="349" alt="Screen Shot 2022-07-20 at 8 40 07" src="https://user-images.githubusercontent.com/16733673/179866036-3ee4f7e7-c10c-45b7-ab79-1d7f07b43f65.png">

| 種類 | 説明 |
| --- | --- |
| クラスドライバ | USBターゲットの種類ごとに用意するクラスドライバ |
| USBバスドライバ | ホストコントローラドライバのAPIを利用し、USB規格のAPIを提供する |
| ホストコントローラドライバ | ホストコントローラを制御する |

### ホストコントローラドライバ

PC向けの規格

| 名称 | 説明 |
| --- | --- |
| OHCI | USB1.1 |
| UHCI | USB1.1 |
| EHCI | USB2.0 |
| xHCI | USB3.0 |

### xHCI

- eXtended Host Controller Interface
- USB3.x用のホストコントローラの規格
- xHCIに準拠したホストコントローラをxHCと呼ぶ

### クラスドライバ

- USBターゲットのクラスごとにつくる
  - HID(Human Interface Device)クラス: キーボードやマウス
  - オーディオクラス: オーディオ機器
  - マスストレージクラス: 記憶装置
