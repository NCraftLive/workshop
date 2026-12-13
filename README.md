# NCraft workshop

Shared files of the NCraft workshop: the core of the rules that every agent session gets first, the common rules that groups attach as link notes, and later the templates of roles and contracts.

Общие файлы мастерской NCraft: ядро правил, которое каждая сессия агента получает первым, общие правила, которые группы подключают заметками-ссылками, а позже — шаблоны ролей и договоров.

## Use / Подключение

In the context settings of a group, the field `rules` names a file of this repository: repository `NCraftLive/workshop`, path `rules/core.md`, ref `main` (always the latest) or a tag (a pinned version). The app fetches the file itself and shows it as the first rows of the context of a place.

В настройках контекста группы поле `rules` называет файл этого репозитория: репозиторий `NCraftLive/workshop`, путь `rules/core.md`, ref `main` (всегда последняя версия) или тег (закреплённая версия). Приложение само скачивает файл и показывает его первыми строками контекста места.

A common rule is attached by a link note: a note on a point of the docs of the group whose body is a reference `{repo, path, ref}` to a file of `rules/`. The context of every session working on that point or below gets the file; `ref` `main` follows the file, a tag pins it.

Общее правило подключается заметкой-ссылкой: заметкой на пункте docs группы, тело которой — ссылка `{repo, path, ref}` на файл из `rules/`. Контекст каждой сессии, работающей на этом пункте или ниже, получает файл; `ref` `main` следует за файлом, тег закрепляет версию.

## Files / Файлы

| Path / Путь | What / Что |
|---|---|
| `rules/core.md` | The core of the workshop rules, neutral to the agent provider / Ядро правил мастерской, не зависит от провайдера агента |
| `rules/frontend.md` | Front end: brand book, components, one stylesheet, 1:1 copies, visual checks / Фронтенд: брендбук, компоненты, одна таблица стилей, копии 1:1, визуальные проверки |
| `rules/stack.md` | Technology stack, delivery, modules, adapters, migrations, UI by the design system / Стек, поставка, модули, адаптеры, миграции, UI по дизайн-системе |
| `rules/module-sites.md` | Books and module sites: pages as places, look, book structure, point addresses, build stages / Книги и сайты модулей: страницы как места, облик, книжное устройство, адреса пунктов, стадии |
