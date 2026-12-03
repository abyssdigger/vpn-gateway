# NG3 architecture-model English-language strategy — abandoned intermediate

**Статус:** отброшенный исторический промежуточный материал; не является текущей методикой и не создает обязательства продолжать эту переработку.  
**Дата:** 2026-12-03.  
**Причина архивирования:** попытка переработки отдельного `architecture-model.md` была прекращена; решение о выделении такой отдельной архитектурной методики не было сохранено, а сам `design/architecture-model.md` был удален в ходе последующей очистки.

Принято. Это действительно меняет критерий качества документа.

Для `architecture-model.md` теперь цель не «русский текст с минимальным числом англицизмов», а **нормальный англоязычный engineering document**, где терминология совпадает с той, которой разработчики пользуются в архитектуре и коде. При этом перевод не должен быть механическим: исходный русский текст используется только как носитель смысла.

Я бы зафиксировал следующие принципы переработки.

### 1. Canonical terminology

Здесь английский становится основным языком модели, поэтому можно использовать без искусственных переводов:

`Space`, `Resident`, `Component`, `Artifact`, `Interaction`, `API`, `boundary`, `ownership`, `lifecycle`, `state`, `contract`, `implementation`, `evidence`, `traceability`, `finding`, `parent`, `child`, `source`, `target`.

Но это **не означает**, что все нынешние англоязычные существительные автоматически становятся терминами. Например `boundary`, `ownership`, `state` — обычная техническая лексика; они не требуют отдельного определения, если используются в обычном значении.

Формальные сущности из других моделей при первом нормативном использовании должны ссылаться на источник:

- `Requirement`, `Constraint` → `requirements-model.md`;
- `Component`, `Manager`, `Agent`, `Adapter`, `Enforcer`, `Driver`, `Reader`, `Executor`, `Backend`, etc. → `component-model.md`.

`Implements`, `Constrained by`, `full`, `partial`, `none` остаются формальными identifiers.

### 2. Не сохраняем русскую структуру предложения

То есть не делаем:

> The architecture must allow to pass from Requirement to architecture...

а формулируем непосредственно по-английски:

> Architecture documentation must provide bidirectional traceability between requirements, architectural responsibilities, implementation, and evidence.

Если исходный абзац содержит четыре предложения, а английский смысл естественно выражается двумя — оставляем два.

### 3. Убираем ложные сущности

Например нынешнее:

> `API Space` — совокупность interaction points Space...

Я бы не вводил `API Space` как отдельную entity вообще. Нормальный вариант:

> A Space API consists of the interaction points exposed by that Space to clients in other Spaces.

То же с конструкциями типа:

- `component occurrence`;
- `component identity`;
- `architecture finding/debt`;
- `boundary-capability Artifact`;

если различие не нужно модели, отдельное noun phrase не должно возникать только потому, что его удобно было написать.

### 4. Каждый термин должен иметь одно устойчивое значение

Особенно надо проверить:

**`Space`** — architectural ownership/domain boundary, а не process/namespace/container.

**`Resident`** — anything architecturally located in a Space; `Component` is only one kind of Resident.

**`Artifact`** — observable/manageable/usable part of the reality represented by a Space, explicitly not a Component.

**`Interaction`** — architectural relation between source and target; не одновременно «вызов», «API point», «dependency» и «строка таблицы».

**`ownership`** — здесь нужна особая осторожность. Сейчас им иногда обозначается:
- принадлежность Space;
- responsibility for state;
- authority to mutate;
- lifecycle ownership.

Их нельзя молча считать одним значением. В каждом месте нужно говорить точнее: `belongs to`, `owns the state`, `is responsible for`, `has mutation authority`, `owns the lifecycle`.

Это один из главных источников нынешней неоднозначности.

### 5. Normative language

Предлагаю четко разделить:

- **must** — нормативное требование модели;
- **must not** — запрет;
- **should** — предпочтение, от которого допустимо отступить с основанием;
- **may** — разрешенный вариант;
- обычный present tense — определение или описание факта.

Сейчас местами «следует» означает то правило, то рекомендацию. В английской версии это надо устранить.

Например:

> A component should be shown as a child...

нужно решить: это обязательное правило модели или heuristic.

По текущему смыслу, если далее structural consistency проверяется механически, скорее:

> A Component is a child of another Component only when both of the following conditions hold...

То есть вообще без `should`.

### 6. Определения отделяем от правил

Сейчас некоторые разделы смешивают:

1. что такое сущность;
2. как ее изображать;
3. когда ее использование подозрительно;
4. что проверять на review.

Например `<partial>`.

Лучше:

> `<partial>` marks a Component that is represented in more than one Space.

затем отдельное правило:

> Each `<partial>` representation has its own Space-local component specification.

и отдельно:

> A `<partial>` marker is also a review signal: the decomposition should be checked for a missing natural boundary.

Так легче понять, что является semantics, что structural rule, а что review heuristic.

### 7. Избавляемся от метаязыка там, где достаточно прямого правила

Например нынешняя мысль:

> Space without residents in this model is unobservable and unmanageable...

перегружает причинность.

Лучше:

> Every completed Space must declare at least one Resident.  
> An empty `Residents` section indicates an incomplete decomposition unless the Space is explicitly modeled as an external boundary with no internal architecture in scope.

Здесь сразу понятно и правило, и исключение.

### 8. Самое важное — причинная структура

При переработке каждого блока надо проверять:

- что именно определяется;
- какое правило из определения следует;
- какие исключения существуют;
- что является review heuristic;
- что можно проверять механически.

И не смешивать эти четыре вещи в одном абзаце.

---

Я бы теперь шел по документу **не по отдельным словам, а по смысловым блокам**.

Первый естественный блок для интерактивной переработки:

1. `Purpose`;
2. `Core entities`;
3. `Space`;
4. `Residents and component hierarchy`.

На нем можно согласовать английский стиль, степень нормативности и плотность текста, после чего тем же способом пройти остальной документ. Пока в репозитории ничего не меняю.