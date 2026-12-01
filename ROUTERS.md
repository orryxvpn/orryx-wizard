# Поддерживаемые роутеры

Здесь только модели, которые ORRYX Wizard может настроить. Выбирать модель в приложении не нужно: Wizard сам определяет роутер и перед настройкой проверяет память и прошивку.

- [Без перепрошивки](#без-перепрошивки): Keenetic, Xiaomi Redmi AX1800, GL.iNet.
- [С прошивкой OpenWrt](#с-прошивкой-openwrt): 538 моделей остальных производителей.

Не нашли свою модель? Запустите Wizard: он назовёт модель и скажет, подходит ли она. Или напишите модель в [поддержку](https://app.orryx.org/#/support-chat/new).

## Без перепрошивки

Wizard настраивает эти роутеры на заводской прошивке.

<details>
<summary><b>Keenetic / Netcraze</b> — 22</summary>

KeeneticOS 4 и новее. Нужна USB-флешка от 1 ГБ: на неё ставится VPN. Модели Netcraze с теми же номерами (NC-xxxx) — то же оборудование.

| Модель | Номер | Память, МБ | Примечание |
|---|---|---|---|
| Giga | KN-1010 | 256 |  |
| Giga | KN-1011 | 512 | проверено на роутере |
| Giga | KN-1012 | 512 |  |
| Giga | KN-1013 | 512 |  |
| Ultra | KN-1810 | 256 |  |
| Ultra | KN-1811 | 512 |  |
| Ultra | KN-1812 | 1024 |  |
| Titan SE | KN-4210 | 1024 |  |
| Giant | KN-2610 | 256 |  |
| Peak | KN-2710 | 512 |  |
| Viva | KN-1912 | 256 |  |
| Viva | KN-1913 | 256 |  |
| Hopper | KN-3810 | 256 |  |
| Hopper | KN-3811 | 512 |  |
| Hopper SE | KN-3812 | 512 |  |
| Hopper DSL | KN-3610 | 256 | DSL-модем |
| Hopper DSL | KN-3611 | 512 | DSL-модем |
| Skipper DSL | KN-2112 | 256 | DSL-модем |
| Hero 4G+ | KN-2311 | 256 | встроенный LTE |
| Hopper 4G+ | KN-2312 | 512 | встроенный LTE |
| Skipper 4G | KN-2910 | 256 | встроенный LTE |
| Hero 5G | KN-4110 | 512 | встроенный 5G |

</details>

<details>
<summary><b>Xiaomi / Redmi</b> — 1</summary>

Остальные модели Xiaomi настраиваются после установки OpenWrt — см. список ниже.

| Модель | Прошивка | Примечание |
|---|---|---|
| Redmi AX1800 (RA71) | заводская 1.0.88 (версия для Китая) | проверено на роутере |

</details>

<details>
<summary><b>GL.iNet</b> — 4</summary>

Заводская прошивка GL.iNet 4.x. Встроенный VPN-клиент GL.iNet перед настройкой выключите.

| Модель | Память, МБ | Примечание |
|---|---|---|
| GL-MT3000 (Beryl AX) | 512 | проверено на стенде |
| GL-MT6000 (Flint 2) | 1024 |  |
| GL-AXT1800 (Slate AX) | 512 |  |
| GL-MT2500 (Brume 2) | 1024 |  |

</details>

## С прошивкой OpenWrt

На роутере должна стоять OpenWrt 21.02 или новее, лучше 24.10 или 25.12. Как её установить — на странице модели на [openwrt.org](https://openwrt.org/toh/start). В заводских прошивках TP-Link, ASUS, Cudy, Netgear и других VPN-клиента для ORRYX нет.

В списке 538 моделей с памятью от 256 МБ, для которых есть официальная OpenWrt. Отметка ✓ в колонке «Стенд» (409 моделей) значит, что официальная прошивка этой модели прошла у нас полный цикл: настройка, работа VPN, перезагрузка, удаление. Остальные подходят по характеристикам.

<details>
<summary><b>Acer</b> — 5</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| Connect Vero W6m | 1024 | ✓ |  |
| Predator Connect W6 | 1024 | ✓ |  |
| Predator Connect W6d | 1024 | ✓ |  |
| Predator Connect W6x | 512 | ✓ |  |
| Predator Connect W6x | 1024 | ✓ |  |

</details>

<details>
<summary><b>Adtran</b> — 6</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| SDG-841-t6 | 512 | ✓ |  |
| SDG-8612 | 2048 | ✓ |  |
| SDG-8614 | 2048 | ✓ |  |
| SDG-8733 | 2048 | ✓ |  |
| SDG-8733A | 2048 | ✓ |  |
| SDG-8734 | 2048 | ✓ |  |

</details>

<details>
<summary><b>ALFA Network</b> — 3</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| AX1800RM | 256 | ✓ | после включения нужен интернет |
| Quad-E4G | 256 | ✓ | после включения нужен интернет |
| Tube-E4G | 256 | ✓ | после включения нужен интернет |

</details>

<details>
<summary><b>AsiaRF</b> — 4</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| AP7621-001 | 256 | ✓ | после включения нужен интернет |
| AP7621-NV1 | 512 | ✓ | после включения нужен интернет |
| AP7622-WH1 | 512 | ✓ | после включения нужен интернет |
| AP7986 003 | 512 | ✓ |  |

</details>

<details>
<summary><b>ASUS</b> — 21</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| 4G-AX56 | 512 | ✓ |  |
| Lyra (MAP-AC2200) | 256 | ✓ |  |
| OnHub SRT-AC1900 | 1024 | ✓ |  |
| RT-AC3100 | 512 | ✓ |  |
| RT-AC3200 | 256 |  |  |
| RT-AC42U | 256 | ✓ | после включения нужен интернет |
| RT-AC5300 | 512 |  |  |
| RT-AC65P | 256 | ✓ |  |
| RT-AC85P | 256 | ✓ |  |
| RT-AC88U | 512 |  |  |
| RT-AX52 | 256 | ✓ |  |
| RT-AX53U | 256 | ✓ |  |
| RT-AX54 | 256 | ✓ |  |
| RT-AX57M | 256 | ✓ |  |
| RT-AX59U | 512 | ✓ |  |
| RT-AX89X | 1024 | ✓ |  |
| RT-N66W | 256 | ✓ |  |
| TUF-AX4200 | 512 | ✓ |  |
| TUF-AX4200Q | 512 | ✓ |  |
| TUF-AX6000 | 512 | ✓ |  |
| ZenWiFi BT8 | 1024 | ✓ |  |

</details>

<details>
<summary><b>AVM</b> — 4</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| FRITZ!Box 3490 Micron NAND | 256 | ✓ |  |
| FRITZ!Box 4040 | 256 | ✓ | после включения нужен интернет |
| FRITZ!Box 5490 Other NAND / Micron NAND | 256 | ✓ |  |
| FRITZ!Box 7530 | 256 | ✓ |  |

</details>

<details>
<summary><b>Beeline</b> — 4</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| SmartBox Flash | 256 |  | после включения нужен интернет |
| SmartBox GIGA | 256 | ✓ | после включения нужен интернет |
| SmartBox PRO | 256 | ✓ |  |
| SmartBox TURBO | 256 | ✓ | после включения нужен интернет |

</details>

<details>
<summary><b>Buffalo</b> — 6</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| WSR-2533DHPLS | 256 | ✓ | после включения нужен интернет |
| WSR-3200AX4S | 512 | ✓ | после включения нужен интернет |
| WSR-6000AX8 | 512 | ✓ | после включения нужен интернет |
| WTR-M2133HP | 512 | ✓ |  |
| WXR-2533DHP | 512 | ✓ |  |
| WXR-5950AX12 | 1024 |  |  |

</details>

<details>
<summary><b>Check Point</b> — 3</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| L-50 | 512 |  |  |
| V-80 | 2048 |  |  |
| V-81 | 2048 |  |  |

</details>

<details>
<summary><b>Cisco Meraki</b> — 4</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| GX20 | 512 | ✓ |  |
| MX64 A0 | 2048 | ✓ |  |
| MX65 | 2048 | ✓ |  |
| Z3 | 512 | ✓ |  |

</details>

<details>
<summary><b>Cudy</b> — 12</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| C200P | 256 | ✓ | после включения нужен интернет |
| M1800 | 256 | ✓ | после включения нужен интернет |
| M3000 v1/v2 / v2 with Motorcomm YT8821 | 256 | ✓ |  |
| TR3000 256mb v1 / v1 | 512 | ✓ |  |
| WBR3000UAX v1 | 512 | ✓ |  |
| WR3000 v1 | 256 | ✓ | после включения нужен интернет |
| WR3000E v1 | 256 | ✓ |  |
| WR3000H v1 | 256 | ✓ |  |
| WR3000P v1 | 512 | ✓ |  |
| WR3000S v1 | 256 | ✓ |  |
| WR3000U v1 | 512 | ✓ |  |
| X6 v1 / v2 | 256 | ✓ | после включения нужен интернет |

</details>

<details>
<summary><b>D-Link</b> — 15</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| AQUILA PRO AI M30 A1 | 512 | ✓ |  |
| AQUILA PRO AI M60 A1 | 512 | ✓ |  |
| DAP-X1860 A1 | 256 | ✓ |  |
| DIR-1360 A1 | 256 | ✓ |  |
| DIR-1960 A1 | 256 | ✓ |  |
| DIR-2055 A1 | 256 | ✓ |  |
| DIR-2640 A1 | 256 | ✓ |  |
| DIR-2660 A1 | 256 | ✓ |  |
| DIR-3040 A1 | 256 | ✓ |  |
| DIR-853 A3 | 256 | ✓ |  |
| DIR-885L | 256 | ✓ |  |
| DIR-890L | 256 | ✓ |  |
| DIR-X1860 B1 | 256 |  |  |
| EAGLE PRO AI M32 A1 | 512 | ✓ |  |
| EAGLE PRO AI R32 A1 | 512 | ✓ |  |

</details>

<details>
<summary><b>ELECOM</b> — 10</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| WMC-M1267GST2 | 256 | ✓ | после включения нужен интернет |
| WMC-S1267GS2 | 256 | ✓ | после включения нужен интернет |
| WMC-X1800GST | 512 | ✓ |  |
| WRC-1167GST2 | 256 | ✓ | после включения нужен интернет |
| WRC-1750GST2 | 256 | ✓ | после включения нужен интернет |
| WRC-2533GENT | 512 | ✓ |  |
| WRC-2533GST2 | 256 | ✓ | после включения нужен интернет |
| WRC-X1800GS | 256 | ✓ |  |
| WRC-X3000GS3 | 512 | ✓ |  |
| WRC-X3200GST3 | 512 |  | после включения нужен интернет |

</details>

<details>
<summary><b>Fortinet</b> — 7</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| FortiGate 30E | 1024 | ✓ |  |
| FortiGate 50E | 2048 | ✓ |  |
| FortiGate 51E | 2048 | ✓ |  |
| FortiGate 52E | 2048 | ✓ |  |
| FortiWiFi 30E | 1024 | ✓ |  |
| FortiWiFi 50E-2R | 2048 | ✓ |  |
| FortiWiFi 51E | 2048 | ✓ |  |

</details>

<details>
<summary><b>FriendlyARM</b> — 4</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| NanoPi R2C | 1024 | ✓ |  |
| NanoPi R2C Plus | 1024 | ✓ |  |
| NanoPi R2S | 1024 | ✓ |  |
| NanoPi R5C | 4096 | ✓ |  |

</details>

<details>
<summary><b>GL.iNet</b> — 9</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| GL-A1300 | 256 | ✓ |  |
| GL-B1300 | 256 | ✓ | после включения нужен интернет |
| GL-B2200 | 512 | ✓ |  |
| GL-MT1300 | 256 | ✓ | после включения нужен интернет |
| GL-MT3000 | 512 | ✓ |  |
| GL-MT6000 | 1024 | ✓ |  |
| GL-S1300 | 512 | ✓ | после включения нужен интернет |
| GL-X3000 | 512 | ✓ |  |
| GL-XE3000 | 512 | ✓ |  |

</details>

<details>
<summary><b>H3C</b> — 4</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| Magic NX30 Pro | 256 | ✓ |  |
| TX1800 Plus | 256 | ✓ |  |
| TX1801 Plus | 256 | ✓ |  |
| TX1806 | 256 | ✓ |  |

</details>

<details>
<summary><b>Huasifei</b> — 3</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| WH3000 | 1024 | ✓ |  |
| WH3000R NAND | 512 | ✓ |  |
| WS1208V2 | 256 | ✓ | после включения нужен интернет |

</details>

<details>
<summary><b>ipTIME</b> — 8</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| A3004NS-dual | 256 | ✓ | после включения нужен интернет |
| A3004T | 256 | ✓ |  |
| A6004NS-M | 256 | ✓ | после включения нужен интернет |
| AX2004M | 256 | ✓ |  |
| AX3000M | 256 | ✓ | после включения нужен интернет |
| AX3000Q | 256 | ✓ | после включения нужен интернет |
| AX3000SE | 256 | ✓ | после включения нужен интернет |
| AX3000SM | 256 | ✓ | после включения нужен интернет |

</details>

<details>
<summary><b>JCG</b> — 4</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| JHR-AC876M | 256 | ✓ | после включения нужен интернет |
| Q20 | 256 | ✓ |  |
| Q30 PRO | 256 | ✓ |  |
| Y2 | 256 | ✓ | после включения нужен интернет |

</details>

<details>
<summary><b>Linksys</b> — 23</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| E7350 | 256 |  |  |
| E8450 | 512 | ✓ |  |
| E8450 UBI | 1024 | ✓ |  |
| EA6350 v3 | 256 | ✓ |  |
| EA6500 v2 | 256 | ✓ |  |
| EA7300 v1 / v2 | 256 | ✓ |  |
| EA7500 v2 | 256 | ✓ |  |
| EA8100 v1 / v2 | 256 | ✓ |  |
| EA8300 | 256 | ✓ |  |
| EA8500 | 512 | ✓ |  |
| EA9200 v1 | 256 | ✓ |  |
| MR6350 | 256 | ✓ |  |
| MR8300 | 512 | ✓ |  |
| MR9000 | 512 | ✓ |  |
| MX5300 | 1024 | ✓ |  |
| MX8500 | 1024 | ✓ |  |
| WHW03 V2 | 512 | ✓ |  |
| WRT1200AC | 512 | ✓ |  |
| WRT1900AC v1 | 256 | ✓ |  |
| WRT1900AC v2 | 512 | ✓ |  |
| WRT1900ACS v1 | 512 | ✓ |  |
| WRT3200ACM | 512 | ✓ |  |
| WRT32X | 512 | ✓ |  |

</details>

<details>
<summary><b>Mercusys</b> — 3</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| MR80X v3 | 512 | ✓ |  |
| MR85X | 512 | ✓ |  |
| MR90X v1 | 512 | ✓ |  |

</details>

<details>
<summary><b>MikroTik</b> — 5</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| hAP ac3 | 256 |  |  |
| RB5009 | 1024 | ✓ |  |
| RouterBOARD 493G | 256 | ✓ |  |
| RouterBOARD 750Gr3 | 256 | ✓ | после включения нужен интернет |
| RouterBOARD 760iGS | 256 | ✓ | после включения нужен интернет |

</details>

<details>
<summary><b>NETGEAR</b> — 24</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| LBR20 | 512 | ✓ |  |
| Nighthawk X4 D7800 | 512 | ✓ |  |
| Nighthawk X4 R7500 v2 | 256 | ✓ |  |
| Nighthawk X4S R7800 | 512 | ✓ |  |
| Nighthawk XR450 | 512 | ✓ |  |
| Nighthawk XR500 | 512 | ✓ |  |
| R6700 v2 | 256 | ✓ |  |
| R6800 | 256 | ✓ |  |
| R6900 v2 | 256 | ✓ |  |
| R7200 | 256 | ✓ |  |
| R7450 | 256 | ✓ |  |
| R7900 | 256 | ✓ |  |
| R8000 | 256 | ✓ |  |
| RAX120v2 | 1024 | ✓ |  |
| RBR20 | 512 | ✓ |  |
| RBR40 v1 | 512 | ✓ | после включения нужен интернет |
| RBR50 v1 | 512 | ✓ | после включения нужен интернет |
| RBS40 v1 | 512 | ✓ | после включения нужен интернет |
| RBS50 v1 | 512 | ✓ | после включения нужен интернет |
| SRR60 | 512 | ✓ | после включения нужен интернет |
| SRS60 | 512 | ✓ | после включения нужен интернет |
| SXR80 | 1024 | ✓ |  |
| SXS80 | 1024 | ✓ |  |
| WAX206 | 512 |  | после включения нужен интернет |

</details>

<details>
<summary><b>netis</b> — 5</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| N6 | 256 | ✓ |  |
| N6 V2 | 256 | ✓ |  |
| NX30 V2 | 256 | ✓ |  |
| NX31 | 256 | ✓ |  |
| NX32U | 256 | ✓ |  |

</details>

<details>
<summary><b>Routerich</b> — 3</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| AX3000 | 256 | ✓ |  |
| AX3000 v1 | 512 | ✓ |  |
| BE7200 | 1024 | ✓ |  |

</details>

<details>
<summary><b>SNR</b> — 3</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| SNR-CPE-AX2 | 256 | ✓ |  |
| SNR-CPE-ME1 | 256 | ✓ | после включения нужен интернет |
| SNR-CPE-ME2-SFP | 256 | ✓ | после включения нужен интернет |

</details>

<details>
<summary><b>TOTOLINK</b> — 3</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| A8000RU | 512 | ✓ |  |
| X5000R | 256 | ✓ | после включения нужен интернет |
| X6000R | 256 | ✓ | после включения нужен интернет |

</details>

<details>
<summary><b>TP-Link</b> — 14</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| AD7200 v1/v2 | 512 | ✓ |  |
| Archer AX80 v1 / v1 (EU) | 512 | ✓ |  |
| Archer C2600 v1 | 512 | ✓ |  |
| Archer VR2600v v1 | 512 | ✓ | после включения нужен интернет |
| BE450 | 512 | ✓ |  |
| Deco M4R v4 | 256 | ✓ | после включения нужен интернет |
| Deco X80-5G | 512 | ✓ |  |
| ER605 v2 | 256 | ✓ |  |
| FR365 v1 | 512 | ✓ | после включения нужен интернет |
| OnHub AC1900 Cloud Router | 1024 | ✓ |  |
| TL-XDR4288 | 512 | ✓ |  |
| TL-XDR6086 | 512 | ✓ |  |
| TL-XDR6088 | 512 | ✓ |  |
| TL-XTR8488 | 1024 | ✓ |  |

</details>

<details>
<summary><b>Ubiquiti</b> — 8</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| EdgeRouter | 2048 |  |  |
| EdgeRouter 4 | 1024 |  |  |
| EdgeRouter 6P | 1024 |  |  |
| EdgeRouter Lite | 512 |  |  |
| EdgeRouter X | 256 | ✓ |  |
| EdgeRouter X SFP | 256 | ✓ |  |
| UniFi Security Gateway | 512 |  |  |
| UniFi U6 Long-Range v1 / v2 / v3 | 1008 | ✓ |  |

</details>

<details>
<summary><b>UniElec</b> — 4</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| U7621-01 16M | 256 | ✓ | после включения нужен интернет |
| U7621-06 16M / 32M | 256 | ✓ | после включения нужен интернет |
| U7621-06 64M | 512 | ✓ |  |
| U7623-02 eMMC/512MiB RAM (legacy image) | 512 | ✓ |  |

</details>

<details>
<summary><b>WAVLINK</b> — 5</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| WL-WN536AX6 Rev a | 512 | ✓ |  |
| WL-WN551X3 | 256 | ✓ |  |
| WL-WN586X3 | 256 | ✓ | после включения нужен интернет |
| WL-WN586X3B | 256 | ✓ |  |
| WL-WNT100X3 | 512 | ✓ |  |

</details>

<details>
<summary><b>Xiaomi</b> — 11</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| AX3600 | 512 | ✓ |  |
| AX9000 | 1024 | ✓ |  |
| Mi Router 3 Pro | 512 | ✓ |  |
| Mi Router 3G | 256 | ✓ |  |
| Mi Router AX3000T | 256 | ✓ |  |
| Mi Router CR6606 | 256 | ✓ |  |
| Mi Router CR6608 | 256 | ✓ |  |
| Mi Router CR6609 | 256 | ✓ |  |
| Mi Router WR30U | 256 | ✓ |  |
| Redmi Router AX6000 | 512 | ✓ |  |
| Redmi Router AX6S | 256 | ✓ | работает у клиента |

</details>

<details>
<summary><b>Zbtlink</b> — 13</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| ZBT-WE1326 | 512 | ✓ | после включения нужен интернет |
| ZBT-WG1602 16M | 256 | ✓ | после включения нужен интернет |
| ZBT-WG1608 16M | 256 | ✓ | после включения нужен интернет |
| ZBT-WG1608 32M | 512 | ✓ | после включения нужен интернет |
| ZBT-WG2626 | 512 | ✓ | после включения нужен интернет |
| ZBT-WG3526 16M / 32M | 512 | ✓ | после включения нужен интернет |
| ZBT-Z800AX | 1024 | ✓ |  |
| ZBT-Z8102AX | 1024 | ✓ |  |
| ZBT-Z8102AX-V2 | 1024 | ✓ |  |
| ZBT-Z8103AX | 256 | ✓ |  |
| ZBT-Z8103AX-C | 256 | ✓ |  |
| ZBT-Z8106AX-S | 256 | ✓ |  |
| ZBT-Z8106AX-T | 256 | ✓ |  |

</details>

<details>
<summary><b>ZTE</b> — 7</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| MF18A | 256 | ✓ |  |
| MF282Plus | 256 | ✓ |  |
| MF286D | 256 | ✓ |  |
| MF287 | 256 | ✓ |  |
| MF287Plus | 256 | ✓ |  |
| MF287Pro | 256 | ✓ |  |
| MF289F | 256 | ✓ |  |

</details>

<details>
<summary><b>Zyxel</b> — 12</summary>

| Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|
| EMG2926-Q10A | 256 | ✓ |  |
| EX5601-T0 | 1024 | ✓ |  |
| EX5700 (Telenor) | 1024 | ✓ |  |
| LTE3301-PLUS | 256 | ✓ |  |
| LTE5398-M904 | 256 | ✓ |  |
| LTE7490-M904 | 256 | ✓ |  |
| NBG6617 | 256 |  |  |
| NBG6716 | 256 | ✓ |  |
| NBG6817 | 512 | ✓ |  |
| NR7101 | 256 | ✓ |  |
| WSM20 | 256 | ✓ |  |
| WX5600-T0 | 512 | ✓ |  |

</details>

<details>
<summary><b>Другие производители</b> — 126</summary>

| Производитель | Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|---|
| ABT | ASR3000 | 256 | ✓ |  |
| ADSLR | G7 | 256 | ✓ | после включения нужен интернет |
| Airtel | AirFiber AAP4221ZY | 512 | ✓ |  |
| Arcadyan | AW1000 | 1024 |  |  |
| Arcadyan | Mozart | 4096 | ✓ |  |
| Arris | TR4400 v2 | 512 | ✓ |  |
| Aruba | AP-325 | 512 | ✓ |  |
| Askey | RT4230W REV6 | 1024 | ✓ |  |
| ASRock | G10 | 512 | ✓ |  |
| Bananapi | BPi-R3 Mini | 2048 | ✓ |  |
| Bazis | AX3000WM | 256 | ✓ |  |
| Belkin | RT1800 | 256 |  |  |
| Cell C | RTL30VW | 256 | ✓ |  |
| Cetron | CT3003 | 256 | ✓ |  |
| Cisco Systems | ON100 | 512 |  |  |
| Cisco Viptela | vEdge 1000 | 4096 |  |  |
| CMCC | A10 | 256 | ✓ |  |
| CMCC | RAX3000M | 512 | ✓ |  |
| COMFAST | CF-WR632AX | 512 | ✓ |  |
| COMFAST | CF-WR650AC v2 | 256 | ✓ | после включения нужен интернет |
| Confiabits | MT7981 | 256 | ✓ |  |
| CreativeBox | v1 | 512 | ✓ | после включения нужен интернет |
| CreatLentem | CLT-R30B1 112M | 256 | ✓ |  |
| CZ.NIC | Turris MOX | 512 |  |  |
| CZ.NIC | Turris Omnia | 2048 | ✓ |  |
| D-Team | Newifi D2 | 512 | ✓ | после включения нужен интернет |
| DNA | Valokuitu Plus EX400 | 256 | ✓ |  |
| DomyWifi | DW33D | 256 | ✓ |  |
| Dual-Q | H721 | 256 | ✓ | после включения нужен интернет |
| Dynalink | DL-WRX36 | 1024 |  |  |
| Edimax | Gemini AC2600 RG21S | 256 | ✓ | после включения нужен интернет |
| Edimax | RA21S | 256 | ✓ | после включения нужен интернет |
| EDUP | EP-RT2960S | 256 | ✓ |  |
| EDUP | EP-RT2983 | 256 | ✓ |  |
| Endian | 4i Edge 200 | 512 |  |  |
| EnGenius | EPG5000 | 256 | ✓ | после включения нужен интернет |
| EnGenius | ESR1750 | 256 | ✓ | после включения нужен интернет |
| Etisalat | S3 | 256 | ✓ | после включения нужен интернет |
| Extreme Networks | WS-AP3805i | 256 | ✓ | после включения нужен интернет |
| Firefly | FireWRT | 512 | ✓ | после включения нужен интернет |
| GatoNetworks | gdsp | 256 | ✓ | после включения нужен интернет |
| GeHua | GHL-R-001 | 512 | ✓ | после включения нужен интернет |
| Genexis | Pulse EX400 | 256 | ✓ |  |
| Globitel | BT-R320 | 1024 | ✓ |  |
| Google | WiFi (Gale) | 512 | ✓ |  |
| Haier | HAR-20S2U1 | 256 | ✓ |  |
| Hanyang | CJ-Hello HYC-G920 | 256 | ✓ | после включения нужен интернет |
| HiLink | HLK-7621A evaluation board | 256 | ✓ | после включения нужен интернет |
| HINLINK | H28K | 4096 |  |  |
| Hiveton | H5000M | 1024 | ✓ |  |
| HiWiFi | HC5962 | 256 | ✓ | после включения нужен интернет |
| I-O DATA | WN-DEAX1800GR | 256 | ✓ |  |
| iEi | Puzzle-M901 | 4096 |  |  |
| iEi | Puzzle-M902 | 4096 |  |  |
| IIJ | SA-W2 | 256 | ✓ | после включения нужен интернет |
| Imou | HX21 | 256 | ✓ |  |
| Iomega | Iconnect | 256 |  |  |
| Itus Networks | Shield Router | 1024 |  |  |
| JD-Cloud | RE-CP-02 | 512 | ✓ | после включения нужен интернет |
| JDCloud | RE-CP-03 | 1024 | ✓ |  |
| JDCloud | RE-SP-01B | 512 | ✓ | после включения нужен интернет |
| JioRouter | AX6000 JIDU6101 / JIDU6J01 | 512 | ✓ |  |
| Konka | KOMI A31 | 256 | ✓ |  |
| Lenovo | Newifi D1 | 256 | ✓ | после включения нужен интернет |
| Lenovo | Y1S | 256 | ✓ | после включения нужен интернет |
| Livinet | Li320 | 512 | ✓ |  |
| Lunzn | FastRhino R66S | 2048 |  |  |
| MediaTek | MT7987A rfb | 256 | ✓ |  |
| MobiPromo | CM520-79F | 512 | ✓ |  |
| MoFi Network | MOFI5500-5GXeLTE | 512 | ✓ | после включения нужен интернет |
| MQmaker | WiTi | 512 | ✓ | после включения нужен интернет |
| NEC | Aterm WG2600HP | 512 | ✓ |  |
| NEC Platforms | Aterm WG2600HP3 | 512 | ✓ |  |
| Netcore | N60 | 256 | ✓ |  |
| Netcore | N60 Pro | 512 | ✓ |  |
| Netcraze | NC-1812 | 1024 |  |  |
| Nokia | EA0326GMP | 256 | ✓ |  |
| NRadio | C8-668GL | 1024 | ✓ |  |
| NXP | LS1021A-IoT SD Card Boot | 1024 |  |  |
| OpenFi | 5Pro | 256 | ✓ |  |
| OpenFi | 6C | 1024 | ✓ |  |
| P&W | R619AC 128M NAND / 64M NAND | 512 | ✓ |  |
| Pakedge | WR-1 | 256 | ✓ | после включения нужен интернет |
| PandoraBox | PBR-M1 | 512 | ✓ | после включения нужен интернет |
| Planex | VR500 | 256 | ✓ |  |
| Plat'Home | OpenBlocks AX3 4 ports | 1024 |  |  |
| prpl Foundation | Haze | 2048 |  |  |
| Qihoo | 360T7 | 256 | ✓ |  |
| QNAP | 301w | 1024 |  |  |
| Qualcomm | AP148 standard | 512 | ✓ |  |
| Qualcomm | AP161 | 512 | ✓ |  |
| Qxwlan | E2600AC C1 / C2 | 256 | ✓ |  |
| Radxa | E20C | 1024 |  |  |
| RAISECOM | MSG1500 X.00 | 256 | ✓ |  |
| Redmi | AX6 | 512 | ✓ |  |
| reyee | AX3200 E5 | 256 |  |  |
| RIPE | Atlas v5 | 512 |  |  |
| Rostelecom | RT-FE-1A | 256 | ✓ | после включения нужен интернет |
| Rostelecom | RT-SF-1 | 256 | ✓ | после включения нужен интернет |
| Ruijie | RG-EW3200GX PRO | 256 | ✓ |  |
| Ruijie | RG-X60 Pro | 512 | ✓ |  |
| SIM | SIMAX1800T | 256 | ✓ |  |
| SIM | SIMAX1800U | 256 | ✓ |  |
| Sinovoip | Bananapi-R2 Pro | 2048 |  |  |
| SmartRG | SR400ac | 256 | ✓ |  |
| SolidRun | ClearFog Base | 1024 |  |  |
| SolidRun | ClearFog Pro | 1024 |  |  |
| Spectrum | SAX1V1K | 2048 |  |  |
| Telco Electronics | X1 | 256 | ✓ | после включения нужен интернет |
| Teltonika | RUTC50 | 512 | ✓ |  |
| Teltonika | RUTX50 | 256 | ✓ |  |
| Tenbay | T-MB5EU-V01 | 256 | ✓ | после включения нужен интернет |
| Tenbay | WR3000K | 512 | ✓ |  |
| Teralink | TL3020 256mb | 256 | ✓ |  |
| TOZED | ZLT S12 PRO | 256 | ✓ | после включения нужен интернет |
| Trendnet | TEW-823DRU v1.0R | 256 | ✓ | после включения нужен интернет |
| Unielec | U7981-01 (EMMC) | 256 | ✓ |  |
| WeVO | 11AC NAS Router | 256 | ✓ | после включения нужен интернет |
| XiaoYu | XY-C5 | 512 | ✓ | после включения нужен интернет |
| Xunlong | Orange Pi R1 Plus | 1024 |  |  |
| Xunlong | Orange Pi R1 Plus LTS | 1024 |  |  |
| Youku | YK-L2 | 256 | ✓ | после включения нужен интернет |
| YunCore | G720 | 256 | ✓ | после включения нужен интернет |
| YYeTs | LE1 | 512 | ✓ | после включения нужен интернет |
| Z-ROUTER | ZR-2660 | 256 | ✓ |  |
| ZYXEL | NBG7815 | 1024 | ✓ |  |

</details>

<details>
<summary><b>Одноплатные компьютеры</b> — 133</summary>

Raspberry Pi, NanoPi, Banana Pi, Orange Pi и другие платы с OpenWrt.

| Производитель | Модель | Память, МБ | Стенд | Примечание |
|---|---|---|---|---|
| 8devices | Habanero DVK | 512 | ✓ | после включения нужен интернет |
| 8devices | Jalapeno | 256 | ✓ |  |
| AsiaRF | AP7621-004 v3 | 512 | ✓ | после включения нужен интернет |
| Avnet | ZedBoard | 512 | ✓ |  |
| Bananapi | BPi-R3 | 2048 | ✓ |  |
| Bananapi | BPi-R4 | 4096 | ✓ |  |
| Bananapi | BPi-R4 2.5GE | 4096 | ✓ |  |
| Bananapi | BPi-R4 Lite | 2048 | ✓ |  |
| Bananapi | BPi-R64 | 1024 | ✓ |  |
| BeagleBoard.org | OMAP3 TI beagleboard | 256 |  |  |
| Compex | WPQ864 | 1024 | ✓ |  |
| Compex | WPQ873 | 512 |  |  |
| CompuLab | TrimSlice | 1024 | ✓ |  |
| Cubietech | Cubieboard | 1024 | ✓ |  |
| Cubietech | Cubieboard2 | 1024 | ✓ |  |
| Cubietech | Cubietruck | 2048 |  |  |
| Digilent | Zybo | 512 |  |  |
| Digilent | Zybo Z7 | 1024 |  |  |
| Firefly | ROC-RK3328-CC | 2048 | ✓ |  |
| FriendlyARM | NanoPC T4 | 4096 | ✓ |  |
| FriendlyARM | NanoPi M1 Plus | 1024 | ✓ |  |
| FriendlyARM | NanoPi NEO | 512 | ✓ |  |
| FriendlyARM | NanoPi NEO Air | 512 | ✓ |  |
| FriendlyARM | NanoPi NEO2 | 1024 | ✓ |  |
| FriendlyARM | NanoPi R1 | 1024 | ✓ |  |
| FriendlyARM | Nanopi R1S H5 | 512 | ✓ |  |
| FriendlyARM | NanoPi R3S | 2048 | ✓ |  |
| FriendlyARM | NanoPi R4S 4GB LPDDR4 | 4096 | ✓ |  |
| FriendlyARM | NanoPi R4S Enterprise Edition 4GB LPDDR4 | 4096 | ✓ |  |
| FriendlyARM | NanoPi R5S | 4096 | ✓ |  |
| FriendlyARM | NanoPi R76S | 4096 | ✓ |  |
| FriendlyARM | ZeroPi | 512 | ✓ |  |
| Gateworks | i.MX8M Venice | 4096 |  |  |
| Globalscale | Mirabox | 1024 | ✓ |  |
| Globalscale | MOCHAbin | 4096 |  |  |
| HAOYU Electronics | MarsBoard A10 | 1024 |  |  |
| Imagination Technologies | Creator Ci40 (VL-62899) | 256 | ✓ |  |
| Lamobo | Lamobo R1 | 1024 |  |  |
| LeMaker | Banana Pi | 1024 |  |  |
| LeMaker | Banana Pro | 1024 |  |  |
| Libre Computer | ALL-H3-CC H5 | 2048 |  |  |
| LinkEase | EasePi R1 | 4096 |  |  |
| LinkSprite | pcDuino | 1024 |  |  |
| LinkSprite | pcDuino3 | 1024 |  |  |
| LinkSprite | pcDuino3 Nano | 1024 |  |  |
| Marvell | Armada 370 Development Board (DB-88F6710-BP-DDR3) | 1024 |  |  |
| Marvell | Armada 370 RD (RD-88F6710-A1) | 512 |  |  |
| Marvell | Armada 3720 Development Board (DB-88F3720-DDR3) | 512 |  |  |
| Marvell | Armada 385 Development Board AP (DB-88F6820-AP) | 2048 |  |  |
| Marvell | Armada 388 RD (RD-88F6820-AP) | 256 |  |  |
| Marvell | Armada 7040 Development Board | 4096 |  |  |
| Marvell | Armada XP Development Board (DB-78460-BP) | 2048 |  |  |
| Marvell | ESPRESSObin Ultra | 1024 |  |  |
| MediaTek | MT7981 rfb | 256 | ✓ |  |
| Merrii | Hummingbird | 1024 |  |  |
| Methode | eDPU | 512 | ✓ |  |
| Methode | micro-DPU (uDPU) | 512 | ✓ |  |
| Microchip | SAM9X60-EK | 512 |  |  |
| Microchip | SAMA5D2 ICP | 512 |  |  |
| Microchip | SAMA5D2 PTC Ek | 512 |  |  |
| Microchip | SAMA5D2 Xplained | 512 |  |  |
| Microchip | SAMA5D27 WSOM1 Ek | 256 |  |  |
| Microchip | SAMA5D3 Xplained | 256 |  |  |
| Microchip | SAMA5D4 Xplained | 512 |  |  |
| Microchip | SAMA7G5-EK | 512 |  |  |
| MikroTik | RouterBOARD M11G | 256 | ✓ | после включения нужен интернет |
| MikroTik | RouterBOARD M33G | 256 | ✓ | после включения нужен интернет |
| NXP | FRDM-LS1012A | 512 | ✓ |  |
| NXP | FRWY-LS1012A | 512 | ✓ |  |
| NXP | LS1012A-RDB | 1024 | ✓ |  |
| NXP | TWR-LS1021A SD Card Boot | 1024 | ✓ |  |
| Olimex | A10-OLinuXino-LIME | 512 |  |  |
| Olimex | A13-OLinuXino | 512 |  |  |
| Olimex | A20-OLinuXino-LIME | 512 |  |  |
| Olimex | A20-OLinuXino-LIME2 eMMC | 1024 |  |  |
| Olimex | A20-OLinuXino-MICRO | 1024 |  |  |
| Olimex | A64-Olinuxino eMMC | 1024 |  |  |
| Olimex | A64-Olinuxino | 2048 |  |  |
| OpenEmbed | SOM7981 | 512 | ✓ |  |
| OpenWrt | One | 1024 | ✓ |  |
| PandaBoard.org | OMAP4 TI pandaboard | 1024 |  |  |
| Pine64 | Pine64+ | 1024 |  |  |
| Pine64 | Rock64 | 1024 |  |  |
| Pine64 | RockPro64 | 4096 |  |  |
| Pine64 | SoPine | 2048 |  |  |
| Radxa | CM3 IO | 2048 |  |  |
| Radxa | E25 | 2048 |  |  |
| Radxa | E52C | 2048 |  |  |
| Radxa | ROCK 2A | 1024 |  |  |
| Radxa | ROCK 2F | 1024 |  |  |
| Radxa | ROCK 3A | 4096 |  |  |
| Radxa | ROCK 3B | 2048 |  |  |
| Radxa | ROCK 3C | 2048 |  |  |
| Radxa | ROCK 4C+ | 4096 |  |  |
| Radxa | ROCK 4D | 2048 |  |  |
| Radxa | ROCK 4SE | 4096 |  |  |
| Radxa | ROCK 5B+ | 4096 |  |  |
| Radxa | ROCK Pi E | 1024 |  |  |
| Radxa | ROCK Pi E v3.0 | 512 |  |  |
| Radxa | ROCK Pi S | 256 |  |  |
| Radxa | ZERO 3E | 2048 |  |  |
| Radxa | ZERO 3W | 2048 |  |  |
| Raspberry Pi | 2B/2B 1.2 (32bit) | 1024 | ✓ |  |
| Raspberry Pi | 3A+/3B/3B+/CM3/Zero2/Zero2W (64bit) | 1024 | ✓ |  |
| Raspberry Pi | 4B/400/CM4 (64bit) | 2048 | ✓ |  |
| Raspberry Pi | 5/500/CM5 | 4096 | ✓ |  |
| Raspberry Pi | A/A+/B/B+/CM/Zero/ZeroW | 512 |  |  |
| Sinovoip | Banana Pi M2 Berry | 1024 |  |  |
| Sinovoip | Banana Pi M2 Ultra | 2048 |  |  |
| Sinovoip | Banana Pi M2+ | 1024 |  |  |
| Sinovoip | Banana Pi M3 | 2048 |  |  |
| Sinovoip | Banana Pi P2 Zero | 512 |  |  |
| SolidRun | ClearFog Pro | 4096 |  |  |
| SolidRun | MACCHIATObin Double Shot / Single Shot | 4096 |  |  |
| STMicroelectronics | STM32MP135F-DK | 512 |  |  |
| STMicroelectronics | STM32MP157C-DK2 SCMI | 512 |  |  |
| TechNexion | PICO-PI-IMX7D | 512 | ✓ |  |
| Texas Instruments | AM335x BeagleBone Black | 512 | ✓ |  |
| Texas Instruments | AM335x EVM | 256 |  |  |
| Toradex | Apalis family | 1024 | ✓ |  |
| Wallys | DR40X9 | 512 | ✓ |  |
| WRTnode | WRTnode 2P | 256 | ✓ | после включения нужен интернет |
| WRTnode | WRTnode 2R | 256 | ✓ | после включения нужен интернет |
| Xilinx | ZC702 | 1024 |  |  |
| Xunlong | Orange Pi 2 | 1024 |  |  |
| Xunlong | Orange Pi One | 512 |  |  |
| Xunlong | Orange Pi One Plus | 1024 |  |  |
| Xunlong | Orange Pi PC | 1024 |  |  |
| Xunlong | Orange Pi PC 2 | 1024 |  |  |
| Xunlong | Orange Pi Plus | 1024 |  |  |
| Xunlong | Orange Pi Zero | 256 |  |  |
| Xunlong | Orange Pi Zero 2 | 1024 |  |  |
| Xunlong | Orange Pi Zero 2W | 1024 |  |  |

</details>
