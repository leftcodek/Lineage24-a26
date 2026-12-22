<div align="center">
  <img src="assets/banner.svg" alt="LineageOS 24.0 × BlueOS 1.1 для Samsung Galaxy A26 (a26x)" width="100%" />

  <br/><br/>

  [English](README.md) · **Русский**

  <br/>

  [![Android 17](https://img.shields.io/badge/Android-17-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/leftcodek/Lineage24-a26/releases)
  [![LineageOS 24.0](https://img.shields.io/badge/LineageOS-24.0-167C80?style=for-the-badge&logo=lineageos&logoColor=white)](https://github.com/leftcodek/Lineage24-a26/releases)
  [![BlueOS 1.1](https://img.shields.io/badge/BlueOS-1.1-22D3EE?style=for-the-badge&logoColor=0b1120)](https://github.com/m89wppy/BlueOS)
  [![Device](https://img.shields.io/badge/Device-a26x%20(SM--A266B)-334155?style=for-the-badge)](https://github.com/leftcodek/Lineage24-a26)
  [![Latest Release](https://img.shields.io/github/v/release/leftcodek/Lineage24-a26?style=for-the-badge&label=Release&color=3B82F6)](https://github.com/leftcodek/Lineage24-a26/releases/latest)
  [![Downloads](https://img.shields.io/github/downloads/leftcodek/Lineage24-a26/total?style=for-the-badge&color=6366F1)](https://github.com/leftcodek/Lineage24-a26/releases)

  <p>Неофициальные сборки <strong>LineageOS 24.0</strong> и <strong>BlueOS 1.1</strong> для <strong>Samsung Galaxy A26 5G (SM-A266B / <code>a26x</code>)</strong>.</p>

  [Релизы](https://github.com/leftcodek/Lineage24-a26/releases) · [Установка](#-установка) · [Характеристики](#-характеристики-устройства) · [Сообщить о баге](https://github.com/leftcodek/Lineage24-a26/issues/new?template=bug_report.md)
</div>

---

> [!WARNING]
> **Всё делаете на свой страх и риск.** Перед прошивкой убедитесь, что загрузчик разблокирован, и сделайте резервную копию важных данных. Сборки неофициальные, без каких-либо гарантий.

## 📦 Доступные сборки

| Прошивка | База | Вариант | Префикс тега | Описание |
| --- | --- | --- | --- | --- |
| **LineageOS 24.0** | Android 17 (`lineage-24.0`) | `userdebug` | `lineage24-a26x-*` | Чистая базовая сборка LineageOS |
| **BlueOS 1.1** | LineageOS 24.0 + [`m89wppy/BlueOS`](https://github.com/m89wppy/BlueOS) | `userdebug` | `blueos1.1-a26x-*` | Поверх проверенного дерева LineageOS |

В каждом релизе:
- Recovery ZIP (`lineage-*.zip` или `BlueOS-*.zip`)
- Образы разделов (при наличии): `boot.img`, `init_boot.img`, `vendor_boot.img`, `recovery.img`
- `SHA256SUMS.txt` для проверки целостности

> [!NOTE]
> У GitHub Releases лимит **2 GiB** на один файл. Если ZIP больше 1900 MiB, он автоматически режется на `.part00`, `.part01` и т. д. Собрать обратно перед прошивкой:
> ```bash
> cat <rom>.zip.part* > <rom>.zip
> sha256sum -c SHA256SUMS.txt
> ```

## 📱 Характеристики устройства

| Параметр | Значение |
| --- | --- |
| **Устройство** | Samsung Galaxy A26 5G |
| **Модель** | `SM-A266B` |
| **Кодовое имя** | `a26x` |
| **Платформа** | `erd8835` |
| **Архитектура** | `arm64` (`armv8-a`, runtime `cortex-a78`) |
| **Header boot / init_boot** | `v4` |

## 📲 Установка

### Первая установка (со стока или другой прошивки)
1. Скачай ZIP и `recovery.img` (а также `boot.img` / `init_boot.img` / `vendor_boot.img`, если нужны) из раздела [Releases](https://github.com/leftcodek/Lineage24-a26/releases).
2. Проверь контрольные суммы:
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
3. Загрузись в recovery от этой же сборки.
4. Выполни **Factory reset → Format data/factory reset**.
5. Выбери **Apply update → Apply from ADB** и прошей:
   ```bash
   adb sideload <rom>.zip
   ```
6. Перезагрузись в систему.

### Обновление
- Новая сборка **той же прошивки** с **теми же ключами подписи** ставится поверх через `adb sideload` без сброса данных.
- Переход между **LineageOS** и **BlueOS** (или смена ключей) требует сброса данных.

## 🛠 Информация о сборке

| Пункт | Значение |
| --- | --- |
| **Таргет** | `lineage_a26x-userdebug` |
| **Мейнтейнер** | `leftcodek` |
| **Device tree** | `device/samsung/a26x` @ `4185b30` |
| **Vendor tree** | `vendor/samsung/a26x` @ `bb39978` |
| **Исходники BlueOS** | [`m89wppy/BlueOS`](https://github.com/m89wppy/BlueOS) |

## 🙏 Благодарности

- **[LineageOS](https://lineageos.org/)** — базовая ОС и сборочная система
- **[BlueOS (`m89wppy/BlueOS`)](https://github.com/m89wppy/BlueOS)** — патчи, интерфейс, виджеты и конфиги BlueOS
- **[@leftcodek](https://github.com/leftcodek)** — сборки и релизы для `a26x`

---

<div align="center">
  <sub>Неофициальные сборки для Samsung Galaxy A26 5G (<code>a26x</code>) · Не связано с Samsung или LineageOS.</sub>
</div>
