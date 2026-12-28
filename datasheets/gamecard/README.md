# Game-card ASIC и карты

Этот раздел фиксирует документы, связанные с Nintendo Switch Game Card. Основной каталог gigaleak-содержимого описан в [RetroReversing archive index](https://www.retroreversing.com/switch-game-card-data-sheets), а машинный inventory доступен в публичном [N repository](https://github.com/bowsersbigbeanburrito/N).

## Switch Lite candidate marking

`B1913 GCBRG HAC STD T1056719A1` отмечена в публичном iFixit teardown Switch Lite как вероятный secure MCU в game-card-related context. Производитель, точный part number и electrical datasheet не подтверждены; это только board-level candidate/reference, не exact game-card ASIC document. [iFixit Lite teardown](../../reference/teardown/Nintendo_Switch_Lite_iFixit_Teardown.pdf)

## Lotus3 bridge ASIC

Найдены три версии preliminary bridge-ASIC specification:

| Файл из архива | Размер в inventory | SHA-256 |
|---|---:|---|
| `Lotus3ver10_Mar16.pdf` | 551.66 KB | `d22c09a85501235a66da8d874495130f00eeffe8f3b77b0e55071449b629cb5d` |
| `Lotus3Ver11_Mar22.pdf` | 691.40 KB | `9dbe53824565e32790ed46997fa156f6c2f4031135caa51bf981433114560fb2` |
| `Lotus3Ver12_Mar28.pdf` | 710.58 KB | `cf984905bd6ad3806b791b9d80232980f713e55908123544c927f48c3e65e66` |

Прямые 4PDA-mirror URLs сейчас отвечают HTTP 403 HTML-блокировкой, а не PDF. Поэтому фактические файлы не копируются без успешной загрузки и проверки `%PDF-`/титульных страниц.

## MX23L0009

| Файл из архива | Размер в inventory | SHA-256 |
|---|---:|---|
| `MX23L0009ver000-Dec10.pdf` | 477.36 KB | `24448d722f2ebb69fb60e9bf682f9e502401730fec02d1713decf052b01b9fb9` |

Этот документ относится к Macronix Game Card storage chip и не является Lotus3 bridge ASIC datasheet.

## Macronix game-card ROM cards

| Файл из архива | Размер в inventory | SHA-256 |
|---|---:|---|
| `MX23J8GL0ver12(B)_Apr22.pdf` | 435.51 KB | `a32e8b21486f10b479ce68de6123f7791e696c03c3203bc8ae75fd92fe76ae35` |
| `MX23J16GL0ver12(B)_Apr22.pdf` | 435.85 KB | `072d64e0575011efd0335f2fa0b4d2e462abe4899e69333b55566bfc17360db8` |
| `MX23J32GL0ver16(B)_Apr22.pdf` | 435.70 KB | `ad3b8b7589ceb42e1a6bfec850692dac29786896578a306f39d52a431a0b3b2b` |
| `MX23K64GL0ver14(B)_Apr27.pdf` | 359.86 KB | `2d19d8c02791f7753e772f0f5a4ef7a3afaf8fe2a2b749e18d8793b15ff4b829` |
| `MX23K128GL0ver13(B)_Apr27.pdf` | 359.86 KB | `fecdb075d9bdba918fb39b0f21f5d04ae7678a3cdf9c9e10afed4dd35dbefac4` |
| `MX23K256GL0ver11(B)_Apr27.pdf` | 359.99 KB | `4c1d9eb2fc20105a7604de7ca26f028a9b6711b3da1645d1628f36adf9fdb2e9` |

## Lapis cards

- `4GB_ROM.pdf`, inventory SHA-256 `be3877c0dc08a250860e1132ae8a1348e22be09e628e2b22a6e10135b07d0baa`.
- `16GB_ROM.pdf`, inventory SHA-256 `78faeb66c0484e78562a330a07f074faec8795bb0b4e3c4d254f0ce92863a352`.

## Reliability documents

- `Lotus3_Riliability_ITEM_160201.pdf`
- `Lotus3_Reliablility_Report_Tentative.pdf`

Названия и inventory-хеши сохранены как audit trail gigaleak. Это не означает, что соответствующие PDF входят в репозиторий.
