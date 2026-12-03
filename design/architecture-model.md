# Модель архитектуры

**Статус:** DRAFT  
**Область:** описание, декомпозиция, трассировка и проверка архитектуры разрабатываемых систем  
**Привязка к конкретному продукту:** отсутствует

## 1. Назначение модели

Эта модель определяет, как архитектурный документ должен представлять:

- архитектурные области и их границы;
- компоненты и их иерархию;
- наблюдаемые и управляемые объекты реальности;
- API и взаимодействия между областями;
- связь архитектуры с Requirements/Constraints;
- связь архитектурных компонентов с реализацией и evidence;
- степень материализации архитектурной обязанности компонента;
- findings, возникающие при архитектурном review.

Модель не задает продуктовую семантику. Product requirements принадлежат
`design/requirements-model.md` и конкретному дереву требований. Архитектурные роли и
семантика компонентов принадлежат `design/component-model.md`.

Архитектура является описанием того, **как принятые Requirements/Constraints реализуются
через разделение ответственности и взаимодействия**. Архитектурное решение не становится
новым Requirement только потому, что оно зафиксировано в архитектуре.

## 2. Базовые сущности

Модель использует следующие архитектурные сущности:

1. **Space** — самостоятельная архитектурная область со своей реальностью, состоянием,
   residents и доступными извне interaction points.
2. **Resident** — участник, находящийся внутри Space. Resident может быть компонентом
   проектируемой системы либо внешним actor/system/capability provider.
3. **Component** — Resident, являющийся архитектурным компонентом проектируемой системы и
   классифицируемый по `design/component-model.md`.
4. **Artifact** — объект, состояние или доступная способность реальности внутри Space,
   которую компоненты наблюдают, изменяют или используют. Artifact не является Component.
5. **Interaction** — направленная связь между source и target, фиксирующая смысл
   взаимодействия и архитектурную границу, на которой оно заканчивается.
6. **API Space** — совокупность interaction points Space, непосредственно востребованных
   клиентами из других Spaces.

Физическое размещение в process, namespace, host, VM, filesystem или ином implementation
container само по себе не определяет принадлежность к Space и не задает архитектурную
иерархию.

## 3. Space

Каждый законченный Space должен иметь:

- краткое описание назначения и границы;
- `Residents`;
- `Artifacts`;
- `Interactions`;
- производный `Component diagram`.

Раздел `API` добавляется, если он делает внешнюю границу Space явнее; он может быть
опущен, когда внешние interaction points уже однозначно определены описанием и маркировкой
residents/artifacts.

Минимальная форма:

```text
# <Space>

<назначение и граница>

API
    @Resident.method(...)
    @Resident.<interaction point>

Residents
    1. `@ResidentA` *краткое описание*
    2. `ResidentB` *краткое описание*

Artifacts
    - `Artifact A` — observed, managed
    - `Artifact B` — observed

Interactions

| From | Interaction | To |
| --- | --- | --- |
| ... | ... | ... |

Component diagram

<derived diagram>
```

Space без residents в рамках этой модели считается незавершенным описанием архитектурной
области, если только отсутствие residents не является явно обоснованным свойством внешней
области.

## 4. Residents и иерархия компонентов

`Residents` является единственным источником parent-child иерархии компонентов внутри
Space.

Иерархия не выводится из:

- порядка component specs;
- глубины заголовков component specs;
- размещения implementation files;
- import/dependency graph;
- отдельного списка `Subcomponents`.

Пример:

```text
1. `Parent`
    1. `Child`
2. `@BoundaryComponent`
3. `CrossSpaceComponent <partial>`
```

Компонент следует показывать child другого компонента, когда одновременно выполняются два
условия:

1. API child не востребован самостоятельно клиентами вне parent;
2. корректность, lifecycle или существенные invariants child определяются контрактом
   parent настолько, что отдельная архитектурная граница на этом уровне не возникает.

Если компонент имеет самостоятельных внешних клиентов, независимый lifecycle/state contract
или является общей зависимостью нескольких равноправных компонентов, его следует размещать
на ближайшем общем уровне.

Глубоко вложенный компонент с внешним входом является review signal: следует проверить, не
пропущена ли самостоятельная архитектурная граница.

Внешний Resident не обязан иметь component spec проектируемой системы и не обязан
классифицироваться как Engine/Machinery. Его внешний контракт должен быть описан настолько,
чтобы boundary interactions оставались однозначными.

## 5. API Space и маркер `@`

Префикс `@` означает непосредственный внешний вход в текущий Space.

В `Residents`:

```text
@NetworkPolicyAdapter
```

означает, что API этого Resident непосредственно востребован клиентом из другого Space.

В API-описании:

```text
@NetworkPolicyAdapter.apply(...)
@vpn_if[].<outbound port>
```

`@` отмечает конкретный interaction point, входящий в API Space.

Если interaction point предоставляется boundary-capability Artifact, `@` относится к этой
capability и не превращает Artifact в Component.

Для active/service interaction API принадлежит Space, в котором находится обслуживающая
сторона. Для passive или bidirectional data-plane boundary API принадлежит Space того
boundary Artifact, на котором заканчивается interaction.

Если обе стороны взаимодействия находятся внутри одного Space, это внутренний контракт, а
не API Space.

## 6. Обозначение interaction point

`Method` используется как общее обозначение адресуемой точки взаимодействия.

Для программного контракта:

```text
apply(desired_state)
observe(...)
health(∅)
```

Для сетевой или интерфейсной точки допустима предметная форма:

```text
<inbound socket>
<outbound port>
```

Обозначения параметров:

- `(...)` — параметры существуют, но их состав не раскрывается на данном уровне;
- `(∅)` — параметров нет;
- явный список параметров используется, когда он устойчив и полезен для архитектурного
  контракта.

Архитектурное описание не обязано дублировать полную implementation signature.

## 7. Маркер `<partial>`

Если одна техническая component identity предоставляет API нескольких Spaces, в каждом
Space она описывается как отдельная проекция:

```text
ComponentName <partial>
```

`<partial>` означает, что component boundary пересекает границы Spaces. Это допустимое
описание текущего состояния и одновременно review signal: следует проверить, действительно
ли cross-Space component необходим или пропущена естественная граница декомпозиции.

Каждая partial occurrence имеет собственный Space-local component spec. Общая техническая
identity не создает скрытого глобального spec поверх Spaces.

## 8. Artifacts

Artifact — самостоятельный объект, состояние или capability реальности Space, которую
компоненты наблюдают, изменяют или используют.

Artifact не является Component и не получает component API только потому, что Driver,
Reader, Executor или другой Component взаимодействует с ним.

При прямом проектировании Artifact inventory выводится из реальности, необходимой для
выполнения принятых Requirements/Constraints.

При reverse-engineering существующей реализации фактические lower contracts могут
использоваться для восстановления Artifact inventory, после чего случайные implementation
details должны быть удалены из архитектурной модели.

Наличие объекта в операционной системе само по себе не делает его Artifact. И наоборот,
локальная capability может быть Artifact без отдельного management API, если именно на ней
заканчивается осмысленное взаимодействие внутри Space.

Для Artifact следует указывать характер доступа, когда это помогает чтению:

- `observed`;
- `managed`;
- `observed, managed`.

## 9. Иерархия Artifacts

Artifact следует показывать child другого Artifact только тогда, когда это выражает
архитектурную семантику observation/management.

Parent-child relation оправдана, когда lower Artifacts совместно образуют один управляемый
объект/capability либо их lifecycle, invariants или проверяемый postcondition являются
составной частью контракта parent Artifact.

Обычная dependency не создает artifact hierarchy. Если один Artifact только использует
другой как prerequisite/reference, оба остаются siblings, а зависимость показывается в
`Interactions`.

Физическая вложенность в namespace, process, table, filesystem tree или другом implementation
container также не создает artifact hierarchy.

## 10. Artifact и граница Space

Нижняя техническая связь Component должна заканчиваться:

- на Artifact, который Component фактически наблюдает, использует или изменяет; либо
- на явной границе с другим Space.

Не следует создавать локальный Artifact только для визуального завершения связи с чужой
средой. Одновременно удаленная цель не становится Artifact текущего Space, если Component
взаимодействует с ней через локальную capability и явную boundary interaction.

Architecture ownership определяется контрактом, а не конечной физической целью операции.

## 11. Transition Space

Transition Space — самостоятельный Space, назначение которого состоит в переходе между двумя
другими средами.

Его ownership определяется контрактом перехода, а не физическим размещением concrete
endpoints. Artifact transition Space может физически находиться внутри соседней среды и при
этом оставаться Artifact transition Space.

Transition Space может быть lifecycle-dominant: его основная самостоятельная семантика может
состоять в observation/materialization/removal перехода, а established data plane быть почти
прозрачным.

Новые состояния или gates не следует вводить предвосхищением возможной реализации: они
добавляются только при наличии принятой обязанности, которой такая архитектурная сущность
необходима.

Если одна implementation transaction пересекает несколько Spaces, transaction boundary сама
по себе не переносит ownership. Каждый наблюдаемый или изменяемый факт относится к тому
Space, чей контракт обязан сохранять его при замене реализации.

## 12. Interactions и Component diagram

`Interactions` является первичным проверяемым представлением графа Space.

Каждая запись должна однозначно определять:

- source;
- смысл interaction;
- target.

При structural review проверяется как минимум:

1. каждый Resident, участвующий в поведении Space, присутствует в interaction graph;
2. каждый внешний `@`-вход соответствует boundary interaction;
3. нижняя техническая связь заканчивается на объявленном Artifact либо на явной границе
   другого Space;
4. interaction не ссылается на неизвестный Resident, Artifact или Space;
5. API Space соответствует boundary interactions.

`Component diagram` является производной визуализацией `Interactions`. При расхождении
нормативным считается `Interactions`; diagram должен быть исправлен или перегенерирован.

Диаграмма Space раскрывает внутренность только текущего Space. Соседние Spaces показываются
как black boxes.

## 13. Component Annexes

После карты Spaces располагаются Space-local Component Annexes.

Каждому Space соответствует стабильный Annex identifier. Component specs внутри Annex
имеют одинаковый уровень заголовка и не кодируют hierarchy.

Канонический heading component spec содержит стабильный component ID:

```text
## [A.011] ProtectiveModeManager
```

Обычное текстовое упоминание использует только ID:

```text
A.011
```

Каждый Resident, являющийся Component проектируемой системы, имеет Space-local component
spec. External residents отдельного component spec не требуют, если их boundary contract
достаточно описан в Space.

Component spec должен содержать только относящиеся к данной component occurrence:

- ответственность;
- API;
- requirement traceability;
- принятые architectural decisions;
- при необходимости `Implementation`;
- при необходимости `Evidence`;
- при необходимости unresolved `Findings`.

## 14. Requirement traceability

Архитектура должна позволять пройти:

```text
Requirement/Constraint
    -> architecture
    -> implementation/evidence
```

и обратно:

```text
implementation
    -> component spec
    -> Requirement/Constraint
```

Каноническая component-to-requirement связь записывается в блоке `Implements`.

`Implements` означает: у данного Component есть архитектурная обязанность, необходимая для
выполнения указанного Requirement/Constraint.

Если Requirement/Constraint только ограничивает допустимую реализацию Component и не создает
для него отдельной положительной обязанности, используется `Constrained by`.

Формы `Implements / supports` и `Supports implementation of` не используются: слово
`supports` не задает однозначного отношения между Component и Requirement/Constraint.

Requirement IDs в implementation comments допустимы как вспомогательная навигация, но не
являются вторым нормативным источником traceability.

## 15. Статус материализации component responsibility

Каждая запись в `Implements` имеет один статус:

- [`full`] — архитектурная обязанность данного Component по указанному
  Requirement/Constraint полностью материализована в текущей реализации и имеет требуемую
  traceability/evidence;
- [`partial`] — материализована только часть этой обязанности; отсутствующий остаток должен
  быть явно описан в component spec;
- [`none`] — обязанность не материализована; component spec должен назвать отсутствующую
  часть и применимое ограничение, условие или причину.

Статус относится **только к обязанности данного Component по указанному
Requirement/Constraint**.

Он не является статусом Requirement/Constraint и не означает, что Requirement в целом
выполнен, закрыт или готов к изменению собственного lifecycle/status.

Requirement может оставаться `open`, даже если обязанности отдельных Components по нему
имеют [`full`].

Изменение implementation внутри уже заявленного [`full`], [`partial`] или [`none`] не
требует изменения архитектурного документа, пока не меняется сама архитектурная обязанность
или ее статус материализации.

## 16. Implementation trace

Для materialized Component должна поддерживаться двунаправленная связь с implementation.

Полный production-code mapping хранится в отдельном implementation trace manifest, если
проект использует такой manifest. Каждый production implementation unit должен однозначно
разрешаться в один или несколько component specs.

Component-local `Implementation` содержит только основные entry/reference units и не
дублирует полный implementation graph.

Минимальная обратная цепочка:

```text
code
    -> implementation trace manifest
    -> component spec
    -> Implements / Constrained by
    -> Requirement/Constraint
```

File placement, import graph и имя технического primitive не считаются архитектурной
traceability.

Implementation unit без честного Requirement/Constraint path должен быть оформлен как
явный architecture finding/debt, а не скрыт внутри implementation graph.

## 17. Evidence references

Архитектурный документ должен ссылаться на evidence через стабильные project-level evidence
identifiers, если проект имеет evidence index.

Конкретные CI run IDs, commit SHAs и result artifacts принадлежат evidence record или
связанному review/result artifact и не должны становиться стабильными адресами
архитектурного решения.

Component-local поле `Evidence` необязательно. Его отсутствие не означает отсутствие
evidence и само по себе не меняет [`full`]/[`partial`]/[`none`].

Если проект использует канонический evidence index, поле `Evidence` должно содержать только
зарегистрированные в нем стабильные identifiers.

## 18. Cross-cutting requirement coverage

Requirement/Constraint не следует искусственно приписывать одному Component, если его
выполнение является cross-cutting обязанностью нескольких Spaces/Components либо если он
служит parent/root для более конкретных обязанностей.

Для таких случаев архитектурный документ должен иметь отдельный coverage index или
эквивалентную секцию, которая:

- перечисляет соответствующие Requirement/Constraint IDs;
- указывает реальные архитектурные owners/sections;
- не дублирует normative Statement требования;
- не превращает coverage запись в фиктивный `Implements` одного Component.

Coverage index дополняет component-local traceability, а не заменяет ее.

## 19. Lower technical-boundary reuse

Lower Machinery переиспользуется только при совпадении полного технического контракта, а не
потому, что несколько owners используют один executable, library или subsystem.

В частности:

- Driver может объединять Reader/Executor responsibilities, если их отдельное выделение не
  создает самостоятельной полезной границы;
- отдельный Reader/Executor вводится только при самостоятельной архитектурной ценности:
  exact reuse, независимая замена/тестирование или существенное упрощение нескольких callers;
- raw invocation helper вида `run(argv)` остается implementation primitive ниже component
  model и сам по себе не является Executor;
- generic technical Driver/Reader не вводится только ради общей формы вызова, если ownership,
  generation, допустимые mutations или другие существенные invariants различаются;
- `Backend` используется только для stateless composition нескольких lower
  responsibilities/mechanisms; узкая граница одного technical mechanism contract должна
  описываться ролью, соответствующей `design/component-model.md`.

## 20. Findings

`Findings` — ненормативный блок обнаруженных проблем architecture decomposition,
placement, ownership, traceability или consistency.

Finding не является принятым architectural decision.

После разрешения finding результат должен быть перенесен в правильную нормативную часть:

- Space boundary;
- Resident hierarchy;
- Artifact;
- Interaction;
- component spec;
- requirement traceability;
- либо иной принадлежащий решению owner.

Активный архитектурный документ не должен представлять unresolved finding как принятое
решение.

## 21. Структурная согласованность

Для законченной архитектуры должны механически выполняться как минимум следующие правила:

1. каждый Component Resident имеет Space-local component spec;
2. каждый component spec соответствует Resident occurrence;
3. component hierarchy определяется только `Residents`;
4. каждый `@Component` имеет хотя бы один внешний interaction point;
5. каждая запись API Space разрешается в boundary interaction Component или Artifact;
6. internal interaction point не становится API Space только из-за экспорта parent;
7. `@` относится к occurrence/API и не является частью canonical component name;
8. каждый Artifact, используемый в interactions/specs, объявлен либо является явной boundary
   target другого Space;
9. lower technical interaction заканчивается на Artifact либо на Space boundary;
10. `Interactions` и `Component diagram` представляют один граф;
11. component-to-requirement relation использует только определенные этой моделью формы
    `Implements` и `Constrained by`;
12. статус [`full`]/[`partial`]/[`none`] не используется как замена статуса самого
    Requirement/Constraint.

Нарушение этих правил является architecture finding даже тогда, когда текущая implementation
технически работает.

## 22. Разделение ответственности документов

`design/requirements-model.md` определяет, что является Requirement/Constraint и как
устроена нормативная requirement hierarchy.

`design/component-model.md` определяет типы и семантику Components и их interaction roles.

Этот документ определяет, как Requirements/Constraints и Components собираются в
архитектурное описание: Spaces, Artifacts, interactions, component specs, traceability,
materialization status и structural review.

Конкретный architecture document определяет только архитектуру соответствующей системы и
локальные product-specific решения. Он не должен повторно определять эту методику, кроме
краткой ссылки на нее или действительно локального notation extension.
