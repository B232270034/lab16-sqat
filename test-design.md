# Тасалбарын үнийн тест дизайн

Эх сурвалж нь [TicketPricing-ийн Javadoc](src/main/java/mn/edu/must/sqat/TicketPricing.java). Үнэ төгрөгөөр өгөгдөнө.

## 1. Эквивалент ангиуд (EP)

| ID | Ангилал | Оролт | Суурь үнэ эсвэл нөлөө |
|---|---|---|---|
| E1 | Сөрөг нас | age < 0 | IllegalArgumentException |
| E2 | Багачууд | 0–5 | 0 |
| E3 | Хүүхэд | 6–17 | 5000 |
| E4 | Том хүн | 18–64 | 10000 |
| E5 | Ахмад | 65–120 | 4000 |
| E6 | Хэт өндөр нас | age > 120 | IllegalArgumentException |
| F1 | Энгийн өдөр | weekend=false | Суурь үнэ |
| F2 | Амралтын өдөр | weekend=true | Суурь үнэ × 120 / 100 |
| F3 | Хүчингүй бүлэг | groupSize < 1 | IllegalArgumentException |
| F4 | Жижиг бүлэг | 1–9 | Хөнгөлөлтгүй |
| F5 | Том бүлэг | 10 ба түүнээс олон | Өдрийн үнийг 85-аар үржүүлж 100-д хуваана |

## 2. Зааг утгын шинжилгээ (BVA)

| Зааг | Утгууд | Шалгах шилжилт |
|---|---|---|
| E1/E2 | −2, −1, 0, 1 | Хүчингүй наснаас үнэгүй тасалбар руу |
| E2/E3 | 4, 5, 6, 7 | 0 → 5000 |
| E3/E4 | 16, 17, 18, 19 | 5000 → 10000 |
| E4/E5 | 63, 64, 65, 66 | 10000 → 4000 |
| E5/E6 | 119, 120, 121, 122 | 120 нас зөвшөөрөгдөнө |
| F3/F4 | −1, 0, 1, 2 | Нэг хүнээс эхэлнэ |
| F4/F5 | 8, 9, 10, 11 | 10 дахь хүнээс 15% хасна |
| F1/F2 | false, true | Хоёр төлөвтэй тул EP-ээр хоёуланг шалгана |

## 3. JUnit төлөвлөгөө

Эхний найман регрессийн тестийг хэвээр үлдээнэ. Доорх мөр бүр нэг нэмэлт дуудлага. Жишээ нь 30 настай хүн амралтын өдөр 10 хүний бүлэгт багтвал 10000 × 120 / 100 × 85 / 100 = 10200.

| ID | Дуудлага | Хүлээгдэх үр дүн | Эх |
|---|---|---|---|
| T01 | `basePrice(-2)` | IllegalArgumentException | E1 |
| T02 | `basePrice(-1)` | IllegalArgumentException | E1 |
| T03 | `basePrice(0)` | 0 | E2 |
| T04 | `basePrice(1)` | 0 | E2 |
| T05 | `basePrice(4)` | 0 | E2 |
| T06 | `basePrice(5)` | 0 | E2 |
| T07 | `basePrice(6)` | 5000 | E3 |
| T08 | `basePrice(7)` | 5000 | E3 |
| T09 | `basePrice(16)` | 5000 | E3 |
| T10 | `basePrice(17)` | 5000 | E3 |
| T11 | `basePrice(18)` | 10000 | E4 |
| T12 | `basePrice(19)` | 10000 | E4 |
| T13 | `basePrice(63)` | 10000 | E4 |
| T14 | `basePrice(64)` | 10000 | E4 |
| T15 | `basePrice(65)` | 4000 | E5 |
| T16 | `basePrice(66)` | 4000 | E5 |
| T17 | `basePrice(119)` | 4000 | E5 |
| T18 | `basePrice(120)` | 4000 | E5 |
| T19 | `basePrice(121)` | IllegalArgumentException | E6 |
| T20 | `basePrice(122)` | IllegalArgumentException | E6 |
| T21 | `finalPrice(30, false, -1)` | IllegalArgumentException | E4/F1/F3 |
| T22 | `finalPrice(30, false, 0)` | IllegalArgumentException | E4/F1/F3 |
| T23 | `finalPrice(30, false, 1)` | 10000 | E4/F1/F4 |
| T24 | `finalPrice(30, false, 2)` | 10000 | E4/F1/F4 |
| T25 | `finalPrice(30, false, 8)` | 10000 | E4/F1/F4 |
| T26 | `finalPrice(30, false, 9)` | 10000 | E4/F1/F4 |
| T27 | `finalPrice(30, false, 10)` | 8500 | E4/F1/F5 |
| T28 | `finalPrice(30, false, 11)` | 8500 | E4/F1/F5 |
| T29 | `finalPrice(30, true, 1)` | 12000 | E4/F2/F4 |
| T30 | `finalPrice(30, true, 9)` | 12000 | E4/F2/F4 |
| T31 | `finalPrice(30, true, 10)` | 10200 | E4/F2/F5 |
| T32 | `finalPrice(30, true, 11)` | 10200 | E4/F2/F5 |
| T33 | `finalPrice(5, true, 10)` | 0 | E2/F2/F5 |
| T34 | `finalPrice(12, true, 10)` | 5100 | E3/F2/F5 |
| T35 | `finalPrice(70, true, 10)` | 4080 | E5/F2/F5 |
| T36 | `finalPrice(-1, true, 1)` | IllegalArgumentException | E1/F2/F4 |
| T37 | `finalPrice(121, true, 1)` | IllegalArgumentException | E6/F2/F4 |

## Нэмэлт шинжийн тест

T38 — groupFareIsNonNegativeAndNeverExceedsIndividualFare. 31316 үрээр 10 000 удаа 0–120 нас, өдрийн хоёр төлөв, 10–10000 хүний бүлгээс сонгоно. Ижил нас, өдөрт бүлгийн үнэ 0-ээс багагүй, ганцаар авах үнээс ихгүй байна. Үнэгүй тасалбарт тэнцүү байхыг зөвшөөрнө.
