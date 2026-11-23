Notion 원본: https://www.notion.so/4215a06fd6d38138a3fdf05b3333af3c

# Java java.time 날짜·시간 모델: Instant·LocalDateTime·ZonedDateTime 선택 기준, DST gap·overlap 해석, Period 와 Duration, 월 연산 절삭, 포맷터 패턴 함정, Clock 주입과 JDBC 변환

> 2026-11-23 신규 주제 · 확장 대상: JAVA(Date·Calendar·SimpleDateFormat), Spring(테스트), Oracle(DATE·TIMESTAMP)

## 학습 목표

- 시점(`Instant`)과 벽시계 시각(`LocalDateTime`)을 구분해 컬럼·필드 타입을 고른다
- 서머타임 전환 구간의 gap·overlap 이 `ZonedDateTime` 에서 해석되는 규칙을 실행 결과로 확인한다
- `Period`·`Duration`·`ChronoUnit.between` 의 차이와 월말 절삭이 근속·기간 계산에 주는 영향을 재현한다
- `YYYY`·`DD`·`hh` 패턴과 `ResolverStyle` 로 생기는 포맷·파싱 오류를 식별하고 `Clock` 으로 현재 시각 의존을 테스트 가능하게 만든다

## 1. 시점과 벽시계 시각은 다른 정보다

`java.time`(JSR-310, Java 8)의 타입은 "시간선 위의 한 점" 과 "달력과 시계에 적힌 값" 을 구분한다. `Instant` 는 1970-01-01T00:00:00Z 부터의 경과 나노초로 표현되는 시점이고 시간대 개념이 없다. `LocalDateTime` 은 "2026년 11월 23일 20시 30분" 이라는 표기일 뿐 어느 지역의 20시 30분인지 모르므로 시점이 아니다. 아래 결과는 모두 Java 21.0.13(tzdata 2026e)에서 단일 파일 실행(`java T.java`)으로 확인했다.

```java
ZoneId seoul = ZoneId.of("Asia/Seoul");
ZoneId ny = ZoneId.of("America/New_York");
Instant i = Instant.parse("2026-11-23T11:30:00Z");
System.out.println(i.atZone(seoul));   // 2026-11-23T20:30+09:00[Asia/Seoul]
System.out.println(i.atZone(ny));      // 2026-11-23T06:30-05:00[America/New_York]
LocalDateTime ldt = LocalDateTime.of(2026, 11, 23, 20, 30);
System.out.println(ldt.atZone(seoul).toInstant()); // 2026-11-23T11:30:00Z
System.out.println(ldt.atZone(ny).toInstant());    // 2026-11-24T01:30:00Z
```

같은 `Instant` 가 지역에 따라 다른 벽시계 값으로 보이고, 같은 `LocalDateTime` 이 지역에 따라 14시간 떨어진 서로 다른 시점이 된다. 타입 선택은 "이 값이 무엇을 의미하는가" 로 정한다.

| 타입 | 담는 정보 | 맞는 용도 |
| --- | --- | --- |
| `LocalDate` | 날짜 | 입사일, 생년월일, 휴가 시작일, 급여 귀속일 |
| `LocalTime` | 시각 | 근무 시작 시각, 점심 시간대 |
| `LocalDateTime` | 날짜 + 시각 (지역 없음) | 단일 지역 전제의 예약 시각, Oracle `DATE` 값 |
| `Instant` | 시점 | 로그 타임스탬프, 생성·수정 일시, 만료 시각 |
| `OffsetDateTime` | 시점 + UTC 오프셋 | API 페이로드(ISO-8601), `TIMESTAMP WITH TIME ZONE` |
| `ZonedDateTime` | 시점 + 지역 규칙 | 미래 일정, DST 를 반영한 날짜 연산 |
| `YearMonth` | 연·월 | 급여 귀속 연월, 마감 월 |

이미 일어난 사건은 `Instant` 로 저장하면 해석이 흔들리지 않는다. 반대로 "2027년 7월 1일 09:00 서울" 같은 미래 일정은 `Instant` 로 바꿔 저장하면 그 사이 시간대 규칙이 개정될 때 벽시계 값이 달라지므로, `LocalDateTime` 과 지역 ID 를 함께 저장하는 편이 의도를 보존한다. 생년월일을 `Instant` 나 `java.util.Date` 로 저장하면 시간대 변환 과정에서 날짜가 하루 밀리는 사고가 난다. 날짜만 의미가 있는 값은 `LocalDate` 로 끝까지 유지한다.

## 2. 서머타임 전환: gap 과 overlap

지역 규칙(`ZoneRules`)이 있는 지역에서는 존재하지 않는 벽시계 시각(gap)과 두 번 나타나는 벽시계 시각(overlap)이 있다. 뉴욕의 2026년 전환일로 확인했다.

```java
LocalDateTime gap = LocalDateTime.of(2026, 3, 8, 2, 30);
ZonedDateTime.of(gap, ny);                      // 2026-03-08T03:30-04:00[America/New_York]
ny.getRules().getValidOffsets(gap);             // []
LocalDateTime ov = LocalDateTime.of(2026, 11, 1, 1, 30);
ZonedDateTime z1 = ZonedDateTime.of(ov, ny);    // 2026-11-01T01:30-04:00[America/New_York]
z1.withLaterOffsetAtOverlap();                  // 2026-11-01T01:30-05:00[America/New_York]
ny.getRules().getValidOffsets(ov);              // [-04:00, -05:00]
```

gap 에 해당하는 02:30 은 예외 없이 gap 길이(1시간)만큼 뒤로 밀려 03:30 이 됐다. overlap 의 01:30 은 유효한 오프셋이 둘이고 기본값은 이른 쪽(-04:00, 전환 전)이다. 조용히 보정되는 동작이 싫다면 `ZonedDateTime.ofStrict(ldt, offset, zone)` 을 쓴다. gap 시각에 대해 `DateTimeException: LocalDateTime '2026-03-08T02:30' does not exist in zone 'America/New_York' due to a gap in the local time-line` 이 발생했다.

한국은 현재 DST 가 없지만 과거에는 있었다. `Asia/Seoul` 규칙의 전환 목록은 28건이고, 1987년 이후 항목은 다음 네 건이다.

```text
Transition[Gap at 1987-05-10T02:00+09:00 to +10:00]
Transition[Overlap at 1987-10-11T03:00+10:00 to +09:00]
Transition[Gap at 1988-05-08T02:00+09:00 to +10:00]
Transition[Overlap at 1988-10-09T03:00+10:00 to +09:00]
```

`LocalDate.of(1988, 8, 1).atStartOfDay(seoul)` 은 `1988-08-01T00:00+10:00[Asia/Seoul]` 이고, 1988-05-08 하루의 길이는 `PT23H` 였다. 1987~1988년 여름의 일시를 다루는 코드에서 "하루는 24시간", "서울은 항상 +09:00" 을 가정하면 한 시간이 어긋난다. `ZoneOffset.ofHours(9)` 고정 오프셋과 `ZoneId.of("Asia/Seoul")` 이 다른 결과를 내는 구간이다.

## 3. Period 와 Duration: 달력 단위와 시간 단위

`Period` 는 연·월·일로 된 달력상의 양이고 `Duration` 은 초·나노초로 된 시간의 양이다. DST 전환을 사이에 두고 "하루 뒤" 를 계산하면 차이가 드러난다.

```java
ZonedDateTime before = ZonedDateTime.of(LocalDateTime.of(2026, 3, 7, 9, 0), ny);
before.plusDays(1);                 // 2026-03-08T09:00-04:00
before.plus(Period.ofDays(1));      // 2026-03-08T09:00-04:00
before.plusHours(24);               // 2026-03-08T10:00-04:00
before.plus(Duration.ofDays(1));    // 2026-03-08T10:00-04:00
Duration.between(before, before.plusDays(1)); // PT23H
```

`plusDays` 와 `Period` 는 벽시계 시각을 유지하고, `plusHours` 와 `Duration` 은 시간선에서 정확히 24시간을 이동한다. `Duration.ofDays(1)` 은 이름과 달리 `PT24H` 다. "매일 09:00 실행" 은 `Period`, "24시간 뒤 만료" 는 `Duration` 이 맞다. `LocalDateTime` 에서는 지역 규칙이 없어 둘의 차이가 보이지 않으므로, 규칙이 필요한 연산은 `ZonedDateTime` 으로 올려서 해야 한다.

자정을 넘는 근무 시간처럼 길이를 구할 때는 날짜가 붙은 타입을 써야 한다. 22:00 출근, 다음 날 06:30 퇴근을 `LocalDateTime` 으로 계산하면 `PT8H30M`(510분, `toHours()` 8, `toMinutesPart()` 30)이고, 같은 값을 `LocalTime` 끼리 `Duration.between(LocalTime.of(22, 0), LocalTime.of(6, 30))` 으로 계산하면 `PT-15H-30M` 이 나온다. 음수면 하루를 더하는 식의 보정 코드는 24시간 이상 근무나 날짜 누락을 구분하지 못하므로 날짜를 함께 보관하는 것이 원칙이다.

## 4. 월 연산의 절삭과 기간 계산

월 단위 덧셈은 결과 날짜가 없으면 그 달의 마지막 날로 절삭한다. 절삭이 끼면 연산의 결합이 성립하지 않는다.

```java
LocalDate d = LocalDate.of(2026, 1, 31);
d.plusMonths(1);                  // 2026-02-28
d.plusMonths(1).plusMonths(1);    // 2026-03-28
d.plusMonths(2);                  // 2026-03-31
d.plusMonths(1).minusMonths(1);   // 2026-01-28
LocalDate.of(2024, 2, 29).plusYears(1); // 2025-02-28
```

한 달씩 두 번 더한 값과 두 달을 한 번에 더한 값이 다르고, 더했다 빼도 원래 날짜로 돌아오지 않는다. 매월 반복 일정을 만들 때 직전 결과에 `plusMonths(1)` 을 누적하면 1월 31일 시작 일정이 3월부터 28일로 굳는다. 항상 기준일에 `plusMonths(n)` 을 적용해야 31일, 28일, 31일, 30일로 이어진다. 말일 기준이라면 `YearMonth.atEndOfMonth()` 나 `TemporalAdjusters.lastDayOfMonth()` 가 의도를 직접 표현한다.

두 날짜 사이의 기간은 계산 방식에 따라 값이 다르다.

| 계산 | 결과 |
| --- | --- |
| `Period.between(2024-02-29, 2025-02-28)` | `P11M30D` |
| `Period.between(2026-01-31, 2026-02-28)` | `P28D` |
| `Period.between(2026-01-31, 2026-03-01)` | `P1M1D` |
| `ChronoUnit.MONTHS.between(2026-01-31, 2026-02-28)` | `0` |
| `ChronoUnit.DAYS.between(2026-01-31, 2026-03-01)` | `29` |
| `Period.between(2020-03-02, 2026-11-23)` | `P6Y8M21D` (`toTotalMonths()` = 80) |
| `Period.of(0, 14, 40).normalized()` | `P1Y2M40D` |

`Period.between` 과 `ChronoUnit.MONTHS.between` 은 "완전히 채운 달" 만 세므로 1월 31일에서 2월 28일까지는 0개월이다. 2월 29일 입사자의 1년은 다음 해 2월 28일에 `P11M30D` 로 아직 채워지지 않은 것으로 계산된다. 근속 연수나 연차 발생 기준일을 이 API 로 계산한다면 말일·윤일 입사자의 경계 처리가 사규·법령 해석과 일치하는지 별도로 확인해야 한다. API 는 달력 산술만 제공하고 업무 규칙은 알지 못한다. 종료일은 포함하지 않는 반열린 구간이라는 점, `normalized()` 가 월을 연으로만 올리고 일은 건드리지 않는다는 점도 결과에서 확인된다. 일수가 필요하면 `Period.getDays()` 가 아니라 `ChronoUnit.DAYS.between` 을 쓴다. `getDays()` 는 연·월을 뺀 나머지 일수(위 예에서 21)다.

## 5. 포맷터 패턴 함정

`DateTimeFormatter` 패턴 문자는 대소문자가 다른 필드를 가리킨다. 틀린 패턴은 대부분의 날짜에서 정상으로 보이다가 특정 날짜에만 틀린다.

```java
LocalDate dec = LocalDate.of(2025, 12, 29);
dec.format(DateTimeFormatter.ofPattern("yyyy-MM-dd"));                // 2025-12-29
dec.format(DateTimeFormatter.ofPattern("YYYY-MM-dd", Locale.KOREA));  // 2026-12-29
LocalDate.of(2025, 12, 28).format(DateTimeFormatter.ofPattern("YYYY-MM-dd", Locale.KOREA)); // 2026-12-28
LocalDate.of(2025, 12, 28).format(DateTimeFormatter.ofPattern("YYYY-MM-dd", Locale.UK));    // 2025-12-28
LocalDate.of(2026, 11, 23).format(DateTimeFormatter.ofPattern("yyyy-MM-DD"));               // 2026-11-327
LocalDateTime.of(2026, 11, 23, 20, 30).format(DateTimeFormatter.ofPattern("yyyy-MM-dd hh:mm")); // 2026-11-23 08:30
```

`Y` 는 주 기준 연도(week-based year)다. 2025-12-29 는 ISO 기준 2026년 1주차라서 `YYYY` 가 2026 을 출력한다. 주의 정의는 로캘에 따라 달라서 `Locale.KOREA` 는 일요일 시작·첫 주 최소 1일, `Locale.UK` 는 월요일 시작·최소 4일이고, 그 결과 12월 28일(일요일)이 한국 로캘에서만 2026년으로 찍혔다. 연말 며칠 동안만 연도가 1 크게 나오는 버그의 전형이다. `D` 는 연중 일수(327), `h` 는 12시간제 시각이다. 연·월·일은 `yyyy`·`MM`·`dd`, 24시간제는 `HH` 다.

파싱은 `ResolverStyle` 에 따라 잘못된 날짜를 다르게 처리한다.

| 설정 | 입력 | 결과 |
| --- | --- | --- |
| `ofPattern("yyyy-MM-dd")` (기본 SMART) | `2026-02-30` | `2026-02-28` 로 보정 |
| `ISO_LOCAL_DATE` (STRICT) | `2026-02-30` | `DateTimeParseException: Invalid date 'FEBRUARY 30'` |
| `ofPattern("yyyy-MM-dd")` + STRICT | `2026-02-28` | 예외: `Unable to obtain LocalDate ... {DayOfMonth=28, YearOfEra=2026, MonthOfYear=2}` |
| `ofPattern("uuuu-MM-dd")` + STRICT | `2026-02-30` | 예외: `Invalid date 'FEBRUARY 30'` |
| `ofPattern("uuuu-MM-dd")` + STRICT | `2026-02-28` | `2026-02-28` |
| `ofPattern("uuuu-MM-dd")` + LENIENT | `2026-02-30` | `2026-03-02` |

`ofPattern` 의 기본값인 SMART 는 2월 30일을 2월 28일로 조용히 바꾼다. 사용자 입력이나 연계 파일의 날짜를 검증하려면 STRICT 가 필요한데, 이때 `yyyy` 는 기원(era) 정보가 없는 "기원 내 연도" 라서 올바른 날짜도 해석에 실패한다. STRICT 와 함께 쓸 때는 `uuuu` 로 적는다. `DateTimeFormatter` 는 불변이고 스레드 안전하므로 `static final` 상수로 공유할 수 있다. `SimpleDateFormat` 을 필드로 공유하다가 동시 호출에서 값이 섞이던 문제가 구조적으로 사라진다.

## 6. 동등성과 정밀도

같은 시점이라도 `equals` 는 표현까지 비교한다.

```java
ZonedDateTime a = ZonedDateTime.parse("2026-11-23T20:30+09:00[Asia/Seoul]");
ZonedDateTime b = ZonedDateTime.parse("2026-11-23T11:30Z");
a.equals(b);   // false
a.isEqual(b);  // true
OffsetDateTime.parse("2026-11-23T20:30+09:00").compareTo(OffsetDateTime.parse("2026-11-23T11:30Z")); // 1
```

`OffsetDateTime.compareTo` 는 시점이 같으면 로컬 일시로 순서를 정하므로 0 이 아니다. 시점 비교는 `isEqual`·`isBefore`·`isAfter` 를 쓰거나 `toInstant()` 로 바꿔 비교한다. `Map` 의 키나 `Set` 의 원소로 쓸 값은 `Instant` 로 정규화해 두는 편이 안전하다.

정밀도도 비교를 깨뜨린다. `Instant` 는 나노초까지 담지만 DB 타임스탬프 컬럼은 보통 마이크로초나 밀리초다. `2026-11-23T11:30:00.123456789Z` 를 `truncatedTo(ChronoUnit.MICROS)` 로 자르면 `...123456Z` 가 되고 원본과 `equals` 는 `false` 다. 저장 직후 조회한 엔티티와 메모리의 객체를 비교하는 테스트가 실행 환경에 따라 실패하는 원인이다. 저장 전에 컬럼 정밀도로 절삭하는 것을 규칙으로 둔다.

## 7. Clock 주입으로 현재 시각 고정하기

`LocalDate.now()` 는 시스템 시계와 JVM 기본 시간대라는 숨은 입력 두 개에 의존한다. `Clock` 을 주입하면 둘 다 명시적 입력이 된다.

```java
public class LeaveService {
	private final Clock clock;

	public LeaveService(Clock clock) {
		this.clock = clock;
	}

	public boolean isExpired(LocalDate expireDate) {
		return LocalDate.now(clock).isAfter(expireDate);
	}
}
```

`Clock.fixed(Instant.parse("2026-12-31T15:00:00Z"), ZoneId.of("Asia/Seoul"))` 을 넣으면 `LocalDate.now(clock)` 은 `2027-01-01` 이고, 같은 시점을 `withZone(ZoneOffset.UTC)` 로 보면 `2026-12-31` 이었다. 서버 기본 시간대가 UTC 인 컨테이너에서 한국 시각 00:00~09:00 사이에 "오늘" 이 하루 전으로 계산되는 문제가 바로 이 차이다. 운영에서는 `Clock.system(ZoneId.of("Asia/Seoul"))` 을 빈으로 등록하고, 테스트에서는 `Clock.fixed` 로 연말·월말·윤일 경계를 고정한다.

## 8. 레거시 타입과 JDBC 변환

레거시 타입 변환에는 JVM 기본 시간대가 끼어든다. `java.sql.Timestamp.valueOf("2026-11-23 20:30:00")` 에 대해 `toLocalDateTime()` 은 기본 시간대와 무관하게 `2026-11-23T20:30` 이었지만, `toInstant()` 는 `-Duser.timezone=Asia/Seoul` 에서 `2026-11-23T11:30:00Z`, `-Duser.timezone=UTC` 에서 `2026-11-23T20:30:00Z` 였다. 같은 코드가 서버 설정에 따라 9시간 다른 시점을 만든다. `java.sql.Date.valueOf("2026-11-23").toLocalDate()` 는 정상 동작하고 `toInstant()` 는 `UnsupportedOperationException` 을 던졌다.

JDBC 4.2 는 `setObject`·`getObject(col, Class)` 로 `java.time` 타입을 직접 주고받는 매핑을 정의한다. 아래 표는 JDBC 4.2 명세 기준이며, 이번에 실제 DB 에 연결해 검증하지는 않았다.

| SQL 타입 | java.time 타입 |
| --- | --- |
| `DATE` | `LocalDate` |
| `TIME` | `LocalTime` |
| `TIMESTAMP` | `LocalDateTime` |
| `TIMESTAMP WITH TIME ZONE` | `OffsetDateTime` |

Oracle 의 `DATE` 는 초 단위 시각을 포함하므로 의미상 `LocalDateTime` 에 가깝고, 시간대 정보가 없는 컬럼에 시점을 저장한다면 "이 컬럼은 KST 벽시계 값" 같은 규약을 정해 변환 지점을 한 곳에 모아야 한다. 드라이버·ORM 별 세부 동작(Oracle JDBC 의 `DATE` 매핑, Hibernate 의 `hibernate.jdbc.time_zone`)은 버전에 따라 다르므로 사용하는 버전에서 저장 후 조회한 값이 같은지 통합 테스트로 확인한다.

## 참고

- Java SE 21 API, java.time 패키지 요약: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/package-summary.html
- Java SE 21 API, ZonedDateTime (gap·overlap 해석 규칙): https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/ZonedDateTime.html
- Java SE 21 API, DateTimeFormatter (패턴 문자, ResolverStyle): https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/format/DateTimeFormatter.html
- Java SE 21 API, Period / Duration / ChronoUnit: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/Period.html
- Java SE 21 API, Clock: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/Clock.html
- The Java Tutorials, Date Time: https://docs.oracle.com/javase/tutorial/datetime/
- JSR 221, JDBC 4.2 Specification (java.time 매핑): https://jcp.org/en/jsr/detail?id=221
- IANA Time Zone Database: https://www.iana.org/time-zones
