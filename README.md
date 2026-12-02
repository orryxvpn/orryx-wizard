# ORRYX Wizard

Приложение для Windows и macOS, которое само настраивает VPN [ORRYX](https://orryx.org) на домашнем роутере. После настройки VPN работает на всех устройствах дома — телевизоре, приставке, телефонах — без приложений на каждом.

## Скачать

| Система | Скачать |
|---|---|
| macOS 13+ · версия 0.13.2 | [![Apple Silicon](https://img.shields.io/badge/Apple_Silicon-Скачать-147d58?style=for-the-badge)](https://github.com/orryxvpn/orryx-wizard/releases/download/v0.13.2/ORRYX-Wizard-0.13.2-macos-arm64.dmg) [![Intel](https://img.shields.io/badge/Intel-Скачать-147d58?style=for-the-badge)](https://github.com/orryxvpn/orryx-wizard/releases/download/v0.13.2/ORRYX-Wizard-0.13.2-macos-x86_64.dmg) |
| Windows x64 | [![Установщик x64](https://img.shields.io/badge/Установщик_x64-Скачать-147d58?style=for-the-badge)](https://github.com/orryxvpn/orryx-wizard/releases/download/v0.15.0/ORRYX-Wizard-0.15.0-windows-x64-setup.exe) [![Portable x64](https://img.shields.io/badge/Portable_x64-Скачать-147d58?style=for-the-badge)](https://github.com/orryxvpn/orryx-wizard/releases/download/v0.15.0/ORRYX-Wizard-0.15.0-windows-x64-portable.zip) |
| Windows 11 ARM64 · экспериментальная | [![Установщик ARM64](https://img.shields.io/badge/Установщик_ARM64-Скачать-147d58?style=for-the-badge)](https://github.com/orryxvpn/orryx-wizard/releases/download/v0.15.0/ORRYX-Wizard-0.15.0-windows-arm64-setup.exe) [![Portable ARM64](https://img.shields.io/badge/Portable_ARM64-Скачать-147d58?style=for-the-badge)](https://github.com/orryxvpn/orryx-wizard/releases/download/v0.15.0/ORRYX-Wizard-0.15.0-windows-arm64-portable.zip) |

[Все выпуски и история изменений](https://github.com/orryxvpn/orryx-wizard/releases)

На macOS перетащите приложение в «Программы». Если система не даёт его открыть: «Системные настройки» → «Конфиденциальность и безопасность» → «Всё равно открыть». Разрешите доступ к локальной сети, иначе Wizard не увидит роутер.

## Как это работает

1. Подключите компьютер к домашнему роутеру по Wi-Fi или кабелю и запустите Wizard.
2. Нажмите «Авторизоваться» и войдите в личный кабинет ORRYX. Можно вместо этого вставить ссылку подписки.
3. Wizard найдёт роутер, определит модель и прошивку и проверит, хватает ли памяти.
4. Введите пароль администратора роутера и выберите папку для резервной копии его настроек.
5. Дождитесь конца настройки. Wizard покажет, как подключиться, и откроет панель управления.

## Какие роутеры подходят

- **Keenetic и Netcraze** с USB-портом — на заводской прошивке, нужна флешка.
- **MikroTik** на RouterOS 7.25+ с процессором ARM или ARM64 и памятью от 256 МБ (hAP ax², ax³, ac³, RB5009, L009, hEX refresh и другие) — на заводской прошивке. Пока только в версии для Windows.
- **Xiaomi Redmi AX1800 (RA71)** — на заводской прошивке.
- **GL.iNet** — на заводской прошивке 4.x.
- **272 модели домашних роутеров с OpenWrt 21.02 и новее**: ASUS, TP-Link, Xiaomi, Cudy, Netgear, Linksys, D-Link, Zyxel и другие.

Полный список по производителям — в [ROUTERS.md](ROUTERS.md).

Роутеру нужно от 256 МБ оперативной памяти. MikroTik на процессорах MIPS (hAP ac, hAP ac lite, hEX) не подходят: в RouterOS для них нет контейнеров. В заводских прошивках TP-Link, ASUS, Cudy, D-Link и в mesh-системах Deco нужного VPN-клиента нет: такой роутер подойдёт только с OpenWrt. Если модель не подходит, Wizard скажет об этом и назовёт причину до любых изменений.

## Безопасность

- До первого изменения Wizard сохраняет резервную копию настроек роутера в выбранную папку, по умолчанию на рабочий стол. Шаг можно пропустить; если копия выбрана, но не сохранилась, настройка не начнётся.
- Если настройка не удалась, Wizard возвращает роутер в прежнее состояние.
- Установленное можно полностью удалить тем же приложением.

## Панель управления

После настройки в домашней сети доступна панель ORRYX: графики трафика и соединений, выбор сервера, проверка задержки, смена ссылки подписки. Там же виден срок подписки и есть кнопка «Продлить». Адрес и пароль панели Wizard покажет в конце настройки.

## Что Wizard отправляет

Wizard отправляет на wizard.orryx.org отчёт об установке: модель и прошивку роутера, пройденные шаги и текст ошибки, а также анонимные отметки о том, до какого шага дошла настройка. По коду отчёта вида W-XXXXXX поддержка находит причину сбоя. Пароли, ссылки подписки, внешние IP- и MAC-адреса не отправляются.

Отключить отчёты: меню «…» → «Отправлять отчёты об установке».

## Обновления

Wizard сам проверяет новые выпуски. Кнопка «Обновить» скачивает выпуск, устанавливает его и перезапускает приложение.

## Поддержка

[Личный кабинет](https://app.orryx.org) · [Написать в поддержку](https://app.orryx.org/#/support-chat/new) · [Лицензия](LICENSE.txt) · [Сторонние компоненты](THIRD-PARTY.md)
