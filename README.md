# Лаборатори 16 · Киноны тасалбарын үнэ

**Ц.Мөнхжин · B232270034 · F.CSA313**

## Ажиллуулсан орчин

```text
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment Temurin-17.0.21.1+2 (build 17.0.21.1+2)
OpenJDK 64-Bit Server VM Temurin-17.0.21.1+2 (build 17.0.21.1+2, mixed mode, sharing)
Apache Maven 3.9.9
Maven home: /usr/share/maven
Java version: 17.0.21.1, vendor: Eclipse Adoptium, runtime: /home/munkhjin/Documents/Codex/2026-12-20/un/work/jdk
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "6.12.115+deb13.1-amd64", arch: "amd64", family: "unix"
```

[Тест дизайн](test-design.md) · [JUnit тестүүд](src/test/java/mn/edu/must/sqat/TicketPricingTest.java) · [Үнийн тооцоо](src/main/java/mn/edu/must/sqat/TicketPricing.java)

## Туршилтын явц

| Үе | Тест | Унасан | Мөр | Салаа |
|---|---:|---:|---:|---:|
| [Эхлэл](results/mvn-verify-start.txt) | 8 | 0 | [18/18](results/jacoco-start.csv) | 15/16 |
| [Зааг ба үнийн шалгалт](results/mvn-test-red.txt) | 45 | 8 | — | — |
| [Гурван засварын дараа](results/mvn-verify-fixed.txt) | 45 | 0 | [18/18](results/jacoco-fixed.csv) | 16/16 |

## Илэрсэн алдаа

Мөрийн дугаар нь эх кодын анхны хувилбарт хамаарна. Зөрүүний утгуудыг [Surefire-ийн гаралтаас](results/mvn-test-red.txt) авав.

| № | Мөр ба анхны код | Шаардлага | Барьсан тест ба зөрүү | Төрөл |
|---|---|---|---|---|
| 1 | 36 · `age <= 6` | 5 хүртэл үнэгүй, 6 наснаас 5000 ₮ | `basePriceAtBoundaries` (6) — `expected: <5000> but was: <0>` | Дээд зааг |
| 2 | 42 · `age > 65` | 65 наснаас 4000 ₮ | `basePriceAtBoundaries` (65) — `expected: <4000> but was: <10000>` | Доод зааг |
| 3 | 55 · `price + price / 20` | Амралтын өдөр 20% нэмнэ | `finalPriceByDayAndGroup` (30, true, 1) — `expected: <12000> but was: <10500>` | Хувийн тооцоо |

Гурав дахь алдаа зургаан дуудлагад нөлөөлсөн. Жишээ нь 10 хүний бүлэгт 10500 × 85 / 100 = 8925 болсон бол зөв тооцоо нь 12000 × 85 / 100 = 10200.
