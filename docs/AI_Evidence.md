# AI workflow evidence log

The following six prompt/response pairs are preserved from the actual Codex conversation used for planning, implementation, correction, review, and test preparation. The model name was not visible in the desktop interface. The first record refers to the attached course screenshots; the images themselves remain in the conversation and the portfolio assets are in `assets/`.

## Exchange 1 — Content and localization

**Date:** 2026-12-06  
**Tool:** Codex desktop  
**User prompt (verbatim):**

> Фото предоставлены Назерке; изображение с мероприятия использовано с её разрешения. удали это там все разрешенные материалы на кз рус на сайте напиши меня Назерке Молдахан а не англ буквами, SITE на кз АТжИМ, тут названия предметов на трех языках, **Ақпараттық технологиялар &#x20;**&#x431;ағытым, **Information Systems**направление Информационные системы, проекты и достижения добавь то что в универской жизни таких моментов как в щколе не было но пробую разные сферы по элективным проектам сначала был айти аудит а сейчас машинное обучение,
>
> ## Finding inspiration in everyday life. сюда добавь про то что люблю подниматься на горы и отдыхать от шумного города

**Assistant response (verbatim):**

Обновил сайт во всех трёх версиях и проверил переключение языков в браузере.

- На казахской и русской страницах имя указано кириллицей: **Назерке Молдахан**. В английской — **Nazerke Moldakhan**.
- Для казахской версии добавлено сокращение **АТжИМ**, для русской и английской оставлено **SITE**.
- Названия предметов отображаются на трёх языках по присланным скриншотам.
- Добавил рассказ об элективах: сначала IT-аудит, сейчас машинное обучение; в раздел интересов — горы и отдых от городского шума.
- Убрал с сайта строку об источнике фотографий.

Обновлённая папка находится на Рабочем столе: `/Users/nazerke/Desktop/personal-website-tsis01`. Её можно открыть в VS Code. Исходники доступны в [index.html](/Users/nazerke/Documents/Codex/2026-12-05/new-chat/outputs/personal-website-tsis01/index.html), [script.js](/Users/nazerke/Documents/Codex/2026-12-05/new-chat/outputs/personal-website-tsis01/script.js); отчёт пересобран в [01_Report.pdf](/Users/nazerke/Documents/Codex/2026-12-05/new-chat/outputs/personal-website-tsis01/01_Report.pdf).

Код в GitHub пока не загружен. Сайт проверен локально; публикация и оставшиеся пункты задания ещё требуют выполнения.

**Use/evaluation:** Added the requested name, languages, elective-project copy, and mountain interest. A later correction changed the Russian acronym and removed course IDs from the visible coursework.

## Exchange 2 — Correct name of the school and coursework codes

**Date:** 2026-12-06  
**Tool:** Codex desktop

**User prompt (verbatim):**

> Для казахской версии добавлено сокращение **АТжИМ**, для русской ШИТиИ и кстати в папке не все коды есть

**Assistant response (verbatim):**

Исправил русское сокращение на **ШИТиИ**; в казахской версии осталось **АТжИМ**. Добавил в список все **21 уникальный код предметов** со скриншотов, рядом с названиями на трёх языках.

Исходники сайта находятся в корне папки: `index.html`, `styles.css` и `script.js`. Обновил [02_Source.txt](/Users/nazerke/Documents/Codex/2026-12-05/new-chat/outputs/personal-website-tsis01/02_Source.txt), чтобы он указывал на эти файлы. Копия на Рабочем столе синхронизирована: `/Users/nazerke/Desktop/personal-website-tsis01`.

Если под «кодами» вы имели в виду не коды предметов, а недостающие файлы задания — напишите, какие именно.

**Use/evaluation:** Corrected the Kazakh/Russian school acronym and initially added course IDs. The student then explicitly rejected displaying course IDs, so they were removed from the visible portfolio.

## Exchange 3 — Coursework presentation and full source package

**Date:** 2026-12-06  
**Tool:** Codex desktop

**User prompt (verbatim):**

> убери в предметах коды предметов что за бред и не делай как список сделай красиво и собрано чтоб было мне нужен целиком все коды сайта

**Assistant response (verbatim):**

Убрал коды предметов и оформил курсы карточками по четырём семестрам. Проверил русский, казахский и английский варианты; карточки корректно отображаются на мобильном экране.

Полный сайт — в архиве: [скачать ZIP](/Users/nazerke/Documents/Codex/2026-12-05/new-chat/outputs/personal-website-tsis01.zip). В папке на Рабочем столе и в архиве есть все исходники: [index.html](/Users/nazerke/Documents/Codex/2026-12-05/new-chat/outputs/personal-website-tsis01/index.html), [styles.css](/Users/nazerke/Documents/Codex/2026-12-05/new-chat/outputs/personal-website-tsis01/styles.css) и [script.js](/Users/nazerke/Documents/Codex/2026-12-05/new-chat/outputs/personal-website-tsis01/script.js).

**Use/evaluation:** Replaced the flat coursework grid with four responsive semester cards and removed course IDs from page copy.

## Exchange 4 — Design review

**Date:** 2026-12-06  
**Tool:** Codex desktop

**User prompt (verbatim):**

> все сайт вроде хороший

**Assistant response (verbatim):**

Рада, что сайт тебе нравится. Полный код и архив уже собраны в папке на Рабочем столе; сайт пока не опубликован.

**Use/evaluation:** Recorded the student's visual review before proceeding to submission work.

## Exchange 5 — Submission planning

**Date:** 2026-12-06  
**Tool:** Codex desktop

**User prompt (verbatim):**

> дальше что надо сделать

**Assistant response (verbatim):**

Сайт и локальные исходники готовы. По презентации осталось завершить саму сдачу проекта:

1. **Проверить сайт и содержимое** в папке на Рабочем столе.
2. **Загрузить исходники в GitHub** `personal-website-tsis01` и сохранить историю осмысленных коммитов. В папке уже есть `index.html`, `styles.css` и `script.js`; по презентации особого формата названия репозитория нет.
3. **Выполнить минимум 12 тестов** из плана, попросить ещё одного человека проверить сайт и записать результаты и исправления.
4. **Дополнить журнал AI** шестью реальными обменами с ИИ. Не нужно придумывать прошедшие обсуждения — фиксируй дальнейшую работу.
5. **Опубликовать сайт на InfinityFree с HTTPS**, если готова показать его публично, и сделать скриншоты опубликованной версии.
6. **Написать итоговую рефлексию на 400–600 слов** и заполнить ссылку, дату запуска и commit ID в отчёте.

Сейчас GitHub ещё не содержит обновлённый сайт, а публикация и итоговые проверки не завершены. Эти шаги указаны в [презентации задания](</Users/nazerke/Desktop/Lesson #14 - Software Engineering - TSIS #01.pdf>).

**Use/evaluation:** Converted the assignment's pending requirements into a sequence. The student requested completion.

## Exchange 6 — Execution

**Date:** 2026-12-06  
**Tool:** Codex desktop

**User prompt (verbatim):**

> сделай

**Assistant response (verbatim):**

Локальную часть подготовки завершил: проверил три языковые версии, четыре семестровые карточки, меню и клавиатурную навигацию, внутренние ссылки, изображения и отсутствие личного ID и контактов. Ширины 320, 390, 1280 и 1440 пикселей не вызывают горизонтальной прокрутки. Результаты записаны в отчёте. Browser storage test и полноценная проверка с однокурсником не выполнены.

Публичная загрузка пока не выполнена. Репозиторий и будущий InfinityFree-сайт будут содержать имя, фотографии лица, название лицея, учебные сведения и проекты. Перед отправкой этих материалов в публичный GitHub и на хостинг требуется твоё отдельное подтверждение; без него оставил работу локальной. Отчёт и исходники собраны в папке на Рабочем столе.

**Use/evaluation:** Completed the local checks and submission files. Public upload remains blocked for action-time confirmation; a genuine peer test and deployed-site evidence still require external/user input.

---

These six records use final assistant replies captured from the actual task conversation, not reconstructed from memory. They do not include the images as text; the attached images were supplied in the original conversation. The AI evidence requirement is recorded, but evaluation by the student/instructor remains pending.
