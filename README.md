# eblan4iki — кастомизация Windows через Windhawk

Пошаговая инструкция, чтобы повторить **мой** десктоп на Windows 11: плавающая «стеклянная» панель задач в стиле macOS, полупрозрачный Пуск / центр уведомлений / проводник, компактный трей и умное автоскрытие панели.

Все готовые значения лежат в [`configs/windhawk/`](configs/windhawk/).

## Что получится в итоге

| Область | Эффект |
|---------|--------|
| **Панель задач** | Две «капсулы» по центру: приложения слева, системный трей справа; размытие, скругления, точка под активным окном вместо полоски |
| **Поведение панели** | Скрывается только когда окно перекрывает панель или развёрнуто на весь экран |
| **Размер** | Высота 60 px, иконки 20 px, плотная сетка иконок в трее |
| **Трей** | Скрыты батарея, микрофон, геолокация, Recall, языковая панель, колокольчик уведомлений; остаются сеть и громкость |
| **Проводник** | Тема **Translucent Explorer11** |
| **Пуск** | Тема **TranslucentStartMenu**, отключён новый layout |
| **Уведомления** | Тема **TranslucentShell** |

> **Важно:** моды с пометкой *Windows 11 only* рассчитаны на Windows 11 (22H2+). На Windows 10 часть пунктов не заработает.

---

## 1. Установка Windhawk

1. Скачай установщик с официального сайта: **[windhawk.net](https://windhawk.net/)**  
   Альтернатива: [релизы на GitHub](https://github.com/ramensoftware/windhawk/releases).
2. Установи программу (нужны права администратора — Windhawk внедряется в системные процессы).
3. После установки Windhawk должен **запускаться вместе с Windows** (проверь в **Параметры → О программе** или в настройках автозагрузки).
4. В трее появится иконка Windhawk; из неё или из меню «Пуск» открой главное окно.

### Первый запуск

- Разреши UAC, если спросит.
- На вкладке **Главная** позже появятся установленные моды с переключателями вкл/выкл.
- Вкладка **Поиск** — каталог модификаций (mods).
- **Параметры** — язык интерфейса (можно русский), обновления, автозапуск.

---

## 2. Как устроен Windhawk (кратко)

```
Windhawk (служба)
    └── Мод (patch для конкретного .exe)
            └── Настройки (YAML в редакторе)
```

- Каждый **мод** патчит один или несколько процессов (`explorer.exe`, `StartMenuExperienceHost.exe` и т.д.).
- **Включение:** синий тумблер на карточке мода на вкладке «Главная».
- **Настройки:** открой мод → вкладка **«Настройки»** → вставь текст из репозитория → **«Сохранить настройки»**.
- Режим **Visual mode** — форма с полями; для наших конфигов удобнее **выключить** Visual mode и вставлять YAML целиком (как на скриншотах).
- После сохранения Explorer / Пуск обычно перезапускаются сами; если нет — перезапусти **Проводник** в диспетчере задач или перелогинься.

---

## 3. Порядок установки модов

Ставь и настраивай **в этом порядке** — так меньше конфликтов на панели задач:

| № | Мод в Windhawk | ID / ссылка | Файл настроек |
|---|----------------|-------------|---------------|
| 1 | Taskbar auto-hide when maximized | [taskbar-auto-hide-when-maximized](https://windhawk.net/mods/taskbar-auto-hide-when-maximized) | [`taskbar-auto-hide-when-maximized.yaml`](configs/windhawk/taskbar-auto-hide-when-maximized.yaml) |
| 2 | Taskbar height and icon size | [taskbar-icon-size](https://windhawk.net/mods/taskbar-icon-size) | [`taskbar-icon-size.yaml`](configs/windhawk/taskbar-icon-size.yaml) |
| 3 | Taskbar tray icon spacing and grid | [taskbar-notification-icon-spacing](https://windhawk.net/mods/taskbar-notification-icon-spacing) | [`taskbar-notification-icon-spacing.yaml`](configs/windhawk/taskbar-notification-icon-spacing.yaml) |
| 4 | Taskbar tray system icon tweaks | [taskbar-tray-system-icon-tweaks](https://windhawk.net/mods/taskbar-tray-system-icon-tweaks) | [`taskbar-tray-system-icon-tweaks.yaml`](configs/windhawk/taskbar-tray-system-icon-tweaks.yaml) |
| 5 | Windows 11 Taskbar Styler | [windows-11-taskbar-styler](https://windhawk.net/mods/windows-11-taskbar-styler) | [`windows-11-taskbar-styler-mac-glass.yaml`](configs/windhawk/windows-11-taskbar-styler-mac-glass.yaml) |
| 6 | Windows 11 File Explorer Styler | [windows-11-file-explorer-styler](https://windhawk.net/mods/windows-11-file-explorer-styler) | [`windows-11-file-explorer-styler.yaml`](configs/windhawk/windows-11-file-explorer-styler.yaml) |
| 7 | Windows 11 Start Menu Styler | [windows-11-start-menu-styler](https://windhawk.net/mods/windows-11-start-menu-styler) | [`windows-11-start-menu-styler.yaml`](configs/windhawk/windows-11-start-menu-styler.yaml) |
| 8 | Windows 11 Notification Center Styler | [windows-11-notification-center-styler](https://windhawk.net/mods/windows-11-notification-center-styler) | [`windows-11-notification-center-styler.yaml`](configs/windhawk/windows-11-notification-center-styler.yaml) |

### Как поставить один мод

1. **Поиск** → введи название из таблицы (или открой ссылку `windhawk.net/mods/...`).
2. Нажми **Установить** / **Install**.
3. На **Главной** включи мод (тумблер).
4. Открой мод → **Настройки**.
5. Отключи **Visual mode**, если мешает вставить весь файл.
6. Удали содержимое редактора, вставь конфиг из `configs/windhawk/` (Ctrl+A в файле репозитория → Ctrl+C → в Windhawk).
7. **Сохранить настройки**.

### Визуально: что где в Windhawk

На **Главной** после установки все восемь модов должны быть **включены** (синий тумблер), как на скрине ниже.

![Windhawk — вкладка «Главная», установленные моды](assets/screenshots/windhawk/00-windhawk-home-installed-mods.png)

Для **каждого** мода открой карточку → вкладка **«Настройки»** → вставь YAML из `configs/windhawk/` (см. колонку «Скрин» в таблице). На скринах видно: открыт нужный мод, выбрана вкладка «Настройки», в редакторе — наши значения.

| Скрин | Мод | Файл конфига |
|-------|-----|--------------|
| [01](assets/screenshots/windhawk/01-taskbar-auto-hide-settings.png) | Taskbar auto-hide when maximized | `taskbar-auto-hide-when-maximized.yaml` |
| [02](assets/screenshots/windhawk/02-taskbar-icon-size-settings.png) | Taskbar height and icon size | `taskbar-icon-size.yaml` |
| [03](assets/screenshots/windhawk/03-taskbar-tray-spacing-settings.png) | Taskbar tray icon spacing and grid | `taskbar-notification-icon-spacing.yaml` |
| [04](assets/screenshots/windhawk/04-taskbar-tray-system-icons-settings.png) | Taskbar tray system icon tweaks | `taskbar-tray-system-icon-tweaks.yaml` |
| [08](assets/screenshots/windhawk/08-taskbar-styler-mac-glass-settings.png) | Windows 11 Taskbar Styler | `windows-11-taskbar-styler-mac-glass.yaml` |
| [05](assets/screenshots/windhawk/05-explorer-styler-settings.png) | Windows 11 File Explorer Styler | `windows-11-file-explorer-styler.yaml` |
| [07](assets/screenshots/windhawk/07-start-menu-styler-settings.png) | Windows 11 Start Menu Styler | `windows-11-start-menu-styler.yaml` |
| [06](assets/screenshots/windhawk/06-notification-center-styler-settings.png) | Windows 11 Notification Center Styler | `windows-11-notification-center-styler.yaml` |

---

## 4. Что делает каждая настройка

### 4.1 Taskbar auto-hide when maximized

**Зачем:** стандартное автоскрытие панели раздражает; здесь панель уезжает только когда мешает окну.

![Настройки мода — автоскрытие панели](assets/screenshots/windhawk/01-taskbar-auto-hide-settings.png)

| Параметр | Значение | Смысл |
|----------|----------|--------|
| `mode` | `intersected` | Скрывать, если окно **пересекает** область панели |
| `foregroundWindowOnly` | `1` | Учитывать только активное окно |
| `primaryMonitorOnly` | `0` | На всех мониторах |

---

### 4.2 Taskbar height and icon size

**Зачем:** выше панель и крупнее иконки — основа под «капсульный» вид.

![Настройки мода — высота панели и размер иконок](assets/screenshots/windhawk/02-taskbar-icon-size-settings.png)

| Параметр | Значение | Смысл |
|----------|----------|--------|
| `TaskbarHeight` | `60` | Высота панели |
| `IconSize` | `20` | Размер иконок на панели |
| `TaskbarButtonWidth` | `33` | Ширина кнопки приложения |
| `IconSizeSmall` / `TaskbarButtonWidthSmall` | `100` / `20` | Параметры уменьшенной панели |

---

### 4.3 Taskbar tray icon spacing and grid

**Зачем:** плотнее иконки в системном трее, без лишних промежутков.

![Настройки мода — отступы иконок в трее](assets/screenshots/windhawk/03-taskbar-tray-spacing-settings.png)

| Параметр | Значение | Смысл |
|----------|----------|--------|
| `notificationIconWidth` | `20` | Ширина ячейки иконки трея |
| `notificationIconRows` | `0` | Одна строка (без сетки по вертикали) |
| `gridArrangement` | `columnFirstBottomToTop` | Порядок в колонке |
| `overflowIconWidth` | `30` | Иконки в «переполнении» |
| `overflowIconsPerRow` | `5` | По 5 в ряд в overflow |

---

### 4.4 Taskbar tray system icon tweaks

**Зачем:** убрать лишний шум в трее — оставить только нужное.

![Настройки мода — системные иконки трея](assets/screenshots/windhawk/04-taskbar-tray-system-icons-settings.png)

| Параметр | Значение | Что сделано |
|----------|----------|-------------|
| `hideBatteryIcon` | `1` | Скрыта батарея |
| `hideMicrophoneIcon` | `1` | Скрыт микрофон |
| `hideGeolocationIcon` | `1` | Скрыта геолокация |
| `hideStudioEffectsIcon` | `1` | Скрыты студийные эффекты |
| `hideRecallIcon` | `1` | Скрыт Recall |
| `hideLanguageBar` | `1` | Скрыта языковая панель |
| `hideLanguageSupplementaryIcons` | `1` | Доп. языковые иконки |
| `hideBellIcon` | `always` | Всегда скрыт колокольчик уведомлений |
| `hideVolumeIcon` / `hideNetworkIcon` | `0` | **Видны** громкость и сеть |
| `showDesktopButtonWidth` | `12` | Узкая кнопка «Показать рабочий стол» (сама кнопка в стилере ещё скрывается) |

---

### 4.5 Windows 11 Taskbar Styler (свой пресет Mac Glass)

**Зачем:** главный визуальный эффект — две отдельные стеклянные капсулы по центру экрана.

Файл: [`windows-11-taskbar-styler-mac-glass.yaml`](configs/windhawk/windows-11-taskbar-styler-mac-glass.yaml)

![Настройки мода — Taskbar Styler, пресет Mac Glass](assets/screenshots/windhawk/08-taskbar-styler-mac-glass-settings.png)

**Константы стиля:**

| Имя | Назначение |
|-----|------------|
| `MacGlassBg` | Размытие Windhawk (`BlurAmount=28`) + тёмный тинт |
| `MacBorder` | Градиентная обводка «стекла» |
| `MacHoverBg` / `MacActiveBg` | Подсветка кнопок при наведении / нажатии |
| `MacDot` | Белая точка под активным приложением (вместо полоски) |
| `TaskbarFrameMaxWidth` | `1895` — макс. ширина блока с приложениями |

**Ключевые правки UI:**

- **`Taskbar.TaskbarFrame`** — колонка по центру сетки, ограничение ширины.
- **`Grid#RootGrid`** — левая капсула: отступы, скругление **21** слева, стекло и рамка; стандартная заливка Windows скрыта (`BackgroundFill` / `BackgroundStroke` → `Collapsed`).
- **Кнопки приложений** — скругление 14, hover-эффекты, индикатор запуска — круг 4×4.
- **`SystemTrayFrame` / `SystemTrayFrameGrid`** — правая капсула, скругление справа, то же стекло.
- **Сетка панели** — четыре колонки `* | Auto | Auto | *`, чтобы блоки висели по центру.
- **Скрыто:** кнопка «Показать рабочий стол», дата/время на панели (`DateInnerTextBlock`).

> Если на узком мониторе капсулы обрезаются — уменьши `TaskbarFrameMaxWidth` или правый `Margin` у `SystemTrayFrameGrid`.

---

### 4.6 Windows 11 File Explorer Styler

**Зачем:** полупрозрачный современный проводник.

- `theme: Translucent Explorer11` — готовая тема из каталога; кастомные `controlStyles` не трогаем.

![Настройки мода — File Explorer Styler](assets/screenshots/windhawk/05-explorer-styler-settings.png)

---

### 4.7 Windows 11 Start Menu Styler

**Зачем:** такой же «стеклянный» Пуск.

- `theme: TranslucentStartMenu`
- `disableNewStartMenuLayout: '1'` — отключён новый layout Microsoft (как в моей сборке).

![Настройки мода — Start Menu Styler](assets/screenshots/windhawk/07-start-menu-styler-settings.png)

---

### 4.8 Windows 11 Notification Center Styler

**Зачем:** центр уведомлений и «быстрые настройки» в одном стиле с Пуском.

- `theme: TranslucentShell`

![Настройки мода — Notification Center Styler](assets/screenshots/windhawk/06-notification-center-styler-settings.png)

---

## 5. Быстрое восстановление с нуля

```powershell
git clone https://github.com/A3rtdha/eblan4iki-win-customise.git
cd eblan4iki-win-customise
# Установи Windhawk с https://windhawk.net/
# Дальше — таблица из раздела 3: по одному моду, вставляя YAML из configs/windhawk/
```

Рекомендуется создать **точку восстановления Windows** перед первым применением Styler-модов.

---

## 6. Если что-то сломалось

| Проблема | Что сделать |
|----------|-------------|
| Чёрная / пустая панель | Выключи **Taskbar Styler** тумблером, сохрани, перезапусти `explorer.exe` |
| Не применились темы | Проверь, что мод **включён** и нажато **Сохранить настройки** |
| Конфликт модов панели | Временно отключи моды 1–4, оставь только Styler, затем включай по одному |
| Windhawk не стартует | Переустанови с сайта, проверь антивирус / Secure Boot |
| Откат всего | Windhawk → отключить все моды или удалить программу |

---

## 7. Структура репозитория

```
eblan4iki-win-customise/
├── README.md
├── assets/
│   └── screenshots/windhawk/ # скрины Windhawk (куда что вставлять)
└── configs/
    └── windhawk/             # YAML для вкладки «Настройки» каждого мода
```

---

## Связанные проекты

- [Ebl0t](https://github.com/A3rtdha/Ebl0t)
- [EblAnything](https://github.com/A3rtdha/EblAnything)

Автор пресета панели задач: **самописный** `windows-11-taskbar-styler-mac-glass.yaml` (стиль macOS glass). Остальные моды — [m417z](https://github.com/m417z) и сообщество Windhawk.
