# MurrRail · таймер с котом для OBS Studio

Пока вы настраиваете микрофон, рыжий кот отсчитывает минуты до эфира. На паузе он засыпает. В ноль надпись меняется на «Начинаем!» или на ваш текст.

![Таймер на прозрачном фоне с котом и отметкой прогресса](preview.png)

**[Скачать таймер и редактор в ZIP](https://github.com/phantomlancerfreedraft/murrrail-obs/archive/refs/heads/main.zip)** · [English instructions](#english)

### Настройка

1. Распакуйте архив. Для готового отсчёта на пять минут сразу возьмите `MurrRail-Timer.html`.
2. Если хотите поменять время, цвет или подпись, откройте `index.html` в Chrome. Нажмите «Скачать таймер для OBS» и сохраните файл в постоянную папку.
3. В OBS Studio выберите **Источники → + → Браузер**. Включите «Локальный файл» и выберите сохранённый таймер. Укажите ширину **960** и высоту **280**. Фон прозрачный.

В OBS добавляется файл таймера. Сам редактор нужен только для настройки. Пробный отсчёт в редакторе не сокращает время в скачанном файле.

### Во время эфира

Откройте меню источника правой кнопкой мыши и выберите «Взаимодействовать».

| Действие | Управление |
|---|---|
| Пауза или продолжение | Щелчок по таймеру или пробел |
| Вернуться к исходному времени | R |
| Добавить или убрать минуту | + или − |

Чтобы при каждом переходе на сцену отсчёт начинался заново, включите обновление браузера при активации сцены. Если таймер должен идти в фоне, оставьте этот параметр и выгрузку скрытого источника выключенными.

### Что ещё есть у MurrRail

На [странице проекта](https://app.lava.top/murrrail) — оформление для стримов. Этот таймер бесплатный, работает локально и не требует учётной записи.

## English

**[Download the ZIP](https://github.com/phantomlancerfreedraft/murrrail-obs/archive/refs/heads/main.zip)** and extract it. Open `index.html` in Chrome and select **EN**. Set a countdown, pick a colour and write the message you want viewers to see at zero. Download the HTML timer.

In OBS Studio, add a **Browser** source. Check **Local file**, select the timer and set the viewport to **960 × 280**. The chequerboard is just a preview of the transparent area.

Right-click the source and select **Interact**. Click the cat or press Space to pause or continue. Use R to reset and + or − to adjust by one minute. Enable **Refresh browser when scene becomes active** if you want to restart on every visit.

The timer is silent. It works offline and needs no account. No analytics, dependencies or API keys. The included five-minute preset uses Russian captions. Save a new timer from the English editor for English captions.

### Использование / Usage

Таймер можно показывать в своих эфирах и записях, в том числе с монетизацией. Это самостоятельный проект, не связанный с командой OBS. Код и пиксельная графика созданы с помощью ИИ. По техническим вопросам откройте [Issue](https://github.com/phantomlancerfreedraft/murrrail-obs/issues) без личных или платёжных данных.

You may use the timer in your own streams and recordings, including monetized ones. MurrRail is independent of the OBS Project. AI-assisted code and pixel art. See [OBS Browser Source](https://obsproject.com/kb/browser-source) for the controls available in OBS.
