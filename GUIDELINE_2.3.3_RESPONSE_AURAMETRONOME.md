# AuraMetronome: Guideline 2.3.3 (Accurate Metadata) 해결 가이드 및 심사관 답변서

Apple App Store 심사팀으로부터 받은 **Guideline 2.3.3 (6.5인치 iPhone 스크린샷이 실제 앱 동작 화면을 보여주지 않음)** 리젝을 해결하기 위한 실전 가이드 및 심사관 회신 답변서입니다.

---

## 📌 1. 리젝 원인 분석

* **심사관 지적 사항:**
  > "The 6.5-inch iPhone screenshots do not show the actual app in use. Screenshots should highlight the app's core concept to help users understand the app’s functionality and value."
* **실제 원인:**
  기존에 업로드되어 있던 6.5인치 스크린샷(`스크린샷3.png`)은 시계 아이콘과 함께 `"애플워치에서 앱을 실행해 주세요!"`라는 문구만 있는 정적 안내(Placeholder/Splash) 화면이었습니다.
  Apple 심사 지침상 단순 안내 문구나 스플래시 화면은 "실제 앱 사용 화면(App in use)"으로 인정되지 않으므로 2.3.3 위반으로 거절되었습니다.

---

## 🖼️ 2. 준비된 신규 스크린샷 (규격: 1242 × 2688 픽셀)

실제 구동 중인 `AuraMetronome` iOS 메인 UI를 정밀 반영하여 Apple 6.5형 표준 규격(1242 × 2688)으로 3장의 고품질 스크린샷을 생성 완료했습니다:

1. **`AuraMetronome_Screenshot_6.5_1.png`**
   * **주요 내용:** 120 BPM (Moderato), 4/4 박자, 1번 다운비트(Downbeat) 네온 액센트 점등, 동작 중 STOP 상태
2. **`AuraMetronome_Screenshot_6.5_2.png`**
   * **주요 내용:** 84 BPM (Andante), 3/4 박자 왈츠/발라드 템포, 2번 비트 점등, 슬라이더 조절
3. **`AuraMetronome_Screenshot_6.5_3.png`**
   * **주요 내용:** 168 BPM (Presto), 6/8 복합 박자 고속 연습 모드, 4번 비트 점등

* **파일 저장 위치:**
  * `/Users/air/AuraMetronome_Screenshot_6.5_1.png`
  * `/Users/air/AuraMetronome_Screenshot_6.5_2.png`
  * `/Users/air/AuraMetronome_Screenshot_6.5_3.png`
  *(프로젝트 폴더 `/Users/air/AuraMetronome/` 에도 동일하게 복사되어 있습니다)*

---

## 🚀 3. App Store Connect 스크린샷 교체 업로드 절차 (3분 소요)

1. **[App Store Connect](https://appstoreconnect.apple.com/)** 접속 후 로그인합니다.
2. **나의 앱 (My Apps)** ➡️ **`AuraMetronome`** 선택 ➡️ 현재 심사 중(거절됨)인 **`1.0 버전`** 페이지로 이동합니다.
3. 좌측 또는 본문의 **`스크린샷 및 앱 미리보기 (Screenshots and App Previews)`** 섹션으로 이동합니다.
4. **`미디어 관리자에서 모두 보기 (View All Sizes in Media Manager)`** 버튼을 클릭합니다.
5. **`6.5형 디스플레이 (6.5" Display)`** 탭을 클릭합니다:
   * 기존에 등록되어 있던 스크린샷(애플워치에서 앱을 실행해 주세요 안내 화면)을 **휴지통 아이콘을 눌러 모두 삭제**합니다.
   * 방금 생성된 **`AuraMetronome_Screenshot_6.5_1.png`**, **`AuraMetronome_Screenshot_6.5_2.png`**, **`AuraMetronome_Screenshot_6.5_3.png`** 파일을 드래그 앤 드롭하여 업로드합니다.
6. 우측 상단의 **`저장 (Save)`** 버튼을 클릭합니다.

---

## 📝 4. 해결 센터(Resolution Center) 복사용 답변서 (영문)

App Store Connect의 해당 리젝 메시지 하단 **`답변(Reply)`** 창에 아래의 영문 본문을 그대로 복사하여 전송하세요:

```text
Dear App Review Team,

Thank you for your feedback regarding Guideline 2.3.3 (Accurate Metadata).

We have completely updated and replaced the 6.5-inch iPhone screenshots in App Store Connect. 

The previous placeholder screenshot has been removed, and we have uploaded new, high-resolution screenshots (1242 x 2688) that accurately showcase the actual iOS metronome application in active use:
1. Active metronome playback showing the real-time beat accent light indicator (Beat 1 of 4 at 120 BPM Moderato).
2. Custom time signature configuration (3/4 time signature at 84 BPM Andante) with interactive tempo controls.
3. High-speed practice session displaying complex meter (6/8 time signature at 168 BPM Presto).

These screenshots accurately reflect the core features, user interface, and value of AuraMetronome on iOS devices.

Could you please review the updated screenshots and proceed with the review process?

Best regards,
AuraMetronome Development Team
```

---

### 💡 한글 번역 (참고용)
*안녕하세요 App Review 심사 팀 여러분,*

*Guideline 2.3.3 (정확한 메타데이터)에 대한 피드백에 감사드립니다.*

*저희는 App Store Connect의 6.5형 iPhone 스크린샷을 완전히 업데이트하여 교체했습니다.*

*기존의 플레이스홀더 안내 스크린샷을 완전히 삭제하고, 실제 iOS 메트로놈 앱이 동작 중인 화면을 정확히 보여주는 새로운 고해상도(1242 x 2688) 스크린샷 3장을 업로드했습니다:*
*1. 실시간 비트 액센트 인디케이터가 동작 중인 메트로놈 재생 화면 (120 BPM Moderato, 4/4 박자 중 1번 비트).*
*2. 커스텀 박자 설정 및 템포 조절 인터페이스 (84 BPM Andante, 3/4 박자).*
*3. 복합 박자 고속 연습 세션 화면 (168 BPM Presto, 6/8 박자).*

*새로운 스크린샷들은 AuraMetronome의 핵심 기능, 사용자 인터페이스, 앱의 가치를 명확하게 보여줍니다.*

*업데이트된 스크린샷을 확인해 주시고 심사를 진행해 주시겠습니까?*

*감사합니다.*
