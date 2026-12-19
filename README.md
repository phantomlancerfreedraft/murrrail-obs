# MurrRail · бесплатный таймер для OBS Studio

**[Настроить свой таймер](https://phantomlancerfreedraft.github.io/murrrail-obs/)** · [Скачать ZIP для работы офлайн](https://github.com/phantomlancerfreedraft/murrrail-obs/releases/latest/download/MurrRail-Free.zip) · [English](#english)

Пока вы настраиваете микрофон, рыжий кот отсчитывает минуты до эфира. На паузе он засыпает. Когда время выйдет, зрители увидят «Начинаем!» или вашу фразу.

![Таймер на прозрачном фоне с котом и отметкой прогресса](preview.png)

Таймер работает поверх игры, камеры или заставки. Выберите время, цвет и две подписи. Регистрация не нужна. [Посмотреть примеры полноэкранных заставок](#studio).

[Попробовать отсчёт на 15 секунд](https://phantomlancerfreedraft.github.io/murrrail-obs/MurrRail-Timer.html#t=15&lang=ru) · [Готовый таймер на 5 минут](https://phantomlancerfreedraft.github.io/murrrail-obs/MurrRail-Timer.html)

### Настройка

[Посмотреть видеоинструкцию за 49 секунд](https://phantomlancerfreedraft.github.io/murrrail-obs/obs.html) · [Скачать урок, MP4](https://phantomlancerfreedraft.github.io/murrrail-obs/obs-timer.mp4)

В OBS Studio выберите **Источники → + → Браузер**. Укажите ширину **960** и высоту **280**. Дальше выберите удобный способ.

| Как запускать | В [редакторе](https://phantomlancerfreedraft.github.io/murrrail-obs/) | В свойствах источника OBS |
|---|---|---|
| По ссылке | Нажмите «Скопировать ссылку для OBS» | Оставьте «Локальный файл» выключенным и вставьте ссылку в поле URL |
| Без интернета | Нажмите «Скачать таймер для OBS». Положите файл в постоянную папку | Включите «Локальный файл» и выберите скачанный HTML |

Уже скачали ZIP? Распакуйте архив и откройте `index.html` в Chrome. В файле `MurrRail-Timer.html` уже настроен отсчёт на пять минут.

Время в окне предпросмотра идёт отдельно. В эфире отсчёт начнётся с выбранной длительности. Если выбрали ссылку, для загрузки нужен интернет. Подписи хранятся в самой ссылке, и их увидит любой, кому вы её отправите.

### Во время эфира

Откройте меню источника правой кнопкой мыши и выберите «Взаимодействовать».

| Действие | Управление |
|---|---|
| Пауза или продолжение | Щелчок по таймеру или пробел |
| Вернуться к исходному времени | R |
| Добавить или убрать минуту | + или − |

Чтобы при каждом переходе на сцену отсчёт начинался заново, включите обновление браузера при активации сцены. Если таймер должен идти в фоне, оставьте этот параметр и выгрузку скрытого источника выключенными.

### Если что-то пошло не так

- **На стриме видны кнопки и клетки.** В OBS попал редактор. Замените его на ссылку с кнопки «Скопировать ссылку для OBS» или скачанный файл таймера.
- **Отсчёт закончился до эфира.** Снимите отметку «Запускать при открытии файла», сохраните таймер заново и запускайте его щелчком в окне «Взаимодействовать».
- **После правки остался старый текст.** Скопируйте новую ссылку или скачайте таймер ещё раз. Замените источник в OBS или обновите его кеш, если сохранили файл под прежним именем.

## Studio

Для прозрачного отсчёта достаточно [бесплатного таймера](https://phantomlancerfreedraft.github.io/murrrail-obs/). Если нужна целая сцена, в **[MurrRail Studio за 149 ₽](https://app.lava.top/products/f07dd23f-af7e-441c-9b63-0c4612ca8fa8)** есть три станции. В горах идёт снег, у маяка садится солнце, а в ночном городе проезжает поезд.

![Примеры заставок Studio для начала стрима, перерыва и совместной учёбы](motion.gif)

В наборе 10 шаблонов, каждый в трёх оформлениях, на русском и английском. Помимо заставок в редакторе есть таймер работы и отдыха, часы, фон без текста, рамка камеры и подпись канала. Разовая покупка. ZIP с редактором и сценами выдаёт Lava.top.

<details><summary>Посмотреть прозрачные виджеты Studio</summary>

![Два таймера, рамка для камеры и подпись канала](widgets.png)

</details>

## English

[Watch the 49-second setup guide](https://phantomlancerfreedraft.github.io/murrrail-obs/setup.html) · [Download the English video](https://phantomlancerfreedraft.github.io/murrrail-obs/obs-timer-en.mp4)

**[Open the free countdown editor](https://phantomlancerfreedraft.github.io/murrrail-obs/en.html)** or [download the ZIP](https://github.com/phantomlancerfreedraft/murrrail-obs/releases/latest/download/MurrRail-Free.zip), extract it, open `index.html` in Chrome and select **EN**. Set a duration, pick a colour and write the message you want viewers to see at zero.

In OBS Studio, add a **Browser** source and set the viewport to **960 × 280**. Choose **Copy OBS source link** and paste the link in the URL field. This needs internet access to load. Anyone with the link can see your captions. For offline use, download the HTML timer, check **Local file** and select the downloaded timer. The chequerboard marks the transparent area.

Right-click the source and select **Interact**. Click the cat or press Space to pause or continue. Use R to reset and + or − to adjust by one minute. Enable **Refresh browser when scene becomes active** if you want to restart on every visit.

The timer is silent and needs no account. Try a [15-second countdown](https://phantomlancerfreedraft.github.io/murrrail-obs/MurrRail-Timer-EN.html#t=15&lang=en) or add the [five-minute timer](https://phantomlancerfreedraft.github.io/murrrail-obs/MurrRail-Timer-EN.html) directly to an OBS Browser source. The optional [Studio pack](#studio) adds full-screen scenes, study intervals, lower thirds and camera frames. It includes all three themes with English and Russian captions. [Get Studio on Lava.top](https://app.lava.top/products/f07dd23f-af7e-441c-9b63-0c4612ca8fa8) for a one-time payment of 149 RUB.

### Использование / Usage

Таймер можно показывать в своих эфирах и записях, в том числе с монетизацией. Это самостоятельный проект, не связанный с командой OBS. Код и пиксельная графика созданы с помощью ИИ. По техническим вопросам откройте [Issue](https://github.com/phantomlancerfreedraft/murrrail-obs/issues) без личных или платёжных данных.

You may use the timer in your own streams and recordings, including monetized ones. MurrRail is independent of the OBS Project. AI-assisted code and pixel art. See [OBS Browser Source](https://obsproject.com/kb/browser-source) for the controls available in OBS.
