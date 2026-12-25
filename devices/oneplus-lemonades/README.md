# OnePlus 9R (`oneplus-lemonades`) — Verified ztOS Bring-Up

## Hardware Status
- **Display & GPU:** `1080x2400 @ 120Hz` AMOLED (`DSI-1`), Adreno 650 Freedreno (`a650_gmu.bin`, `a650_sqe.fw`, `a650_zap.mbn`)
- **Touchscreen:** `synaptics_s3908` patched for 12-byte (`1 + 12`) OnePlus 9R touch report packets (`patches/0001-synaptics-s3908-oneplus-9r-12byte-touch.patch`)
- **Wi-Fi (`wlan0`):** `ath11k_pci` (`QCA6390 hw2.0` firmware)
- **Bluetooth (`hci0`):** `hci_uart_qca` (`qca/htbtfw20.tlv`, `qca/htnv20.bin`) + static public BD_ADDR via `btmgmt`
- **Audio & Speakers:** `SM8250` ALSA UCM2 (`OnePlus 8T.conf`) + PipeWire (`HiFi__Speaker__sink`)
- **USB Networking & SSH:** `172.16.42.1` (`UsbNcm`)
