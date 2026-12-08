# 설치 가이드 (Installation)

ESP32-WROOM-32U 현관 수신기를 Home Assistant에 연결하는 순서입니다.

## 1. 준비물

- ESP32-WROOM-32U DevKitC (Type-C) 보드 + 2.4GHz 외부 안테나
- USB-C **데이터** 케이블 (충전 전용 케이블은 인식이 안 됩니다)
- 컴퓨터 (크롬 브라우저)
- 집 Wi-Fi 이름/비밀번호
- 설치 후 상시 전원용 USB 어댑터

## 2. 안테나 연결

32U 모듈은 내장 안테나가 없습니다. 외부 안테나를 보드의 IPEX 단자에
딸깍 소리가 날 때까지 눌러 끼우세요. 안테나 없이 전원을 넣으면
신호를 거의 잡지 못합니다.

## 3. ESPHome에서 첫 플래싱

1. Home Assistant에서 ESPHome Device Builder 애드온을 엽니다.
2. `esphome/entrance-ble-receiver.yaml` 내용으로 새 기기를 만듭니다.
3. Secrets에 `wifi_ssid`, `wifi_password`, `api_key`, `ota_password`,
   `ap_password`를 넣습니다.
4. 보드를 컴퓨터에 USB로 연결하고 Install → Plug into this computer를
   선택해 펌웨어를 씁니다.
5. 설치가 끝나면 보드가 집 Wi-Fi에 붙고 Home Assistant에 자동으로
   발견됩니다. ESPHome 통합에서 승인하세요.

## 4. 현관 설치

보드를 현관 안쪽에 두고 USB 어댑터로 전원을 연결합니다.
안테나는 현관문 방향을 향하게 하고, 금속 문에서 조금 떨어뜨리세요.
케이스에 넣을 경우 안테나는 케이스 밖으로 빼는 것이 좋습니다.

## 5. Bermuda에 워치/폰 등록

1. Home Assistant 마켓플레이스에서 Bermuda BLE Trilateration을
   설치하고 통합을 추가합니다.
2. 애플워치/아이폰은 신호 주소가 계속 바뀌므로 IRK(Identity Resolving
   Key)로 등록해야 합니다. 맥에서는 Keychain의 BLE 항목에서 IRK를
   한 번만 꺼내 Private BLE Device 통합에 입력합니다.
3. Bermuda 설정에서 기기를 선택하고, 현관 수신기에서의 거리(distance)
   센서가 생기는지 확인합니다.

## 6. 자동화 적용

`examples/door-unlock-automation.yaml`을 가져와 엔티티 ID를 집에 맞게
바꾸세요. 핵심 조건은 두 가지입니다.

- 외출 → 재실로 바뀐 직후일 것
- 현관 수신기에서 워치 거리가 기준(약 3m) 안으로 들어올 것

두 조건이 모두 참일 때만 도어락이 열리고, 1분 안에 문이 열리지 않으면
자동으로 다시 잠그며 알림을 보냅니다.

## 문제 해결

- **보드가 컴퓨터에 안 잡힘** — 케이블이 충전 전용일 가능성이 큽니다.
  데이터 케이블로 바꾸세요.
- **거리가 들쭉날쭉함** — 안테나 방향을 문 쪽으로 돌리고, 수신기를
  금속 물체에서 떨어뜨리세요. Bermuda의 감쇠(ref power) 값을
  실측으로 보정하면 안정됩니다.
- **집에 있는데도 외출로 표시됨** — 재실 판정은 Wi-Fi와 블루투스를
  함께 쓰는 것을 권장합니다. 한쪽만으로 판단하면 오작동이 늡니다.
