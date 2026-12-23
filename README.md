# DeskDrop · 쿠커툴박스

Portable iPhone ↔ Windows file transfer over your local network. No iTunes, cloud relay, sign-up or iOS app.  
아이폰과 Windows PC 사이에서 사진과 파일을 주고받는 무설치 도구입니다. iTunes, 중계 클라우드, 가입과 iOS 앱이 필요 없습니다.

<!-- RELEASE -->
## 0.10.6 Public Beta · 공개 베타

**[Download for Windows x64 / Windows 다운로드](https://github.com/yotototo333-lgtm/DeskDrop/releases/download/v0.10.6-beta/DeskDrop-v0.10.6-beta.exe)** · [Release notes / 릴리스 노트](https://github.com/yotototo333-lgtm/DeskDrop/releases/tag/v0.10.6-beta)

This beta uses the tested 0.10.6 RC binary. The app still displays RC. The website cookertoolbox.com is not yet live.  
검증한 0.10.6 RC와 동일한 파일로 앱에는 RC로 표시됩니다. cookertoolbox.com은 준비 중입니다.

Windows x64 · DeskDrop-v0.10.6-beta.exe · 18,482,568 bytes

SHA-256

```text
d0ce9fd233c3a47f599d33d6e8a45bf0c8deaa242a1196ccd62611ba510ff211
```
<!-- ENDRELEASE -->

## English

1. Connect both devices to the same trusted router. Ethernet works on the PC. Run the single Windows x64 EXE, select a destination and allow private network access only. The program extracts to a temporary directory and may need Microsoft VC runtime components.
2. Scan the new QR with the iPhone camera, open Safari and approve only your own connection on the PC. Check thumbnails before sending. Keep the tab open during transfer. A brief Wi-Fi interruption can resume within the same session.
3. Photos may supply a JPEG. To keep the original HEIC, export the unmodified original to Files, then select the .HEIC via Files. The PC saves the received file first. Safari 17+ can create a JPG or PNG copy. Memory or format limits may prevent conversion. Check both files before deleting anything. Monthly sorting uses the receipt month for HEIC and its copy.
4. For the reverse direction, add files on the PC, then tap Receive from PC. Touch and hold a JPG or PNG to save to Photos or choose Download file. Large files must fit in browser memory. Stop sharing and close the session after use.

**Security.** The file payload and metadata use authenticated encryption. The initial page and scripts use HTTP and can be modified on an untrusted network. Avoid public Wi-Fi, do not share QR images and choose a non-synced folder for local storage. Files on disk are not encrypted by DeskDrop.

**SmartScreen.** This build is unsigned. Verify the release source and compare the SHA-256 with PowerShell Get-FileHash. If Windows protected your PC appears, use More info → Run anyway only if you trust the file and your device policy permits it. Never override a malware detection.

## 한국어

1. 신뢰할 수 있는 같은 공유기에 연결하세요. PC는 유선도 됩니다. Windows x64 EXE를 실행해 저장 폴더를 고르고 방화벽은 개인 네트워크만 허용하세요. 실행 시 임시 폴더에 압축이 풀리며 Microsoft VC 런타임이 필요할 수 있습니다.
2. 아이폰 카메라로 새 QR을 찍고 Safari로 접속하세요. 직접 요청한 연결만 PC에서 승인하세요. 썸네일을 확인하고 보내기 후 탭을 유지하세요. 잠시 끊겨도 같은 세션에서 이어받기를 시도합니다.
3. 사진 보관함에서 선택하면 JPEG로 전달될 수 있습니다. HEIC를 보존하려면 ‘무수정 원본 내보내기’로 파일 앱에 저장하고 ‘파일 선택’으로 보내세요. PC가 수신본을 저장한 뒤 Safari 17 이상에서 JPG 또는 PNG 사본을 만듭니다. 메모리나 형식 제한으로 실패할 수 있으니 원본 삭제 전에 결과를 확인하세요. HEIC와 사본은 수신 월 기준으로 정리합니다.
4. PC에서 파일을 추가하고 아이폰 ‘PC에서 받기’에서 선택하세요. JPG·PNG는 길게 눌러 사진에 저장하거나 파일로 내려받을 수 있습니다. 큰 파일은 브라우저 메모리 제한을 받을 수 있습니다. 사용 후 공유를 해제하고 연결을 종료하세요.

**보안** 파일 내용과 전송 정보에 인증 암호화를 적용합니다. 첫 화면과 스크립트는 HTTP로 제공되어 신뢰할 수 없는 네트워크에서는 변조될 수 있습니다. 공용 Wi-Fi를 피하고 QR을 공유하지 마세요. PC 저장 파일은 별도 암호화되지 않습니다. 로컬 보관용으로는 동기화하지 않는 폴더를 선택하세요.

**SmartScreen** 서명되지 않은 시험판입니다. 공식 배포 출처와 아래 명령의 SHA-256 결과를 확인하세요. ‘Windows의 PC 보호’가 표시되면 신뢰할 수 있고 기기 정책상 허용되는 경우에만 ‘추가 정보 → 실행’을 선택하세요. 악성 파일 탐지 경고는 무시하지 마세요.

~~~powershell
Get-FileHash .\DeskDrop-v0.10.6-beta.exe -Algorithm SHA256
~~~

## Licenses · 라이선스

DeskDrop is proprietary freeware. Personal and business use is free. Third-party components retain their own licenses.  
DeskDrop 자체 코드는 비공개이며 개인과 업무 용도로 무료로 사용할 수 있습니다. 제3자 구성 요소의 권리는 각각의 라이선스를 따릅니다.

- [Notices · 고지 목록](notices/ABOUT.txt) · Settings → Open source licenses
- [Python, Pillow, qrcode, psutil, tkinterdnd2 and build tools](notices/THIRD_PARTY.txt) · PSF, HPND, BSD, MIT and other terms including the PyInstaller exception
- [TweetNaCl.js, PyNaCl, libsodium, cffi, pycparser](notices/CRYPTO.txt) · public domain, Apache-2.0, ISC, MIT, BSD
- [Tcl](notices/tcl.txt) · [Tk](notices/tk.txt) · [TkDND](notices/TkDND.txt) · [OpenSSL](notices/openssl.txt)

Operator / 운영자  라멘스키 · [GitHub](https://github.com/yotototo333-lgtm) · [Privacy / 개인정보 문의](mailto:animan3355@gmail.com)

