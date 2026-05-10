# 70mai A810 블랙박스 자동 백업 딥리서치

> 작성일: 2026-05-11  
> 참고: "샤오미 A810"은 실제로 **70mai A810** (샤오미 생태계 브랜드, 별개 법인)

---

## 1. 하드웨어/소프트웨어 스펙

### 확인된 하드웨어 스펙

| 항목 | 내용 |
|---|---|
| **CPU** | Novatek NT98529BG (듀얼 Cortex-A9, 1GHz) |
| **이미지 센서** | Sony STARVIS 2 IMX678 (1/1.8") |
| **WiFi 칩** | Realtek RTL8723DS (2.4GHz 전용, 1T1R, 최대 150Mbps) |
| **WiFi 표준** | 802.11n, 2.4GHz 단일 대역 (5GHz 없음) |
| **연결 포트** | USB Type-C |
| **SD카드** | microSD, U3 이상, 최대 256GB, FAT32/exFAT |
| **내장 배터리** | 500mAh (커패시터 아님) |
| **OS** | Linux (BusyBox 기반, 임베디드) |

- **5GHz 미지원**: 실효 전송 속도 약 10~30Mbps (반이중 환경)
- **USB OTG 외부 스토리지**: 공식 미지원. USB-C는 전원 입력 및 MTP 모드 전용
- 참조: [DashCamTalk A810 스펙 스레드](https://dashcamtalk.com/forum/threads/new-70mai-a810-starvis-2-imx678-4k-hdr-60-fps-novatek-nt98529bg-150-pov.48657/)

### OS 및 파일시스템

- **OS**: Linux (BusyBox 기반), 루트 파일시스템은 **읽기 전용 SquashFS**로 마운트
- 재부팅 시 런타임 변경사항 초기화됨
- **SD카드 마운트 경로**: `/mnt/mmc/`

| 경로 | 내용 |
|---|---|
| `/mnt/mmc/Normal/` | 일반 주행 영상 |
| `/mnt/mmc/Parking/` | 주차 감시 영상 |
| `/mnt/mmc/TimeLapse/` | 타임랩스 영상 |

### SSH/Telnet 접근 (스톡 펌웨어)

- 70mai는 공식적으로 Telnet 및 HTTP 파일 접근을 차단한다고 발표
- 구형 모델(A500S, M300, Pro 등)에서는 포트 23(Telnet), 21(FTP), 80(HTTP)이 열려있음 확인됨
- **A810 스톡 펌웨어에서 열려있다는 커뮤니티 확인 보고는 불명확** → 커스텀 펌웨어 권장
- 루트 유저명: `root`, 패스워드: 없음(빈 패스워드)

---

## 2. 공식 앱/프로토콜 분석

### 네트워크 아키텍처

기본 동작: **WiFi AP 모드** (블랙박스가 핫스팟, 스마트폰이 클라이언트)

| 항목 | 값 |
|---|---|
| 기기 IP | `192.168.0.1` (일부 모델 `192.72.1.1`) |
| 기본 WiFi 비번 | `12345678` |

### 열린 포트 (유사 모델 기준)

| 포트 | 서비스 | 인증 |
|---|---|---|
| **21** | FTP (BusyBox ftpd) | root / 패스워드 없음 |
| **23** | Telnet (BusyBox telnetd) | root / 패스워드 없음 |
| **80** | HTTP (thttpd 2.29) | 서명키(signkey) 필요 |
| **554** | RTSP 라이브 스트림 | 없음 (무인증) |

### HTTP CGI API

**인증 방식:**
1. 초기 페어링: `md5(userId + "73VpsAfdety8FDd0")` → `/cgi-bin/BindByBanya.cgi` 호출 → 기기 버튼 확인 → 32자 16진수 토큰 발급
2. 이후 요청: `signkey = md5(requestUrl + token)`

**주요 엔드포인트:**

| 엔드포인트 | 기능 |
|---|---|
| `GET /cgi-bin/BindByBanya.cgi` | 초기 페어링 |
| `GET /cgi-bin/UserconfirmByBanya.cgi` | 버튼 확인 폴링 |
| `GET /cgi-bin/getfilelist.cgi` | 파일 목록 조회 (JSON) |
| `GET /cgi-bin/getdeviceattr.cgi` | 기기 정보 |
| `GET /cgi-bin/getAllMenu.cgi` | 전체 설정 |
| `GET /cgi-bin/getsdstate.cgi` | SD카드 상태 |
| `GET /cgi-bin/delete.cgi` | 파일 삭제 |
| `GET /cgi-bin/record.cgi?-cmd=start` | 녹화 제어 |

**파일 직접 다운로드:**
```
http://192.168.0.1/SD/Normal/파일명.mp4
```

**RTSP 스트림 (무인증):**
```
rtsp://192.168.0.1:554/livestream/12
```

### 역공학 분석 레퍼런스

- [Alu Blog: 70mai 앱 역공학](https://alu.dog/posts/reverse-engineering-the-70mai-android-app/) — signkey 알고리즘, 페어링 플로우 완전 분석
- [GitHub geo-chen/70mai](https://github.com/geo-chen/70mai) — CVE 취약점 연구

---

## 3. 커뮤니티 해킹/자동화 프로젝트

### 핵심 GitHub 프로젝트

| 프로젝트 | 모델 | 설명 |
|---|---|---|
| [XuZhen86/70MaiM300Toolbox](https://github.com/XuZhen86/70MaiM300Toolbox) | M300 | Python CLI, 공식 앱 없이 전체 기능 구현. 파일 다운로드/삭제, Docker 지원 |
| [drizzo0/70mai](https://github.com/drizzo0/70mai) | A500S | FTP 기반 영상 자동 다운로드 Python 스크립트 |
| [350d/70Mai_A800S_Firmware](https://github.com/350d/70Mai_A800S_Firmware) | A800S | 커스텀 펌웨어. `config.txt`로 WiFi 모드 전환, `autorun_*.sh` 자동 실행 |
| [lewisbennett/mi-dash-cam-configurator-net](https://github.com/lewisbennett/mi-dash-cam-configurator-net) | 다수 | .NET 기반 70mai 설정 앱 |

### A810S 커스텀 펌웨어 (A810과 동일 칩)

- [DashCamTalk A810S Custom Firmware 스레드](https://dashcamtalk.com/forum/threads/a810s-custom-firmware.61223/)
- A810S와 A810 모두 NT98529BG 칩 사용 → 적용 가능성 높음
- 설치: `FW98529A.bin`을 SD카드 루트에 복사 후 전원 ON

**활성화되는 기능:**
- Telnet: `root` / 패스워드 없음
- FTP 모드 1: SD카드 접근
- FTP 모드 2: 전체 파일시스템 접근
- Web Admin UI: `http://<dashcam-ip>` 브라우저 접근
- `apkmntshell.sh`: 부팅 시 자동 실행 스크립트 지원
- WiFi STA 모드: `config.txt`로 설정

---

## 4. 자동화 구현 방법

### 방법 1: STA 모드 + NAS FTP 폴링 (추천)

**전제 조건:** 커스텀 펌웨어 설치 + Synology NAS 또는 항상 켜져있는 PC

**Step 1: 커스텀 펌웨어 설치**
```
SD카드 루트에 FW98529A.bin 복사 → 블랙박스 삽입 → 전원 ON → 자동 플래싱
```

**Step 2: SD카드 루트에 config.txt 생성**
```ini
wifi_mode=STA
wifi_sta_ssid=집_공유기_SSID
wifi_sta_pass=집_공유기_비번
wifi_sta_time_sync=1
ftpd=1
telnet=0
```

**Step 3: 공유기에서 MAC 주소 기반 고정 IP 설정**
- 예: `192.168.1.200`

**Step 4: Synology NAS Task Scheduler 스크립트 (5분마다 실행)**
```bash
#!/bin/bash
DASHCAM_IP="192.168.1.200"
DEST="/volume1/dashcam"
LOG="/volume1/dashcam/sync.log"

if ping -c 2 -W 3 "$DASHCAM_IP" > /dev/null 2>&1; then
    echo "[$(date)] 블랙박스 감지됨, 동기화 시작" >> "$LOG"
    lftp -u root, "ftp://$DASHCAM_IP" -e "
        set net:timeout 30;
        mirror --only-newer --no-perms /mnt/mmc/Normal $DEST/Normal;
        mirror --only-newer --no-perms /mnt/mmc/Parking $DEST/Parking;
        quit
    " >> "$LOG" 2>&1
    echo "[$(date)] 동기화 완료" >> "$LOG"
else
    echo "[$(date)] 블랙박스 미감지" >> "$LOG"
fi
```

**동작 흐름:**
```
차 귀가
  → 블랙박스가 집 WiFi에 자동 접속
    → NAS가 5분마다 핑 체크
      → 응답 오면 FTP로 영상 자동 다운로드
        → 완료 (선택: 기기 파일 삭제)
```

> **주의:** STA 모드 전환 시 공식 앱(AP 모드 필요)과 동시 사용 불가

---

### 방법 2: Android Tasker + FTP (커스텀 펌웨어 있을 때)

1. Profile: WiFi SSID = `70mai_A810` (또는 사용자 설정 SSID) 연결 시
2. Task: FTP 클라이언트 앱 또는 Shell 명령으로 다운로드 스크립트 실행
3. 로컬 저장 또는 NAS/클라우드 업로드

---

### 방법 3: iOS Shortcuts (부분 자동화)

- 자동화 → WiFi 연결 시 트리거
- **제약:** iOS는 자동화 실행 전 사용자 확인 팝업 필요 (완전 자동화 불가)
- 우회: [Wi-Fi Triggers + Autocuts 앱](https://adamtow.github.io/wifi-triggers/) 조합 사용

---

### 방법 4: 스톡 펌웨어 + HTTP API (커스텀 펌웨어 없이)

Wireshark로 공식 앱 패킷 캡처 → token 추출 → Python 스크립트로 직접 API 호출

```python
import hashlib, requests, time

DASHCAM_IP = "192.168.0.1"
TOKEN = "여기에_추출한_32자_토큰"

def signkey(url, token):
    return hashlib.md5((url + token).encode()).hexdigest()

ts = int(time.time())
url = f"/cgi-bin/getfilelist.cgi?-type=0&-timestamp={ts}"
sk = signkey(url, TOKEN)
resp = requests.get(f"http://{DASHCAM_IP}{url}&-signkey={sk}")
print(resp.json())
```

---

## 5. 방법 비교

| 방법 | 난이도 | 커스텀 펌웨어 | NAS/PC 필요 | 완전 자동화 |
|---|---|---|---|---|
| STA 모드 + NAS FTP 폴링 | 중 | 필요 | 필요 | O |
| Android Tasker + FTP | 하 | 권장 | 불필요 | O |
| iOS Shortcuts | 중 | 권장 | 불필요 | △ |
| Python + cron (PC) | 중 | 필요 | 필요 | O |
| 스톡 펌웨어 + HTTP API | 중상 | 불필요 | 불필요 | O |

---

## 6. 주의사항

1. **A810 vs A810S**: A810S는 슈퍼커패시터 버전. 커스텀 펌웨어는 A810S 기준이나 동일 NT98529BG 칩으로 A810 적용 가능성 높음 (커뮤니티 확인 후 적용 권장)
2. **WiFi 전송 속도**: 2.4GHz 실효 속도 낮음. 4K 영상 1분 ≈ 15~30초 소요. 하루치(1시간) ≈ 15~30분
3. **STA 모드 시 앱 사용 불가**: WiFi 클라이언트 모드 전환 시 스마트폰 공식 앱(AP 직결 방식) 사용 불가
4. **커스텀 펌웨어**: 보증 무효화 가능. 70mai 공식 미지원
5. **첫 번째 확인 단계**: `nmap 192.168.0.1`로 스톡 펌웨어에서 포트가 열려있는지 먼저 스캔

---

## 7. 참고 링크

| 항목 | 링크 |
|---|---|
| A810S 커스텀 펌웨어 | https://dashcamtalk.com/forum/threads/a810s-custom-firmware.61223/ |
| A800S 커스텀 펌웨어 GitHub | https://github.com/350d/70Mai_A800S_Firmware |
| 70mai 앱 역공학 분석 | https://alu.dog/posts/reverse-engineering-the-70mai-android-app/ |
| geo-chen/70mai (CVE 연구) | https://github.com/geo-chen/70mai |
| M300 Python CLI 툴박스 | https://github.com/XuZhen86/70MaiM300Toolbox |
| A500S FTP 다운로더 | https://github.com/drizzo0/70mai |
| DashCamTalk A810 스펙 스레드 | https://dashcamtalk.com/forum/threads/new-70mai-a810-starvis-2-imx678-4k-hdr-60-fps-novatek-nt98529bg-150-pov.48657/ |
| A500S 해킹 스레드 | https://dashcamtalk.com/forum/threads/a500s-preliminary-hacking.46763/ |
| 70mai Pro RTSP 스레드 | https://dashcamtalk.com/forum/threads/70mai-pro-rtsp-stream-photo-capture.37637/ |
| 70mai M300 API 스레드 | https://dashcamtalk.com/forum/threads/70mai-m300-api.46952/ |
| Wi-Fi Triggers (iOS) | https://adamtow.github.io/wifi-triggers/ |
| lewisbennett/mi-dash-cam-configurator-net | https://github.com/lewisbennett/mi-dash-cam-configurator-net |
