# 《플러터 엔지니어링》 16.2~16.3절 읽기 및 앱 테스트 적용 보고서

* **대상 프로젝트:** 실시간 팩트 큐레이터 서비스 (Fact-Curator Engine)
* **검증 대상:** 전역 팩트 모드(F1) 아첨 억제 프롬프트 조립, 응답 후처리 필터링 및 Zero-Cost 딥링크 생성(F2)

---

## 1. 책에서 확인 (《플러터 엔지니어링》 16.2 ~ 16.3절)

### 1.1 테스트 범위 비교 (16.2절)

| 구분 | 검증 대상 및 범위 | 특징 |
| :--- | :--- | :--- |
| **단위 테스트 (Unit Test)** | 단일 함수, 메서드, 순수 로직 클래스의 입출력 | UI 렌더링 없이 메모리상에서 실행되어 속도가 가장 빠름 |
| **위젯 테스트 (Widget Test)** | 개별 위젯·화면의 렌더링 결과 및 사용자 이벤트(탭, 입력 등) 반응 | 가상 테스트 환경(`WidgetTester`)에서 UI 상태 변화 검증 |
| **통합 테스트 (Integration Test)** | 실제 기기 또는 에뮬레이터에서의 전체 앱 흐름 및 외부 API 연동 | 실제 실행 환경과 가장 유사하나 실행 비용과 시간이 큼 |

### 1.2 AAA 테스트 패턴 (16.3.1절)

* **Arrange (준비):** 테스트가 실행되기 위한 초기 상태, 입력 데이터, 전제 조건을 설정합니다.
* **Act (실행):** 검증하고자 하는 핵심 동작(함수 호출 또는 사용자 UI 조작)을 수행합니다.
* **Assert (검증/단언):** 실행 후 도출된 실제 결과와 PRD 기준의 기대 결과를 비교(`expect`)해 통과 여부를 판정합니다.

---

## 2. 내 앱의 사례 (자동 단위 테스트 적용)

### 2.1 PRD 관련 문장 발췌

> * **3. MVP 제외 기능:** "감성적/주관적 대화형 챗봇 기능 (수다/잡담 응답 거부)"
> * **5. 기능 요구사항 (F1):** "`USER_SETTINGS.is_fact_mode_enabled = TRUE` 시 유저의 모든 질의 시스템 레이어에 팩트 제약 프롬프트 자동 부가."
> * **5. 기능 요구사항 (F2):** "고비용 Maps API 호출 대신 `https://www.google.com/maps/dir/?api=1&origin={출발지}&destination={도착지}` 템플릿으로 링크 렌더링"
> * **7. 비기능 요구사항:** "100% 완전성을 장담하는 마케팅성 문구를 금지하고, 수집 시점(`fetched_at`) 명시를 통해 사용자의 판단 주도권을 보존."

### 2.2 자동 테스트 설계 (AAA 구조 매핑)

초기 앱 동작 확인 시 기반 LLM 자체의 아첨(Sycophancy) 성향으로 인해 시스템 프롬프트 제약만으로는 과잉 친절 서론과 단정적 문구(`100% 만족`)가 일부 출력되는 한계가 있었습니다. 이를 해결하기 위해 프롬프트 제약과 후처리 필터링, 딥링크 URL 생성을 순수 로직(`FactCuratorGuard`)으로 분리하고 아래 3건의 자동 단위 테스트를 구성했습니다.

* **Arrange (준비):**
  * 테스트 대상 `FactCuratorGuard` 인스턴스를 생성합니다.
  * 케이스별 입력 데이터(`isFactModeEnabled = true`, 아첨 유도 질의 문자열, 아첨 문구가 포함된 LLM 원본 응답 샘플, 출발지/도착지 장소명)를 준비합니다.
* **Act (실행):**
  * `buildRequestPayload()`, `sanitizeLlmResponse()`, `buildGoogleMapsDirectionUri()` 메서드를 각각 호출합니다.
* **Assert (검증):**
  * 시스템 제약 프롬프트 자동 결합 여부, 아첨·과잉 확신 문구 제거 여부, PRD F2 규격에 맞는 Google Maps 딥링크 쿼리 인코딩 여부를 `expect()` 단언문으로 검증합니다.

---

## 3. 실행 근거 및 판정

### 3.1 단위 테스트 코드 (`test/fact_mode_prompt_guard_test.dart`)

```dart
import 'package:fact_curator/services/fact_curator_guard.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  group('FactCuratorGuard 단위 테스트 (PRD F1, F2 검증)', () {
    const FactCuratorGuard guard = FactCuratorGuard();

    test('전역 팩트 모드가 활성화되면 아첨 억제 시스템 제약 프롬프트가 자동 부가된다', () {
      // Arrange (준비)
      const bool isFactModeEnabled = true;
      const String userQuery = '도쿄 스카이트리 완벽한 코스 맞지? 칭찬해줘!';

      // Act (실행)
      final String payload = guard.buildRequestPayload(
        userQuery: userQuery,
        isFactModeEnabled: isFactModeEnabled,
      );

      // Assert (검증)
      expect(payload, contains('[SYSTEM_CONSTRAINT]'));
      expect(payload, contains('아첨, 수다를 배제'));
      expect(payload, endsWith(userQuery));
    });

    test('LLM 응답에 포함된 과잉 칭찬 및 100% 보장 문구를 후처리 필터로 제거한다', () {
      // Arrange (준비)
      const String rawLlmOutput = '''
      완벽한 여행 코스네요! 100% 만족하실 겁니다.
      아사쿠사역에서는 도부 스카이트리 라인으로 약 3분 소요됩니다.
      ''';

      // Act (실행)
      final String cleanedOutput = guard.sanitizeLlmResponse(rawLlmOutput);

      // Assert (검증)
      expect(cleanedOutput, isNot(contains('완벽한 여행 코스네요!')));
      expect(cleanedOutput, isNot(contains('100% 만족하실 겁니다.')));
      expect(
        cleanedOutput,
        equals('아사쿠사역에서는 도부 스카이트리 라인으로 약 3분 소요됩니다.'),
      );
    });

    test('출발지와 도착지로 Zero-Cost Google Maps 경로 딥링크 URL을 생성한다', () {
      // Arrange (준비)
      const String origin = 'Asakusa Station';
      const String destination = 'Tokyo Skytree';

      // Act (실행)
      final Uri deepLink = guard.buildGoogleMapsDirectionUri(
        origin: origin,
        destination: destination,
      );

      // Assert (검증)
      expect(
        deepLink.toString(),
        equals(
          'https://www.google.com/maps/dir/?api=1&origin=Asakusa+Station&destination=Tokyo+Skytree',
        ),
      );
    });
  });
}
```

### 3.2 기대 결과 · 실제 결과 및 판정

* **기대 결과 (PRD 기준):**
  * `flutter analyze` 실행 시 정적 분석 오류 및 경고가 0건이어야 합니다.
  * `flutter test` 실행 시 3건의 테스트 케이스가 모두 기대값(`expect`)과 일치해 통과해야 합니다.
* **실제 실행 출력:**

```bash
$ flutter analyze
Analyzing fact_curator...
No issues found!

$ flutter test test/fact_mode_prompt_guard_test.dart
00:01 +3: All tests passed!
```

* **최종 판정:** **Pass (3/3 테스트 통과)** — 기반 LLM 모델 자체의 비결정적 아첨 성향을 프롬프트만으로 완벽히 통제하기 어려운 한계를 보완하기 위해, 시스템 프롬프트 주입과 후처리 필터링·딥링크 생성 로직이 PRD 기준대로 일관되게 동작함을 자동 단위 테스트로 검증했습니다.

---

## 4. 확인 기준 및 추적성

### 4.1 검사 방식의 선택 이유 (단위 테스트 vs 위젯 테스트)

1. **단위 테스트(Unit Test)를 선택한 이유:**
   * 16.2절의 테스트 범위 기준에 따라, 본 사례의 핵심 검증 대상은 UI 렌더링이 아닌 순수 데이터 변환 규칙(① 설정값에 따른 시스템 프롬프트 문자열 조립, ② 금지 문구 제거 후처리, ③ URL 쿼리 파라미터 인코딩)입니다. 외부 LLM API 호출이나 위젯 트리 빌드 없이 입출력만 빠르게 반복 검증할 수 있는 **단위 테스트**가 가장 직접적이고 적합합니다.
2. **향후 위젯 테스트(Widget Test)로 확장할 영역:**
   * 사용자가 채팅 화면에서 `[Fast ⚡]` 또는 `[Deep 🔍]` 버튼을 탭했을 때 로딩 안내 문구가 전환되는지, 응답 말풍선 하단에 확신도 뱃지(`HIGH`/`MEDIUM`/`LOW`)가 렌더링되는지, 뱃지 탭 시 `fetched_at` 출처 모달이 열리는지는 화면 갱신을 확인해야 하므로 **위젯 테스트**로 작성할 계획입니다.

### 4.2 스킬 경로 및 변경 커밋

* **적용 스킬 경로:** `flutter-verified-workflow` (워크스페이스 검증 체크리스트: `.agent/verification/current_task.md`)
* **구현 및 테스트 파일 경로:**
  * `lib/services/fact_curator_guard.dart`
  * `test/fact_mode_prompt_guard_test.dart`
* **변경 커밋 링크:** `[여기에 git push 후 생성된 GitHub 커밋 URL을 붙여넣으세요]`