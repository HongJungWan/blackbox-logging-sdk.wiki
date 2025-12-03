## 📘 KBS SDK Developer Guide & Convention

> 본 문서는 **KBS (blacK-Box logging SDK)** 개발을 위한 코딩 컨벤션, 아키텍처 원칙 및 협업 규칙을 정의합니다. 특히 **Zero-Allocation** 원칙 준수를 위해, 코드 리뷰 시 **String 연산과 객체 캐싱** 여부를 엄격하게 확인합니다.

<br>

## 🏗️ 아키텍처 및 설계 원칙

### 🧵 Virtual Thread Compatibility (Project Loom)
* Java 21의 Virtual Thread 환경에서 Pinning 현상을 방지하기 위해 `synchronized` 사용을 금지합니다.
* `ReentrantLock`, `StampedLock`, `Atomic*` 클래스를 사용합니다.
* Kafka 전송 및 파일 I/O는 반드시 비동기로 처리합니다.

<br>

### 🚀 Zero-Allocation & GC Friendly
* 로그 수집 경로는 객체 생성을 극도로 제한합니다.
* `+` 연산자는 내부적으로 `StringBuilder`나 `StringConcatFactory`를 사용하여 임시 객체를 생성하므로 반복 호출되는 구간(Hot Path)에서는 상수(`static final`) 또는 `StringBuilder` 재사용으로 대체해야 합니다.
* 메트릭 수집이나 맵 조회 시 사용되는 동적 키(Key) 생성 로직은 반드시 캐싱 되어야 합니다.

<br><br>

## ☕ Java 코딩 컨벤션

[Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)를 기본 원칙으로 하되, 성능 최적화가 필요한 부분은 팀 내부 규칙을 우선합니다.

<br>

### 🏷️ Naming Convention
* Class: `PascalCase`
* Method/Variable: `camelCase`
* Constant: `UPPER_SNAKE_CASE`
* Interface: `I` 접두사 금지, `Impl` 접미사 지양 **(Google Style Guide 5.2)**

<br>

### 📂 Source File Structure
* `static import`를 최상단에 두고, 그 아래 일반 import를 배치합니다. **(Google Style Guide 3.3)**
  * 와일드카드(`*`) import는 사용하지 않습니다.

* 상수는 클래스 최상단에 배치합니다. **(Google Style Guide 3.4.2)**
  * 순서: `static final (상수) → static (변수) → final (필드) → 일반 필드 → 생성자 → 메서드`

<br>

### 🎨 Formatting
* `if, else, for, do, while` 문은 본문이 한 줄이라도 반드시 중괄호 `{}`를 사용합니다. **(Google Style Guide 4.1.1)**

* 한 줄에 하나의 변수만 선언합니다. `int a, b;`와 같은 선언은 금지합니다. **(Google Style Guide 4.8.2.1)**

<br>

### 🛠️ Programming Practices
* Modifiers Order: 자바 표준 순서를 따릅니다. **(Google Style Guide 4.8.7)**

* 상위 클래스 메서드나 인터페이스를 구현할 때는 항상 `@Override` 어노테이션을 명시합니다. **(Google Style Guide 6.1)**

* 예외를 catch 하고 아무런 처리를 하지 않는 것은 금지됩니다. **(Google Style Guide 6.2)**

<br>

### ✨ Java 21 Features
* Record: DTO, 불변 객체에 적극 활용합니다.
* 가독성 향상과 실수를 줄이기 위해 기존 `switch-case` 문 대신 Java 14+의 **Switch Expression** (`->`) 사용을 권장합니다.

<br>

### ⚠️ 성능을 위한 제약 사항
* 중복 제거 로직(`SemanticDeduplicator` 등)이나 반복되는 문자열 조합에서 `+` 연산을 금지합니다.
* `SdkMetrics` 등 모니터링 로직에서 동적으로 키를 생성(`Key Creation`)하는 비용을 제거합니다.
* `Pattern.compile`은 비용이 매우 비쌉니다. 반드시 `static final`로 선언합니다.

<br><br>

## 📦 SDK 구현 및 오픈소스 가이드

### 📄 Javadoc (문서화)
* SDK 사용자가 접근하는 모든 `public` 클래스와 메서드는 반드시 Javadoc을 작성합니다. **(Google Style Guide 7.0)**

* `@param`, `@return`, `@throws` 순서로 작성하며, 특히 `@throws`는 예외 발생 조건을 명확히 기술해야 합니다.

<br>

### 🛡️ 의존성 격리
* `Jackson`, `Kafka Client` 등은 패키지 리로케이션(Relocation)을 적용하여 사용자 프로젝트와의 충돌을 원천 차단합니다.

<br>

### 🚑 예외 처리 및 방어적 코딩
* 로깅 실패가 비즈니스 로직 실패로 이어져서는 안 됩니다.
* 연속적인 전송 실패 시, 즉시 Fallback(로컬 파일 저장)으로 전환하고 재시도를 멈춥니다.
