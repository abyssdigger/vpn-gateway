# VPN-GATE NG3 — структурированная архитектура

**Статус:** текущая authoritative архитектура NG3  
**Предыдущий плоский отчет:** удалён из current tree; последнее полное тело — `38607e247f39a87a361a4541e3dace6585c8d52a:design/NG3/architecture.md`  
**Компонентная модель:** `design/component-model.md`  
**Требования:** `design/NG3/requirements.md`

Этот документ является единственным текущим источником принятых архитектурных решений NG3.
Новые архитектурные решения, изменения component/API/interaction contracts и architecture
closure requirements вносятся и трассируются здесь.

Бывший `design/NG3/architecture.md` удалён из current tree. Полное последнее тело плоского
отчета доступно в Git history на baseline
`38607e247f39a87a361a4541e3dace6585c8d52a`; старые ссылки в review/research/evidence
продолжают обозначать соответствующий исторический baseline и не делают удалённый отчет
текущим источником архитектуры.

## 1. Проект

VPN-GATE — управляемый сетевой узел для передачи выбранного IP-трафика между обычной сетью
и поддерживаемыми VPN-путями в соответствии с текущей политикой продукта.

На верхнем уровне архитектура рассматривается как набор непересекающихся **Spaces**.
Space — самостоятельная архитектурная область со своими состоянием, жителями и доступными
из других Spaces точками взаимодействия. Space может быть большой предметной областью или
маленьким переходным «тамбуром», связывающим две существенно разные среды.

Transition Space остается полноценным Space: он может иметь собственное состояние и API,
может быть заменен другой реализацией и не считается органической частью соседних Spaces
только потому, что текущая реализация мала.

### Spaces

Имена в первом проходе рабочие; границы важнее конкретного названия.

1. `STACK` *Внутренняя среда VPN-GATE, в которой живут верхнеуровневая policy, orchestration и другие core-компоненты продукта.*
2. `Ordinary-side transition` *Прозрачный L3-переход между `Private network` и ordinary host-side сетевой средой; отдельный заменяемый «тамбур», основная собственная семантика которого состоит в lifecycle/materialization границы.*
3. `Private network` *Отдельная управляемая и наблюдаемая из STACK сетевая реальность, содержащая принадлежащее VPN-GATE сетевое состояние и machinery доступа к нему.*
4. `VPN external ends` *Совокупная внешняя VPN-среда; для архитектуры VPN-GATE существенна прежде всего обращенная к нему сторона ее VPN-интерфейсов/endpoints.*
5. `VPN-GATE-managed host state` *Явно owned часть ordinary-host network state: core host-publication mapping и отдельно включаемые host-side helper contributions. Остальной host остается соседним ambient Space.*
6. `Ambient host and external world` *Остальной host и внешний мир, воспринимаемый через него, не принадлежащие core ownership VPN-GATE.*
7. `Operator` *Среда оператора VPN-GATE и его точки взаимодействия с продуктом.*

## 2. Нотация

### 2.1. Residents tree и component specs

Каждый Space обязан содержать раздел `Residents`.

Space без resident'ов для этой модели ненаблюдаем и неуправляем со стороны VPN-GATE и
считается признаком недоделанной архитектуры, а не законченной пустой областью.

`Residents` является **единственным источником иерархии компонентов Space**. Parent-child
отношение показывается вложенностью обычного списка и не дублируется уровнем заголовков,
порядком component specs или отдельными `Subcomponents`-блоками.

Элемент дерева оформляется так:

```text
1. `Имя` *краткое описание*
    1. `Child` *краткое описание*
2. `@Имя` *краткое описание*
3. `Имя <partial>` *краткое описание*
```

Все resident'ы, являющиеся компонентами VPN-GATE, описываются после карты Spaces в
Space-local Component Annex (§2.9). Все component specs внутри Annex имеют одинаковый
уровень заголовка. Иерархия из их расположения не выводится.

Если компонент представлен в Space как `<partial>` или иным review-marker, причина
маркера поясняется в его кратком component spec.

Если одна technical component identity представлена как `<partial>` в нескольких Spaces,
Annex каждого Space содержит собственный spec только для своей проекции этого компонента.
Общая technical identity не создает скрытого глобального spec поверх Spaces и не заменяет
Space-local описание ответственности/API этой partial occurrence.

Для **внешнего** Space `Resident` может быть external actor/system/capability provider,
который не является компонентом VPN-GATE и поэтому не классифицируется как
Engine/Machinery по `design/component-model.md`. На него по-прежнему распространяются
Space/API/Interaction rules, но отдельный VPN-GATE component spec не требуется, если
его внешний контракт уже достаточно описан в самом Space. Component roles и обязательные
component specs относятся к resident'ам, являющимся архитектурными компонентами VPN-GATE.

### 2.1.1. Критерий вложенности

Компонент следует показывать child'ом другого компонента в дереве `Residents`, когда
одновременно выполняются два условия:

1. API компонента не востребован самостоятельно клиентами вне parent;
2. корректность, lifecycle или используемые им инварианты существенно определяются
   контрактом parent, поэтому независимое существование компонента на этом уровне не дает
   отдельной архитектурной границы.

Если компонент имеет самостоятельных внешних клиентов, независимый lifecycle/state contract
или является общей зависимостью нескольких равноправных parent'ов, его следует поднимать к
ближайшему общему уровню, а не прятать под удобного caller'а.

Наличие глубокого `@` допускается как честное описание текущей архитектуры, но является
основанием проверить, не пропущен ли такой подъем или отдельная boundary.

### 2.2. API Space

API Space — объединение внешне востребованных interaction points, предоставляемых:

1. API его resident'ов; и
2. явно объявленными boundary-capability Artifacts для пассивного/data-plane handoff, где
   отдельного обслуживающего component resident по смыслу нет.

Самостоятельного «магического» API поверх resident'ов/Artifacts у Space нет. Пассивный
Artifact interaction point не превращает Artifact в component: он лишь фиксирует реальную
capability Space, на которой заканчивается boundary interaction.

Для active/service interaction API принадлежит тому Space, внутри которого находится
обслуживающая сторона — server. Интерфейс является API Space только тогда, когда его client
находится вне этого Space.

Для bidirectional/passive data-plane boundary, где понятие server неприменимо или ничего не
добавляет, interaction point принадлежит Space явного boundary Artifact, реализующего эту
capability. Physical placement concrete endpoint само по себе ownership не меняет.

Если все стороны взаимодействия находятся внутри одного Space, это внутренний контракт, а не
API Space.

Асинхронность active/service правило не меняет. В конкретной точке взаимодействия существует
server-side broker/queue/API и его client; размещение обслуживающей стороны определяет
принадлежность этого API.

### 2.3. Маркер `@`

Префикс `@` означает непосредственный внешний вход в текущий Space.

В дереве `Residents`:

```text
@NetworkPolicyAdapter
```

означает, что API этого resident'а непосредственно востребован клиентом из другого Space и
поэтому участвует в API текущего Space.

У глубоко вложенного resident префикс `@` является review signal: внешний client
пробивает несколько уровней внутренней структуры, поэтому границу/decomposition следует
перепроверить.

В списке API префикс ставится у конкретной точки взаимодействия, входящей в API Space:

```text
@NetworkPolicyAdapter.apply(...)
@vpn_iff[].<outbound port>
```

Если точка предоставляется boundary-capability Artifact, `@` в API-списке отмечает именно
его interaction point и не делает Artifact resident'ом/компонентом.

Если внешний вызов приходит в метод parent-компонента, а тот внутри использует метод
subcomponent, API Space содержит метод parent. Внутренний метод subcomponent от этого не
становится методом Space.

### 2.4. Метод

`Method` используется как универсальное обозначение адресуемой точки взаимодействия.
Конкретная форма зависит от природы resident'а.

Для обычного программного контракта:

```text
apply(desired_state)
observe(...)
health(∅)
```

Для интерфейсной/сетевой точки допустима предметная форма:

```text
<inbound socket>
<outbound port>
```

Обозначения параметров:

- `(...)` — параметры существуют, но их состав намеренно не раскрывается на этом уровне;
  например контракт еще меняется или полный список мешает чтению;
- `(∅)` — метод точно не принимает параметров;
- явный список параметров приводится, когда он устойчив и полезен именно на этом уровне.

Подробный контракт метода может жить в его собственном описании; краткая архитектурная
структура не обязана дублировать длинную сигнатуру.

### 2.5. `<partial>`

Если один архитектурный компонент фактически предоставляет API нескольких Spaces, он
показывается в каждом таком Space как частичная проекция:

```text
ComponentName <partial>
```

`<partial>` описывает существующий факт, но одновременно является review signal: следует
проверить, действительно ли компонент должен пересекать несколько Spaces или архитектура
пропустила естественную границу decomposition.

Смысл `<partial>` и любых будущих дополнительных suffix/prefix markers кратко поясняется в
описании соответствующего компонента. Такие markers не должны превращаться в способ
маскировать непонятную архитектуру.

### 2.6. Структурная согласованность

Для каждого Space должны механически выполняться следующие правила:

1. каждый distinct resident, являющийся компонентом VPN-GATE, имеет Space-local component
   spec в соответствующем Component Annex; external residents отдельного VPN-GATE spec не требуют;
2. каждый component spec в Annex соответствует resident occurrence из дерева этого Space;
3. parent-child relation существует только в дереве `Residents` и не выводится из порядка
   или heading depth specs;
4. каждый `@Resident`, являющийся компонентом VPN-GATE, имеет хотя бы одну непосредственно
   востребованную извне точку API, отмеченную `@` в его component spec; boundary API external
   resident'а описывается его Space contract без искусственного VPN-GATE spec;
5. каждая строка Space `API` разрешается либо в конкретную `@`-точку API resident'а из
   `Residents`, либо в явно объявленную `@`-точку boundary-capability Artifact;
6. internal method без `@` не должен появляться как Space API только потому, что его parent
   экспортирует другой метод;
7. marker `@` относится к occurrence/API относительно данного Space и не является частью
   canonical component name в Annex heading;
8. каждый Artifact, на который ссылается interaction или component spec, объявлен в
   `Artifacts` текущего Space либо явно является boundary target другого Space;
9. каждая нижняя техническая связь Driver/Reader/Executor заканчивается на объявленном
   Artifact либо на явной Space boundary;
10. `Interactions` и `Component diagram` представляют один и тот же граф; при
    расхождении `Interactions` является источником истины.

Нарушение этих правил считается структурным finding документа даже тогда, когда underlying
implementation технически работает.

### 2.7. Artifacts

Artifact — объект, состояние или доступная способность реальности, находящаяся внутри
Space и представляющая самостоятельный предмет observation, management и/или использования
resident'ами. Artifact не является компонентом: Driver/Reader/Executor может наблюдать,
изменять или использовать Artifact, но от этого Artifact не получает component API и не
становится resident'ом.

При **прямом проектировании** Artifact inventory выводится из той реальности Space,
которую необходимо наблюдать, изменять или использовать для реализации требований. На
практике эту потребность удобно выявлять через проектирование responsibilities/engines с
абстрактными lower contracts: предметы этих contracts становятся кандидатами в Artifacts
до выбора concrete backend и наполнения его деталями реальной среды.

При **reverse-engineering** уже существующей архитектуры направление инвертируется:
фактические Reader/Driver/Executor contracts используются как основной источник для
восстановления того, какие Artifacts реализация действительно наблюдает, изменяет или
использует. Полученный список затем проверяется на архитектурную самостоятельность и
очищается от случайных implementation details.

В обоих проходах предметное знание о том, «что вообще существует в сети/Linux», само по
себе не создает Artifact. Обратное тоже верно: локальная capability, через которую resident
реально взаимодействует с boundary (например IP portal), может быть Artifact даже без
отдельного management API, если именно на ней заканчивается осмысленная local-side
interaction.

Space не следует отождествлять с конкретным техническим контейнером его текущей реализации.
Например Linux network namespace может быть одним из Artifacts, материализующих
`Private network`, но сам Space является архитектурной областью и не исчезает из модели,
когда этот Artifact еще не создан или уже удален. Lifecycle machinery в таком случае
создает, проверяет, приводит к требуемому состоянию или удаляет materialization Artifacts,
а не «создает/уничтожает Space» как архитектурное понятие.

Раздел `Artifacts` перечисляет самостоятельные объекты реальности Space. Для каждого
Artifact следует указывать характер доступа там, где он полезен для чтения:

- `observed` — VPN-GATE только наблюдает объект;
- `managed` — VPN-GATE изменяет объект;
- `observed, managed` — VPN-GATE и наблюдает, и изменяет его.

Физическое расположение объекта в Linux, файле, namespace, nft table или другом контейнере
само по себе не определяет artifact hierarchy.

### 2.7.1. Иерархия Artifacts

Artifact следует показывать child'ом другого Artifact только тогда, когда это отражает
архитектурную семантику observation/management, а не физическую вложенность реализации.

Parent-child relation оправдана, если lower Artifacts совместно образуют один управляемый
объект/способность либо их lifecycle, invariants или проверяемый postcondition **конститутивно**
определяются контрактом parent Artifact. Несколько разных Drivers могут при этом управлять
разными lower частями одного parent Artifact.

Самой зависимости недостаточно. Если higher capability лишь требует другого самостоятельного
Artifact как prerequisite/reference, но не определяет его identity/lifecycle/ownership как
свою часть, такой Artifact остается sibling, а зависимость показывается в `Interactions`.
Иначе artifact tree превращается в dependency graph.

И наоборот, нахождение нескольких объектов внутри одного Linux namespace, nft table,
процесса или другого implementation container не делает их автоматически parent/child.
Если их можно независимо наблюдать и/или управлять ими через самостоятельные контракты,
они остаются соседними Artifacts. Границы Backend/Driver/Executor также не определяют
artifact hierarchy: несколько engines могут работать с разными проекциями одного Artifact,
а один composite engine может технически обслуживать несколько самостоятельных Artifacts.

Например один функциональный Artifact может состоять из нескольких independently
materialized частей:

```text
return-affinity state
    ├── nft flow-association state
    └── RPDB mark-dispatch state
```

Иерархия здесь выражает общий управляемый postcondition, а не тот факт, где именно Linux
хранит каждую часть.

### 2.7.2. Artifact и граница Space

Нижняя техническая связь компонента должна заканчиваться на том Artifact, который компонент
фактически наблюдает, использует или изменяет, либо на явной границе с другим Space.

Не следует придумывать локальный Artifact только для того, чтобы визуально завершить
стрелку к чужой среде. Но и удаленная предметная цель не становится Artifact текущего Space,
если компонент взаимодействует с ней через уже настроенную локальную транспортную
способность.

Для active probe это различие выглядит так:

```text
Private network
    ActiveProbeDriver
        -> VPN-side IP portal
             -> boundary interaction
                  -> VPN external ends.@vpn-interface endpoint
```

Driver отправляет и принимает IP из `Private network` через `VPN-side IP portal`;
VPN-interface endpoint является server-side API соседнего Space. Сам факт, что пакет в итоге проверяет удаленную
доступность, не переносит Driver или remote target в `Private network`.

### 2.7.3. Transition Space и прозрачная граница

Transition Space («тамбур») определяется не физическим местом его текущей реализации, а
контрактом перехода между двумя соседними средами. Его artifacts могут физически находиться
по разные стороны Linux namespace/process/device boundary и от этого не становятся artifacts
соседних Spaces.

«Дверь» перехода остается частью transition Space даже тогда, когда ее concrete endpoint
физически расположен внутри соседней среды. Для соседнего Space штатно установленный
transition может быть прозрачен: local portal воспринимается как прямая граница с дальней
средой, а внутренняя machinery тамбура раскрывается только при рассмотрении самого
transition Space.

Transition Space может быть lifecycle-dominant: основная самостоятельная семантика состоит
в observation/materialization/removal exact перехода, тогда как established steady state
почти не требует собственного data-plane management. Пока отдельный gate не является
реальным independently managed contract, состояние `established` включает пригодность
перехода для требуемого handoff; будущие `open/closed` режимы не следует добавлять
предвосхищением возможной реализации.

При разборе implementation, который одним lifecycle transaction пересекает несколько
Spaces, transaction boundary не переносится автоматически в artifact ownership. Каждый
наблюдаемый/изменяемый факт раскладывается по тому Space, чей контракт обязан сохранять
его при замене реализации перехода.

### 2.8. Interactions и Component diagram

Раздел `Interactions` является первичным проверяемым представлением графа текущего Space.
Он должен позволять восстановить, кто с кем взаимодействует и на каком resident/API/Artifact
заканчивается связь. Конкретная табличная раскладка может уточняться, но каждая строка должна
однозначно задавать source, interaction и target.

При structural review должны выполняться как минимум следующие правила:

1. каждый resident, участвующий в поведении Space, появляется в interaction graph;
2. каждый внешний `@`-вход соответствует boundary interaction с другим Space;
3. нижняя техническая связь Driver/Reader/Executor заканчивается либо на объявленном
   Artifact текущего Space, либо на явной границе с соседним Space;
4. interaction не ссылается на неизвестный resident, Artifact или Space;
5. Space API соответствует boundary edges interaction graph.

`Component diagram` является производной визуализацией того же графа и располагается
последним в описании Space. Соседние Spaces на диаграмме показываются black boxes: диаграмма
раскрывает внутренность только текущего Space.

При изменении архитектуры первично изменяется `Interactions`; diagram затем
перерисовывается/регенерируется из той же структуры. Несовпадение таблицы и diagram является
ошибкой документации; до исправления нормативным считается `Interactions`.

### 2.9. Размещение component specs

В целевой форме документа сначала описываются все Spaces: их границы, API, `Residents`,
`Artifacts`, `Interactions` и `Component diagram`. Подробные component specs
располагаются после карты Spaces как Annexes, а не вставляются между описаниями Spaces.

Каждому Space соответствует стабильная буква Annex. Заголовок не дублирует слово `Space`:

```text
# Annex C. Private network components

## C.001 NetworkPolicyAdapter
## C.002 NetworkPolicyEnforcer
...
```

Annex содержит плоский набор specs. Component hierarchy задается только деревом
`Residents` соответствующего Space и не кодируется ни порядком specs, ни глубиной
заголовков.

Буква Annex принадлежит Space. Если компонент архитектурно переезжает в другой Space,
меняется и его адрес в structured document. Для `<partial>` каждый Space содержит
собственный local spec соответствующей occurrence; скрытого общего spec поверх Spaces нет.

Для крупного проекта Annex может быть вынесен в отдельный документ без изменения этой
адресации и семантики.

Inline component specs между Space sections не используются: карта Spaces остается
непрерывной, а подробные specs находятся только в соответствующих Annexes.

Для materialized component spec поддерживается двунаправленная implementation trace.

Полный production-code edge хранится в `design/NG3/implementation-traceability.md`: каждый
production implementation unit обязан там ровно один раз разрешаться в один или несколько
Annex/spec IDs. Component-local блок `Implementation` остается кратким списком основных
entry/reference units и не обязан дублировать полный lower implementation graph. Локальный
`Architecture:` marker в таком unit является полезной самодокументацией и обязателен для
unit, явно перечисленного в component-local `Implementation`.

Нормативная requirement trace остается в component spec. Requirement IDs в code comment
допустимы как convenience, но не являются вторым источником истины. Production unit без
нормального requirement path допускается только как явно описанный `Architecture debt` в
полном trace manifest; такой debt является finding и должен быть видимым механической
проверке.

Таким образом минимальная цепочка reverse trace имеет вид:

```text
code
    -> implementation trace manifest
    -> Annex X.YYY component spec
    -> Implements / Constrained by
    -> requirement
```

Если один implementation unit обслуживает несколько component occurrences, marker перечисляет
каждый из них явно. File placement, import graph или имя Linux primitive сами по себе не
считаются архитектурной traceability.



Канонический heading component spec записывает стабильный ID в квадратных скобках, например
`## [A.011] ProtectiveModeManager`. Обычное текстовое упоминание использует `A.011`.
Если ID является текстом гиперссылки, допустима обычная Markdown-форма
`[A.011](...)`; она не является каноническим spec heading.

Каждая requirement-связь в каноническом блоке `Implements` имеет явный статус
материализации:

- [`full`] — вся текущая архитектурная обязанность данного компонента по указанному R/C
  материализована в рабочей реализации продукта и имеет требуемую для этой обязанности
  трассировку на реализацию и подтверждающие материалы;
- [`partial`] — материализована только часть текущей архитектурной обязанности компонента;
  конкретный отсутствующий остаток обязан быть явно описан в этом component spec;
- [`none`] — материализация текущей архитектурной обязанности компонента в рабочей реализации
  отсутствует; component spec обязан явно назвать отсутствующую часть и применимое условие,
  ограничение или другую причину, если она существует.

Этот статус относится только к вкладу данного компонента в R/C и не заменяет статус
требования. Фактическое исполнение требования определяется по совокупности всех обязательных
архитектурных вкладов с учетом применимых ограничений. Изменение реализации внутри уже
заявленного `full`, `partial` или `none` не требует редакции архитектуры, пока не
меняется сам статус или архитектурная обязанность.

Поэтому Requirement со статусом [`open`] может иметь один или несколько component edges
[`full`] и оставаться [`open`], пока достаточный architecture closure всего узла еще не
принят. [`full`] означает полноту **локальной обязанности данного компонента по edge**, а
не closure Requirement целиком.

### 2.9.1. Stable evidence references

Стабильная архитектура ссылается на executable/review evidence только через IDs из
`design/NG3/evidence-index.md` вида `EV-00000`, `EV-00010`, ... . Шаг 10 оставляет
пространство для поздних вставок без перенумерации существующих ссылок.

Конкретные CI workflow/run IDs, commit SHAs и experiment result artifacts принадлежат записи
evidence index либо связанному review/result artifact. Они не являются стабильными адресами
архитектурного решения.

Component-local поле `Evidence:` является **необязательной ссылочной поверхностью**, а не
признаком существования evidence как такового. Оно используется, когда устойчивый EV-адрес
полезно показать непосредственно в spec; отсутствие локального поля не отменяет accepted
shared/cross-component evidence и само по себе не меняет `full|partial|none`. Если поле
`Evidence:` присутствует, оно содержит только зарегистрированные `EV-xxxxx` адреса.

### 2.9.2. Lower technical-boundary reuse

Lower Machinery переиспользуется только при совпадении **полного технического контракта**,
а не потому, что разные owners вызывают один executable или Linux subsystem.

- Driver может объединять свои Reader/Executor operations, если их отдельное выделение не
  дает независимой переиспользуемой/заменяемой границы.
- Отдельный Reader/Executor вводится только при самостоятельной архитектурной ценности:
  exact reuse, независимая замена/тестирование или заметное упрощение нескольких callers.
- Raw `run(argv)` / stdin-script runner остается implementation primitive ниже component
  model и не считается generic Executor.
- Generic `NftDriver`, `IpRouteDriver`, `SysctlDriver` или универсальные
  route/rule Readers не вводятся без совпадающего owner-safe контракта. Ownership,
  generation-stability checks, reserved-resource classification и допустимые mutations
  остаются в узких lower boundaries.
- `Backend` сохраняется только для реальной stateless композиции нескольких lower
  responsibilities/mechanisms. Узкая граница одного technical mechanism contract является
  Driver; самостоятельная read-only operation — Reader.

Текущая Release-1 realization применяет это правило так:

- shared `LinuxStructuralRoutingDriver` переиспользуется payload/probe routing там, где
  route mutation contract действительно совпадает;
- NG3 nft namespace inventory является отдельным Reader;
- structural-policy, composite-nft, probe-routing и stack-return-affinity остаются
  Backend-композициями;
- narrow nft scaffold/owner, route-priority и host-managed-routing boundaries являются
  Drivers.

**Evidence:** `EV-00010`.



### 2.9.3. Target production-runtime language boundary

**Covers:** `VPNG-D001-R1.R1.R8.R1`, `VPNG-D001-R1.R1.R8.R2`.

Rust является target implementation boundary, а не component role и не источником product
semantics. Финальная stable production runtime boundary включает configuration normalization,
lifecycle/runtime state, policy calculation/reconciliation, VPN-path observation и
OS/network-state observation/actuation. Для release, который заявляет соответствие этой
финальной boundary, non-exempt runtime responsibilities должны выполняться Rust
implementation; Python reference не может оставаться скрытой dependency этих обязанностей.

Текущий `design/NG3/code/python/rou/` остается executable reference/evidence, пока
семантика и applicability доказываются. Disposable experiments, CI/evidence harnesses, test
fixtures, build/install tooling, code generation и research/reference implementations могут
использовать другой подходящий язык и не мигрируют только ради production-language rule.

Production Rust по умолчанию safe. `unsafe`/memory-unsafe FFI допустимы только на узкой
необходимой lower boundary, с явным soundness invariant и focused evidence; ими нельзя
обходить ownership/state invariants, выразимые safe Rust.

Host-routing helper language exception и Python-completion ordering задаются уже принятыми
`VPNG-D001-R1.R1.R8.C1`, `VPNG-D001-R1.R1.R8.C2`, `VPNG-D001-R1.R1.R8.C3` и остаются
implementation-replacement constraints, а не поводом менять component semantics.


### 2.9.4. Deliberately omitted machinery

Текущая архитектура намеренно не вводит универсальные механизмы, для которых нет
самостоятельного принятого Requirement/Constraint. Это применение
`VPNG-D001-R1.R1.R1`, а не обещание никогда не вводить такие механизмы.

Без нового принятого требования или обнаруженного необходимого контракта не вводятся:

- global event journal или generic reliable replay bus;
- universal revision/epoch framework;
- global availability state machine или attempt-history storage;
- отдельный route-priority Manager или отдельный availability route writer;
- independent global lifecycle Engine/LifecycleManager;
- configuration super-object, объединяющий внутренние состояния всех subsystem;
- universal probe-mechanism framework шире узкого `ActiveProbeDriver` contract;
- kernel-specific routing allocation objects в upper Managers;
- generic Linux subsystem Drivers/Readers только ради общей формы вызова.

Конкретные компоненты могут появиться позже, если новый принятый requirement делает их
необходимыми. До этого отсутствие такой machinery считается частью минимально достаточной
архитектуры, а не незакрытым architecture gap.

## 2.10. Closed requirement architecture coverage index

Этот индекс закрывает requirement -> architecture направление там, где requirement является
parent/root либо cross-cutting contract и поэтому не должен искусственно приписываться одному
component spec. Он не дублирует Statement: каждая группа указывает реальные архитектурные
owners/sections, через которые реализуется соответствующее обязательство.

### Managed VPN routing and supported VPN integration

**Requirements:** `VPNG-U001`, `VPNG-U001-R1`, `VPNG-U001-R1.R3`,
`VPNG-U001-R1.R3.C1`, `VPNG-U001-R1.R3.C1.R1.R1`,
`VPNG-U001-R1.R3.C1.R1.R2`, `VPNG-U001-R1.R3.C3`,
`VPNG-U001-R1.R3.C3.R1`, `VPNG-U001-R1.R3.R6`,
`VPNG-U001-R1.R3.R6.R1`, `VPNG-U001-R1.R3.R6.R2`.

**Architecture coverage:** STACK `PayloadTrafficManager`, Private
`NetworkPolicyAdapter`/`VPNPathAdapter`, ordinary-side transition, Space
`VPN external ends`, A.001 lifecycle composition and the evidence-backed OpenVPN/systemd
integration boundary. Bounded client transport/control admission is normalized by A.002 and
materialized through C.001 local-integration policy; server transport publication uses the
two-postcondition C.001 managed-local admission plus E.001 host publication mapping. VPN
runtime remains externally provisioned/supervised where the integration contract says so;
VPN-GATE owns its own network policy rather than VPN-specific configuration.

### Ordinary-host integration and helper scope

**Requirements:** `VPNG-U001-R2.R1`, `VPNG-U001-R2.R1.R1`,
`VPNG-U001-R5`, `VPNG-U001-R5.R1`, `VPNG-U001-R5.R1.R1`,
`VPNG-U001-R5.R2.C1`.

**Architecture coverage:** Annex E `HostRoutingContribution` plus Spaces
`VPN-GATE-managed host state` and `Ambient host and external world`. Core forwarding does
not require the peaceful helper when administrator routing satisfies the host-integration
contract. Aggressive authoritative helper semantics remain outside Release-1; E.002
explicitly prevents peaceful helper machinery from silently acquiring them. Current aggressive
architecture is separated into E.003/E.004 and remains constrained out of Release 1 by
`VPNG-U001-R5.R2.C1`; it is not folded into the peaceful helper.

### Aggressive host routing and administrative protective mode

**Requirements:** `VPNG-U001-R5.R2`, `VPNG-U001-R5.R2.R1`,
`VPNG-U001-R5.R2.R2`, `VPNG-U001-R5.R2.R3`,
`VPNG-U001-R5.R2.R3.R1`, `VPNG-U001-R5.R2.R3.R2`,
`VPNG-U004-R5`, `VPNG-U004-R5.R1`, `VPNG-U004-R5.R2`,
`VPNG-U004-R5.R3`, `VPNG-U004-R5.R4`.

**Architecture coverage:** E.003 `AggressiveHostRoutingManager` owns continuous aggressive
semantics and escalation; child E.004 `AggressiveHostRoutingEnforcer` owns bounded composite
routing + escape-protection convergence with fail-closed ordering. A.011
`ProtectiveModeManager` owns source-scoped public protective requests, continuous
confirmation and safe release; C.010 `ProtectivePayloadGate` owns the single
Private-network containment gate. `EV-00040` подтверждает необходимость проверять
фактическую маршрутизационную гарантию и независимо блокировать выход через обычный путь;
`EV-00030` подтверждает выбранный единый механизм защитного режима.

### Human configuration and Device/Profile policy model

**Requirements:** `VPNG-U001-R4`,
`VPNG-U001-R1.R4`, `VPNG-U001-R1.R4.R1`, `VPNG-U001-R1.R4.R2`,
`VPNG-U001-R1.R4.R2.R1.C1`,
`VPNG-U001-R4.R5.R1`, `VPNG-U001-R4.R5.R2`,
`VPNG-U001-R4.R5.R3`, `VPNG-U001-R4.R5.R4`,
`VPNG-U001-R4.R4.R1`, `VPNG-U001-R4.R4.R1.C1`,
`VPNG-U001-R4.R4.R2`, `VPNG-U001-R4.R4.R2.R1`,
`VPNG-U001-R4.R4.R3`, `VPNG-U001-R4.R4.R4`,
`VPNG-U001-R4.R4.R4.R2`, `VPNG-U001-R4.R4.R4.R3`,
`VPNG-U001-R4.R4.R4.R4`, `VPNG-U001-R4.R4.R4.R4.C1`,
`VPNG-U001-R4.R4.R5`, `VPNG-U001-R4.R4.R6`,
`VPNG-U001-R4.R4.R6.R1`, `VPNG-U001-R4.R4.R6.R2`,
`VPNG-U001-R4.R4.R6.R2.R1`, `VPNG-U001-R4.R4.R6.R2.R2`,
`VPNG-U001-R4.R4.R6.R2.R3`, `VPNG-U001-R4.R4.R6.R2.R4`,
`VPNG-U001-R4.R4.R6.R2.R5.C1`,
`VPNG-U001-R4.R4.R6.R3`, `VPNG-U001-R4.R4.R6.R4`,
`VPNG-U001-R4.R4.R6.C1`.

**Architecture coverage:** A.002 `ConfigurationAdapter` owns strict human representation
normalization and reference validation; A.005 `PayloadPolicyCalculator` preserves
Device/Profile semantic separation; C.001/C.003 materialize normalized firewall/NAT/
publication policy without leaking Linux IDs into user intent. Ordered fields remain ordered
semantic input; set-like declarations and disabled placeholders do not acquire hidden runtime
meaning.

### Inbound source identity, packet matching and return affinity

**Requirements:** `VPNG-U001-R3`, `VPNG-U002-R2.R1.R3`,
`VPNG-U003-R4`.

**Architecture coverage:** A.005/C.001/C.003 preserve literal payload source/destination/type
matching before managed source translation; Profile source identity translation remains
inside the managed policy boundary rather than rewriting the meaning of the policy match.
C.001-owned return-affinity state preserves the accepted VPN ingress routing domain for
established return traffic instead of reclassifying it onto another allowed path.

### Explicit VPN traffic policy and inbound first-release bound

**Requirements:** `VPNG-U002`, `VPNG-U002-R2`, `VPNG-U002-R2.R2.R2`,
`VPNG-U002-R2.R3.C1`, `VPNG-U002-R2.R3.C1.R1`.

**Architecture coverage:** A.002/A.005 define explicit Profile/Device intent and pre-actuation
validation; A.004 derives current membership only from valid bindings; C.004 proves current
endpoint bindings; C.001/C.003 materialize only allowed traffic. Release-1 multi-path
inbound/bidirectional capacity is rejected during normalization rather than guessed after
runtime discovery.

### Multi-path preference and availability adaptation

**Requirements:** `VPNG-U003`, `VPNG-U003-R3`, `VPNG-U003-R3.R1.R1`,
`VPNG-U003-R3.R2.R1`, `VPNG-U003-R3.R5.R1`, `VPNG-U003-R3.R5.R2`,
`VPNG-U003-R3.R6.R3.R1.C1`.

**Architecture coverage:** A.004 `PayloadTrafficManager`, A.006
`AvailabilityPriorityCalculator`, A.007 `AvailabilityProbeAgent` and C.008
`ActiveProbeDriver`. Baseline order and stable current binding identity are preserved;
availability is only a negative priority modifier with bounded degradation/recovery
confirmation. Release-1 physical probe mechanism is ICMP only.

### Safety, recovery and operator truth

**Requirements:** `VPNG-U004`, `VPNG-U004-R4.R6`,
`VPNG-U004-R5.C1`, `VPNG-M001-R1.R1.R2.R1`,
`VPNG-M001-R1.R1.R3.R1`, `VPNG-M001-R1.R1.C1.R1`, `VPNG-M001-R2`.

**Architecture coverage:** C.003 exact/fail-closed enforcement and C.005 forwarding barrier
provide restrictive failure behavior; A.004/A.007 and alpha reconciliation perform finite
cadence fresh observation/recovery for authoritative active state; A.001 owns bounded
lifecycle recovery/cleanup; A.008/A.009 expose truthful current status and A.010 provides
separate event/reaction history without making logs the source of current truth.
Administrator-facing recovery documentation must preserve the ownership split between
authoritative product state, external integration state and peaceful-helper contributions
returned to administrator control.

### Runtime service privilege boundary

**Coverage nodes:** `VPNG-M001-R5`, `VPNG-M001-R5.R1`, `VPNG-M001-R5.R1.R1`,
`VPNG-M001-R5.R1.R2`, `VPNG-M001-R5.R2`, `VPNG-M001-R5.R3`,
`VPNG-M001-R5.C1`.

**Architecture coverage:** это cross-cutting deployment/runtime boundary, а не новая STACK
component role. Target service packaging/supervision обязаны выбирать минимально достаточный
service account privilege tier; любое расширение от ordinary non-root к restricted sudoer,
unrestricted sudoer или root требует явного rationale согласно requirement hierarchy.
Filesystem access, необходимый выбранному non-root service account, является частью
administrator-facing deployment contract и поэтому должен быть перечислен в публикуемой
admin documentation и проходить применимую documentation-driven acceptance. Разовые
installer/upgrade/admin operations не становятся частью long-running service privilege
boundary только потому, что используют `sudo`/root.

Для первого release эта boundary нормативно исключена из обязательного release gate
`VPNG-M001-R5.C1`; поэтому отсутствие non-root service realization само по себе не является
Release-1 architecture gap. Когда release scope впервые не использует это исключение,
конкретный service-unit/deployment realization и необходимая lower privilege mechanism должны
получить отдельную architecture/evidence review до заявления conformance.

### Published user and operator documentation boundary

**Coverage nodes:** `VPNG-M001-R6`, `VPNG-M001-R6.R1`, `VPNG-M001-R6.R2`,
`VPNG-M001-R6.R3`, `VPNG-M001-R6.R4`.

**Architecture coverage:** это cross-cutting documentation boundary, а не новая STACK
component role. Набор архитектурно значимых компонентов, для которых требуется документация,
определяется принятой Space/component architecture; документационная структура не создает
новые product components и не изменяет их responsibilities.

`PROJECT-CONVENTIONS.md` §1.6 владеет публикуемой структурой `docs/`, web-представлением,
языковым контрактом и правилами согласования английской и русской версий. Содержание
документации должно следовать действующим Requirements/Constraints, принятой архитектуре,
установленному состоянию реализации и применимому evidence; документация не является
самостоятельным источником новых возможностей, контрактов или support claims.

System-level concepts/operations/reference описывают общесистемные и операторские контракты,
а component documentation сохраняет соответствие архитектурно значимым компонентам и их
границам ответственности. Версия/состояние продукта, а также различие между поддерживаемыми,
реализованными, проверенными и еще не подтвержденными возможностями должны выводиться из
актуальной architecture/implementation/evidence/release state, а не предполагаться по наличию
текста или примера.

Release-specific обязательные operator paths проходят documentation-driven acceptance по
релизной методике `PROJECT-CONVENTIONS.md`; experiment/review/evidence artifacts могут
подтверждать документируемое поведение, но не заменяют публикуемую пользовательскую или
эксплуатационную документацию. Наличие этого architecture coverage само по себе не утверждает,
что полный комплект документации уже materialized или принят: полнота и актуальность
документации проверяются отдельно применимым evidence/review.

### Maintainability, continuity, evidence and development boundaries

**Coverage nodes:** `VPNG-D001-R1`, `VPNG-D001-R1.R1`, `VPNG-D001-R1.R1.R2`,
`VPNG-D001-R1.R1.R3.R5`, `VPNG-D001-R1.R1.R3.R4`,
`VPNG-D001-R1.R1.R3.R4.R1`, `VPNG-D001-R1.R1.R4`,
`VPNG-D001-R1.R1.R6.R1`, `VPNG-D001-R1.R1.R6.R2`,
`VPNG-D001-R1.R1.R7.R1`, `VPNG-D001-R1.R1.R8`,
`VPNG-D001-R1.R1.R8.R1`, `VPNG-D001-R1.R1.R8.R2`,
`VPNG-D001-R1.R1.R8.R3`, `VPNG-D001-R3`, `VPNG-D001-R3.R1`,
`VPNG-D001-R3.R1.R1`, `VPNG-D001-R3.R2`, `VPNG-D001-R3.R3`,
`VPNG-D001-R3.C1`, `VPNG-M001-R4`, `VPNG-M001-R4.C1`, `VPNG-M001-R4.C2`.

**Architecture coverage:** the Space/component decomposition and `design/component-model.md`
localize responsibilities and lower mechanism boundaries; §2.9 implementation trace,
`design/NG3/implementation-traceability.md` and the EV index provide bidirectional
trace/evidence; binding/interface generation contracts preserve cross-boundary identity;
supported VPN applicability gates live in `VPN external ends`; §2.9.2 defines exact-contract
lower reuse rather than generic frameworks; §2.9.3 defines the production-language boundary.
Requirement semantic changes therefore require re-review of their indexed architecture
coverage before implementation proceeds. Release-model process obligations
`VPNG-D001-R3`, `.R1`, `.R2`, `.R3`, `.C1`, `VPNG-M001-R4`, `.C1` and `.C2`
are materialized by `PROJECT-CONVENTIONS.md` §10; the M-class constraints
classify the operator/maintenance beneficiary of the compatibility lifecycle rather than the
actor implementing the release rule; runtime observability for `VPNG-D001-R3.R1.R1` belongs to
A.008 and is [`full`] for Release-1 / 0.1.0: the canonical root `VERSION` value is
published by the supported JSON and compact-text current-status presentations.

**Evidence:** `EV-00010`.



## 3. Форма описания Space

Каждый Space оформляется отдельным разделом.

Минимальная форма:

```text
# <Space>

<краткое описание назначения и границы>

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

`Residents`, `Artifacts` и `Interactions` обязательны для законченного Space.
`Component diagram` располагается последним и является производной визуализацией
`Interactions`.

Раздел `API` может быть опущен, если краткое описание Space уже однозначно отсылает к API
помеченных `@` resident'ов и отдельный список ничего не добавляет.

## 4. Component Annexes

Целевая структура component specs задана в §2.9: specs всех Spaces собираются после
описаний Spaces в Annexes и остаются плоскими относительно `Residents`.

Каждый resident, являющийся компонентом VPN-GATE, получает отдельный Space-local spec с описанием ответственности, API,
requirement traceability, архитектурных решений и при необходимости unresolved
`Findings`. `@` получают только те точки component API, которые непосредственно входят
в API соответствующего Space.

`Architectural decisions` содержит только принятые решения, которые в текущей structured
decomposition действительно принадлежат этому component spec. Перенос решения из
`design/NG3/architecture.md` сам по себе не меняет его semantics, requirement traceability
или evidence.

`Findings` является ненормативным блоком обнаруженных проблем decomposition/placement/
ownership. После разрешения finding принятый результат переносится в правильный Space,
resident/artifact/interaction или component spec; активный structured document не должен
выдавать finding за принятое решение.

Текущие Annexes A–G следуют карте Spaces один к одному. Каждый resident, являющийся
компонентом VPN-GATE, имеет Space-local spec; external residents остаются описаны только
контрактами соответствующего Space и не получают искусственных VPN-GATE component specs.



# STACK

Внутренняя control-plane среда VPN-GATE. Здесь живут semantic Engines и Machinery,
которые принимают/нормализуют intent, поддерживают текущую payload-policy проекцию,
управляют явно переданным продукту lifecycle Devices, планируют наблюдение availability,
оркестрируют bounded lifecycle и собирают truthful
runtime status. STACK не является data-plane network namespace: воздействие на сетевую
реальность выполняется через API соседних Spaces.

API

    @ProductLifecycleControl.start(...) — выполнить bounded startup и сообщить success только после требуемых readiness/safety postconditions.
    @ProductLifecycleControl.stop(...) — выполнить bounded containment/cleanup и сообщить success только после требуемых cleanup postconditions.
    @ProductLifecycleControl.restart(...) — скомпозировать stop + новый start из authoritative state.
    @ProductLifecycleControl.reload(...) — optional supported operation; отсутствует в текущей alpha и не подменяется скрытым restart.
    @ProtectiveModeManager.request_active(source, ...) — установить source-scoped запрос защиты; success возвращается только после подтверждения полного protective postcondition.
    @ProtectiveModeManager.request_inactive(source, ...) — снять запрос только данного source; gate может быть снят лишь когда других active sources нет и normal release precondition подтвержден.
    @ProtectiveModeManager.current_state(∅) — вернуть текущий набор request sources и confirmed / problem protective state.
    @ConfigurationAdapter.normalize(...) — принять внешнее configuration representation и вернуть validated normalized domain intents.
    @ManagedDeviceManager.<current managed Device realization> — предоставить подтвержденное текущее состояние явно управляемого Device, включая базовое и integration-specific поколения.
    @RuntimeStatusAgent.<current snapshot publication> — предоставить текущую user-facing status projection.
    @RuntimeStatusTextRenderer.render(snapshot) — получить обязательный compact human-readable Devices/Profiles report; delivery surface остаётся заменяемой.

Residents

1. `@ProductLifecycleControl` *Direct procedural Machinery product lifecycle; не является Engine и не вводит самостоятельную lifecycle policy/state machine.*
2. `@ConfigurationAdapter` *Direct boundary от external configuration representation к validated normalized domain intents.*
    1. `AvailabilityDescriptionResolver` *Pure Calculator, разрешающий Profile/Device availability description без runtime topology inference.*
3. `PayloadTrafficManager` *Manager текущей semantic payload-policy среды: structural intent, binding projection, availability confirmation и effective path order.*
    1. `PayloadPolicyCalculator` *Pure Calculator structural payload policy из normalized intent и уже подтвержденных внешних фактов.*
    2. `AvailabilityPriorityCalculator` *Pure Calculator effective path order из current membership, availability problem state, active path и reserve semantics.*
4. `@ManagedDeviceManager` *Manager жизненного цикла только тех Devices, управление VPN которых явно передано VPN-GATE; владеет потребностью в базовой VPN-реализации и ее подтвержденным поколением.*
    1. `ManagedDeviceDemandCalculator` *Pure Calculator совокупной структурной потребности в managed Devices из нормализованного намерения и свежо наблюдаемого присутствия путей; не выполняет lifecycle mutation.*
5. `@ProtectiveModeManager` *Manager явного защитного режима продукта: владеет запрошенным/подтвержденным состоянием режима, continuous confirmation и безопасным выходом.*
6. `AvailabilityProbeAgent` *Agent ongoing availability observation; планирует bounded checks и публикует normalized evidence, но не управляет наблюдаемой внешней доступностью.*
7. `@RuntimeStatusAgent` *Agent current-only status composition из authoritative owner snapshots; не актуирует наблюдаемые domains.*
    1. `@RuntimeStatusTextRenderer` *Direct Calculator, чисто преобразующий RuntimeStatusSnapshot в нормативный compact Devices/Profiles text report.*

Artifacts

1. `accepted normalized intent` *(observed, managed)* — текущие validated Device/Profile/availability/helper intents, от которых разрешено строить dependent desired state. Это не глобальный mutable config object и не копия external file syntax.
2. `payload semantic state` *(observed, managed)* — текущая owner projection `PayloadTrafficManager`.
    1. `structural payload intent` *(observed, managed)*
    2. `Device binding projection` *(observed, managed)* — bounded current logical binding state, а не endpoint inventory.
    3. `availability confirmation state` *(observed, managed)*
    4. `effective path-order state` *(observed, managed)* — current active path/effective order; не per-flow affinity.
3. `availability observation context` *(observed, managed)* — current requested subjects, cadence, bounded in-flight identities/generation tokens и diagnostics `AvailabilityProbeAgent`.
4. `controller ownership/readiness session` *(observed, managed)* — bounded procedural lifecycle state, включая retained single-controller ownership и текущий READY/cleanup result. Его наличие не превращает lifecycle в Engine.
5. `protective mode state` *(observed, managed)* — current source-scoped request set и confirmed/problem projection public protective mode; подтвержденный active state требует exact `Private network.protective payload gate state`.
6. `managed Device lifecycle state` *(observed, managed)* — текущая потребность в явно управляемых Devices, желаемое поколение их базовой VPN-конфигурации и подтвержденная базовая VPN-реализация; состояние внешне управляемых Devices здесь не хранится.
7. `runtime status snapshot` *(observed, managed)* — current-only composition authoritative snapshots; не event history и не system-of-record.

Interactions

| From | Interaction | To |
| --- | --- | --- |
| `Operator.OperatorClient` / deployment control | `start / stop / restart / optional reload` | `@ProductLifecycleControl` |
| `Operator.OperatorClient` / authorized automation | request protective active / inactive | `@ProtectiveModeManager` |
| `VPN-GATE-managed host state.@AggressiveHostRoutingManager` | add/remove its own protective request around unrecoverable aggressive-routing failure/recovery | `@ProtectiveModeManager` |
| `@ProductLifecycleControl` | acquire/release single-controller ownership and maintain bounded session | `controller ownership/readiness session` |
| `Ambient host and external world.@ExternalConfigurationSource` | candidate configuration representation | `@ConfigurationAdapter` |
| `@ConfigurationAdapter` | resolve normalized availability descriptions | `AvailabilityDescriptionResolver` |
| `@ConfigurationAdapter` | accepted normalized domain intents | `accepted normalized intent` |
| `@ProductLifecycleControl` | validate/load candidate intent before dependent mutation | `@ConfigurationAdapter` |
| `@ProductLifecycleControl` | preflight/ensure/destroy managed data-plane environment | `Private network.@ManagedNetworkEnvironmentLifecycle` |
| `@ProductLifecycleControl` | establish/remove ordinary-side managed boundary through the same current lifecycle transaction | `Ordinary-side transition.@ManagedNetworkEnvironmentLifecycle` |
| `@ProductLifecycleControl` | converge/cleanup enabled host-side contribution | `VPN-GATE-managed host state.@HostRoutingContribution` |
| `@ProductLifecycleControl` | activate/cleanup desired lower network policy | `Private network.@NetworkPolicyAdapter` |
| `@ProductLifecycleControl` | при остановке продукта потребовать отсутствие всех управляемых Devices и дождаться подтвержденной очистки до уничтожения Private network | `@ManagedDeviceManager` |
| `accepted normalized intent` | current structural inputs | `PayloadTrafficManager` |
| `accepted normalized intent` | явное намерение управлять Device; отсутствие означает внешнее владение | `@ManagedDeviceManager` |
| `PayloadTrafficManager` | текущая проекция, подтверждающая отсутствие зависимого использования Device политикой полезного трафика | `@ManagedDeviceManager` |
| `@ManagedDeviceManager` | привести к требуемому состоянию и наблюдать явно принадлежащую VPN-GATE базовую VPN-реализацию | `VPN external ends.@ManagedVPNAdapter` |
| `@ManagedDeviceManager` | хранить и обновлять подтвержденное поколение базовой реализации | `managed Device lifecycle state` |
| `@ManagedDeviceManager` | подтвержденная базовая реализация и нормализованный набор пиров | `VPN external ends.@WireGuardPeerManager` |
| `VPN external ends.@WireGuardPeerManager` | подтвержденное/problem состояние пиров и поколение реализации | `@ManagedDeviceManager` |
| `@ManagedDeviceManager` | текущая реализация Device, включая integration-specific generation | `PayloadTrafficManager` / `AvailabilityProbeAgent` / `@RuntimeStatusAgent` |
| `PayloadTrafficManager` | calculate structural semantic projection | `PayloadPolicyCalculator` |
| `PayloadTrafficManager` | calculate effective availability-dependent ordering | `AvailabilityPriorityCalculator` |
| `PayloadTrafficManager` | observe/verify current endpoint bindings | `Private network.@VPNPathAdapter` |
| `PayloadTrafficManager` | apply/reconcile current desired lower policy | `Private network.@NetworkPolicyAdapter` |
| `PayloadTrafficManager` | own/update current semantic state | `payload semantic state` |
| `payload semantic state` / `controller ownership/readiness session` | current normal-release precondition | `@ProtectiveModeManager` |
| `@ProtectiveModeManager` | converge/verify dedicated protective containment | `Private network.@ProtectivePayloadGate` |
| `@ProtectiveModeManager` | own/update requested and confirmed mode | `protective mode state` |
| `accepted normalized intent` / current bindings | synchronize requested observation subjects | `AvailabilityProbeAgent` |
| `AvailabilityProbeAgent` | own current check schedule/context | `availability observation context` |
| `AvailabilityProbeAgent` | execute one physical check | `Private network.@ActiveProbeDriver` |
| `AvailabilityProbeAgent` | `AvailabilityEvidence` InfoEvent | `PayloadTrafficManager` |
| `PayloadTrafficManager` | current payload projection InfoEvent | `@RuntimeStatusAgent` |
| `AvailabilityProbeAgent` | current observation/diagnostic InfoEvent | `@RuntimeStatusAgent` |
| `@ProductLifecycleControl` | lifecycle/readiness/cleanup projection | `@RuntimeStatusAgent` |
| `@RuntimeStatusAgent` | compose/update | `runtime status snapshot` |
| `@RuntimeStatusAgent` | current snapshot publication | `@RuntimeStatusTextRenderer` / other presentation environment |
| `@RuntimeStatusTextRenderer` | required compact human-readable Devices/Profiles text | `Operator.OperatorClient` / presentation environment |

Findings

1. `Status presentation boundary` — the compact Devices/Profiles text representation is
   now required by `VPNG-M001-R2.R2.*` and is owned by `RuntimeStatusTextRenderer`.
   The delivery mechanism remains replaceable: current alpha may publish `status.txt` beside
   `status.json`, but neither path is thereby a stable product API.
2. `Граница жизненного цикла управляемого Device` — `VPNG-U001-R1.R5*` создает
   потребность в долгоживущем Manager, но только для явно управляемых Devices.
   Общий порядок запуска и остановки продукта остается процедурной Machinery A.001 и не
   заменяется глобальным lifecycle Manager.

Component diagram

```text
+-------------------------- Operator / deployment --------------------------+
             | lifecycle control                         ^ status
             v                                           |
+------------+-------------------------------------------------------------+
|                                  STACK                                   |
|                                                                          |
| @ProductLifecycleControl ----------------------------+                   |
| @ProtectiveModeManager -------------------------+     |                   |
|       |                |               |        |    v                   |
|       |                |               |        | @RuntimeStatusAgent    |
|       |                |               |             ^                   |
|       v                |               |             | InfoEvents        |
| @ConfigurationAdapter  |               |      +------+---------+         |
|       |                |               |      |                |         |
|       v                |               | PayloadTrafficManager |         |
| AvailabilityDescriptionResolver       |      ^                |         |
|       |                                |      | evidence       |         |
| [accepted normalized intent] ----------+----> |                |         |
|                                              |                |         |
|                                     AvailabilityProbeAgent ----+         |
|                                              |                           |
|                 +----------------------------+------------------+        |
|                 |                                               |        |
+-----------------|-----------------------------------------------|--------+
                  |                                               |
       lower policy/lifecycle                              physical probe
                  |                                               |
        +---------v-------------------+             +-------------v---------+
        | Private network / transition|             | Private network       |
        | @ProtectivePayloadGate <-----+             | physical probe        |
        +-----------------------------+             +-----------------------+
                  |
                  +--------------------------> VPN-GATE-managed host state
```


# Ordinary-side transition

Прозрачный L3-переход между `Private network` и ordinary host-side сетевой средой.
Transition владеет «дверью», но не traffic-selection policy соседних Spaces. После успешного
establishment он не должен добавлять самостоятельную data-plane semantics: для
`Private network` открытый переход наблюдается как прямая host boundary, а для host-side
среды — как explicit managed L3 endpoint.

Текущая Release-1 realization — routed veth + Proxy ARP. Конкретный link type является
backend detail: архитектурный контракт перехода допускает другую lower realization без
изменения Device/Profile semantics или соседних Spaces.

API

    @ManagedL3BoundaryLifecycle.preflight(...) — read-only классифицировать transition как absent / established / conflict относительно существующей Private-network environment.
    @ManagedL3BoundaryLifecycle.ensure(...) — материализовать absent managed-L3 door либо подтвердить exact existing realization.
    @ManagedL3BoundaryLifecycle.destroy(...) — удалить owned transition realization и fresh-confirm отсутствие boundary.
    @managed L3 boundary realization.<private-side IP handoff> — passive bidirectional handoff к Private network.
    @managed L3 boundary realization.<host-side IP handoff> — passive bidirectional handoff к ordinary host network.

Отдельного `open/closed` API сейчас нет. `established` означает transport-ready L3 door с
подтвержденными handoff endpoints; готовность Private network использовать ordinary side
требует также exact portal state. Aggressive host-routing protection принадлежит `VPN-GATE-managed host state` E.003/E.004
и не меняет API самого transition.

Residents

1. `@ManagedL3BoundaryLifecycle` *Direct lifecycle Machinery ordinary-side transition: наблюдает, материализует и удаляет exact managed-L3 boundary realization независимо от lifecycle Private-network environment и portal.*

Artifacts

1. `managed L3 boundary realization` *(observed, managed)* — целостная установленная ordinary-side L3 «дверь». Current exact postcondition включает обе стороны selected boundary backend, их operational/backend invariants и host-side reachability contribution, необходимую самой границе. Конкретные veth peer identities, Proxy ARP, `rp_filter` и другие backend-specific детали не поднимаются в самостоятельные Artifacts, пока ими не требуется независимо управлять.

Состояния Artifact на этом уровне:

```text
absent
established
conflict
```

`established` включает exact transport/backend invariants и наличие обоих handoff endpoints. Готовность Private network использовать ordinary side дополнительно требует exact `ordinary-side IP portal` state в соседнем Space.
`conflict` означает, что наблюдаемая reality не может быть безопасно принята как owned
exact realization. Текущий lifecycle не обязан ремонтировать произвольную partial realization
in place.

Не принадлежат этому Space:

- stack-local IPv4 identity — собственная identity `Private network`;
- private-side default routing decision toward ordinary side — routing state `Private network`;
- remote Profile destination/SNAT routing selection на host — `VPN-GATE-managed host state` либо
  administrator-owned host state;
- host-global forwarding/firewall/NAT — ordinary host ownership, если отдельный helper
  contract явно не принимает конкретную часть этого state.

Interactions

| From | Interaction | To |
| --- | --- | --- |
| `STACK.@ProductLifecycleControl` | lifecycle `observe / establish / remove` | `@ManagedL3BoundaryLifecycle` |
| `@ManagedL3BoundaryLifecycle` | observe/materialize/remove exact boundary state | `managed L3 boundary realization` |
| `Private network.@ordinary-side IP portal.<IP handoff>` | bidirectional IP handoff | `@managed L3 boundary realization.<private-side IP handoff>` |
| `@managed L3 boundary realization.<host-side IP handoff>` | bidirectional IP handoff | `Ambient host and external world.@OrdinaryHostNetwork.<IP handoff>` |
| `VPN-GATE-managed host state.@peaceful host routing contribution.<selected host traffic>` | routes selected host traffic toward the explicit managed host endpoint | `@managed L3 boundary realization.<host-side IP handoff>` |

Component diagram

```text
+---------------------+
|        STACK        |
+----------+----------+
           |
           | lifecycle
           v
+----------+--------------------------------------------------+
| Ordinary-side transition                                   |
|                                                             |
| @ManagedL3BoundaryLifecycle                                  |
|           |                                                 |
|           | observe / establish / remove                    |
|           v                                                 |
| [ managed L3 boundary realization ]                         |
|          ^                         ^                        |
+----------|-------------------------|------------------------+
           | bidirectional IP        | selected host traffic /
           | handoff                 | host-side IP handoff
           |                         |
+----------+----------+    +---------+------------------------+
|   Private network   |    | Managed-host / ambient host     |
| ordinary-side       |    |                                 |
| IP portal           |    |                                 |
+---------------------+    +----------------------------------+
```


# Private network

Отдельная сетевая среда VPN-GATE, управляемая и наблюдаемая из STACK.
Она содержит принадлежащее VPN-GATE сетевое состояние data plane и локальные capabilities,
через которые ordinary-side и VPN-side среды становятся достижимы. Linux network namespace
является текущей materialization этого Space, но не самим Space.

API

    @ManagedNetworkEnvironmentLifecycle.preflight(...) — read-only классифицировать namespace/loopback materialization как absent / exact / conflict under protective containment.
    @ManagedNetworkEnvironmentLifecycle.ensure(...) — создать absent namespace/loopback materialization либо подтвердить exact existing state.
    @ManagedNetworkEnvironmentLifecycle.destroy(...) — удалить environment materialization после cleanup зависимых artifacts и fresh-confirm namespace absence.
    @OrdinarySidePortalLifecycle.observe(...) — наблюдать stack-local identity и ordinary-side default на current private-facing transition endpoint.
    @OrdinarySidePortalLifecycle.ensure(...) — converge exact stack-local identity + ordinary-side default после established transition.
    @OrdinarySidePortalLifecycle.cleanup(...) — удалить owned portal address/default state и fresh-confirm absence.
    @NetworkPolicyAdapter.observe_owned_policy(...) — вернуть свежую owner-scoped проекцию управляемой network policy.
    @NetworkPolicyAdapter.apply(...) — применить semantic desired policy и подтвердить postcondition.
    @NetworkPolicyAdapter.cleanup(...) — удалить owned policy scope и подтвердить его отсутствие.
    @VPNPathAdapter.observe_device_endpoints(...) — наблюдать текущие candidate VPN endpoints в Private network.
    @VPNPathAdapter.verify_path_binding(...) — подтвердить однозначный current binding logical path к endpoint.
    @ActiveProbeDriver.execute(...) — выполнить один bounded probe через заранее подтвержденный current VPN-side execution context.
    @ForwardingGate.observe(∅) — вернуть свежий authoritative state корневого IPv4 forwarding gate.
    @ForwardingGate.converge(...) — установить требуемое состояние gate и подтвердить его свежим наблюдением.
    @ProtectivePayloadGate.observe(∅) — свежим наблюдением подтвердить exact dedicated protective containment state.
    @ProtectivePayloadGate.converge(...) — установить ENABLED/DISABLED protective postcondition и подтвердить его свежим наблюдением.
    @ordinary-side IP portal.<IP handoff> — passive bidirectional ordinary-side data-plane handoff.
    @VPN-side IP portal.<IP handoff> — passive bidirectional VPN-side data-plane handoff.

Residents

1. `@ManagedNetworkEnvironmentLifecycle` *Direct lifecycle Machinery базовой Private-network materialization: namespace + loopback; не владеет transition door или portal address/routing.*
2. `@OrdinarySidePortalLifecycle` *Direct lifecycle Machinery ordinary-side portal realization: stack-local identity и ordinary-side default на exact current private-facing transition endpoint.*
3. `@NetworkPolicyAdapter` *Semantic boundary между policy клиентов из STACK и lower realization/convergence внутри Private network.*
    1. `NetworkPolicyLayoutCalculator` *Детерминированно распределяет internal routing/RPDB/metric/nft resources между semantic owner scopes.*
    2. `NetworkPolicyEnforcer` *Достигает и подтверждает переданный Adapter'ом desired lower network-policy state.*
4. `@VPNPathAdapter` *Boundary for fresh observation and verification of concrete VPN endpoints in Private network.*
5. `@ActiveProbeDriver` *Bounded lower execution одного активного probe через заранее подтвержденные probe-policy и endpoint facts.*
6. `@ForwardingGate` *Самостоятельный verified control корневого IPv4 forwarding barrier.*
    1. `ForwardingGateDriver` *Technical read/mutation boundary к managed-domain forwarding state.*
7. `@ProtectivePayloadGate` *Bounded Enforcer dedicated protective-mode containment: ordinary-boundary INPUT/OUTPUT и весь IPv4 FORWARD.*

Artifacts

1. `managed network environment realization` *(observed, managed)* — текущая Linux-materialization внутренней сетевой среды; не является самим Space.
    1. `network namespace instance` *(observed, managed)* — Linux network namespace instance.
    2. `loopback operational state` *(observed, managed)* — lifecycle invariant namespace loopback.
2. `stack-local IPv4 identity` *(observed, managed)* — собственная адресуемая service identity Private network. Она не является transit next-hop identity ordinary-side transition.
3. `ordinary-side default routing state` *(observed, managed)* — внутренняя routing decision, что ordinary-side IP достигается через текущую host boundary; current Linux realization — device-only default route.
4. `ordinary-side IP portal` — локальная capability передачи/приема IP через прозрачный `Ordinary-side transition`. Concrete endpoint двери принадлежит transition, даже когда физически расположен в managed namespace.
5. `VPN-side IP portal` — локальная capability отправки/приема IP через текущие VPN endpoints; не является конкретным path/interface/remote endpoint.
6. `VPN endpoint inventory` *(observed)* — fresh inventory concrete VPN endpoint generations внутри Private network, используемый для verified logical-path binding.
7. `IPv4 forwarding state` *(observed, managed)* — корневой forwarding barrier Private network.
8. `protective payload gate state` *(observed, managed)* — dedicated protective-mode containment state, отдельный от normal payload policy и structural `IPv4 forwarding state`.
9. `payload routing state` *(observed, managed)* — единый semantic lower state payload routing.
    1. `payload route state` *(observed, managed)*
    2. `payload RPDB state` *(observed, managed)*
10. `probe routing state` *(observed, managed)* — exact route+selector precondition path-specific probes.
    1. `probe route state` *(observed, managed)*
    2. `probe RPDB state` *(observed, managed)*
11. `nft policy scaffold` *(observed, managed)* — invariant owned nft table/base-chain structure, являющаяся prerequisite semantic policy owners, но не parent этих owners.
12. `Profile forwarding policy` *(observed, managed)*
13. `Device firewall policy` *(observed, managed)*
14. `payload NAT policy` *(observed, managed)*
15. `local publication policy` *(observed, managed)* — local INPUT/OUTPUT admission для Device publication внутри Private network.
16. `VPN integration local policy` *(observed, managed)* — bounded local transport admission, необходимая supported VPN integration.
17. `probe local admission policy` *(observed, managed)* — local policy, допускающая только exact probe execution/reply context.
18. `return-affinity state` *(observed, managed)* — общий postcondition association remote-initiated flow с исходным VPN routing domain.
    1. `return-affinity nft association/restore policy` *(observed, managed)*
    2. `return-affinity RPDB mark-dispatch state` *(observed, managed)*

`route-priority state` не является отдельным Artifact: priority machinery изменяет
свойства тех же `payload route state`. Аналогично readiness probe execution является
производным условием exact `probe routing state` + `probe local admission policy` +
current endpoint identity, а не самостоятельным `Probe IP transport` Artifact.

Interactions

| From | Interaction | To |
| --- | --- | --- |
| `STACK.@ProductLifecycleControl` | lifecycle preflight / ensure / destroy | `@ManagedNetworkEnvironmentLifecycle` |
| `@ManagedNetworkEnvironmentLifecycle` | observe/materialize/remove namespace + loopback | `managed network environment realization` |
| `STACK.@ProductLifecycleControl` | after transition establishment, observe/converge/cleanup portal realization | `@OrdinarySidePortalLifecycle` |
| `@OrdinarySidePortalLifecycle` | observe/converge/remove local service address | `stack-local IPv4 identity` |
| `@OrdinarySidePortalLifecycle` | observe/converge/remove ordinary-side default | `ordinary-side default routing state` |
| `@OrdinarySidePortalLifecycle` | requires exact current private-side transition endpoint | `Ordinary-side transition.@managed L3 boundary realization.<private-side IP handoff>` |
| `Ordinary-side transition.@managed L3 boundary realization.<private-side IP handoff>` | bidirectional IP handoff | `@ordinary-side IP portal.<IP handoff>` |
| `@ordinary-side IP portal.<IP handoff>` | ordinary→VPN payload is constrained by Profile forwarding, Device firewall, payload NAT and payload routing state | `@VPN-side IP portal.<IP handoff>` |
| `@VPN-side IP portal.<IP handoff>` | VPN→ordinary payload is constrained by Profile forwarding, Device firewall and payload routing; return-affinity preserves the selected routing domain where required | `@ordinary-side IP portal.<IP handoff>` |
| `VPN integration local policy` | bounds supported VPN underlay/control traffic using the ordinary-side handoff | `@ordinary-side IP portal.<IP handoff>` |
| `@ordinary-side IP portal.<IP handoff>` | DNAT-targeted local publication traffic is admitted only by exact local publication policy | `stack-local IPv4 identity` |
| `STACK.PayloadTrafficManager` / `STACK.@ProductLifecycleControl` | semantic observe/apply/cleanup | `@NetworkPolicyAdapter` |
| `@NetworkPolicyAdapter` | allocate internal lower resources | `NetworkPolicyLayoutCalculator` |
| `@NetworkPolicyAdapter` | converge desired lower policy | `NetworkPolicyEnforcer` |
| `NetworkPolicyEnforcer` | converge/verify payload dispatch and path routes | `payload routing state` |
| `@NetworkPolicyAdapter` | converge/verify dedicated probe route/RPDB owner through lower probe-routing machinery | `probe routing state` |
| `@NetworkPolicyAdapter` | observe/prepare invariant activation prerequisite through lower scaffold machinery | `nft policy scaffold` |
| `NetworkPolicyEnforcer` | converge/verify semantic nft owners | `Profile forwarding policy`, `Device firewall policy`, `payload NAT policy`, `local publication policy`, `VPN integration local policy`, `probe local admission policy` |
| `@NetworkPolicyAdapter` | converge/verify independently owned established-flow return-affinity postcondition under the shared safety barrier | `return-affinity state` |
| `NetworkPolicyEnforcer` | structural safety barrier | `@ForwardingGate` |
| `STACK.PayloadTrafficManager` | fresh endpoint observation / binding verification | `@VPNPathAdapter` |
| `@VPNPathAdapter` | observe current concrete endpoint generations | `VPN endpoint inventory` |
| `VPN external ends.@VPNChannel[].<vpn-interface endpoint>` | presence/replacement/removal changes the freshly observed endpoint set | `VPN endpoint inventory` |
| `STACK.AvailabilityProbeAgent` | execute one confirmed physical probe attempt | `@ActiveProbeDriver` |
| `VPN external ends.@WireGuardPeerManager` | подготовить/очистить отдельное owner-scoped предусловие проверки пира | `@NetworkPolicyAdapter` |
| `VPN external ends.@WireGuardPeerManager` | выполнить одну проверку постоянного /32 конкретного пира через current binding | `@ActiveProbeDriver` |
| `STACK.AvailabilityProbeAgent` | require confirmed probe execution precondition before invoking the Driver | `probe routing state`, `probe local admission policy`, `VPN endpoint inventory` |
| `@ActiveProbeDriver` | send/receive probe IP | `@VPN-side IP portal.<IP handoff>` |
| `@VPN-side IP portal.<IP handoff>` | bidirectional IP handoff | `VPN external ends.@VPNChannel[].<vpn-interface endpoint>` |
| `STACK.@ProductLifecycleControl` | lifecycle/preflight/stop containment | `@ForwardingGate` |
| `STACK.@ProtectiveModeManager` | observe/converge dedicated protective containment | `@ProtectivePayloadGate` |
| `@ProtectivePayloadGate` | own/verify | `protective payload gate state` |
| `@ForwardingGate` | technical read/mutation | `ForwardingGateDriver` |
| `ForwardingGateDriver` | read/write | `IPv4 forwarding state` |

Component diagram

```text
+----------------------------- STACK ------------------------------+
| lifecycle / policy / binding / probe clients                    |
+---------+--------------------+----------------------+------------+
          |                    |                      |
          v                    v                      v
+---------+--------------------------------------------------------+
|                         Private network                          |
|                                                                  |
| @ManagedNetworkEnvironmentLifecycle                             |
|      +--> [environment: namespace + loopback]                    |
| @OrdinarySidePortalLifecycle                                     |
|      +--> [stack-local identity] [ordinary default]              |
|                                                                  |
| @NetworkPolicyAdapter --> NetworkPolicyEnforcer                  |
|      |                    +--> [payload routing + nft policies]   |
|      +--> [probe routing]                                        |
|      +--> [nft scaffold]                                         |
|      +--> [return-affinity]                                      |
|                                                                  |
| @VPNPathAdapter -------> [VPN endpoint inventory]                |
| @ForwardingGate -------> ForwardingGateDriver -> [IPv4 forwarding]|
| @ProtectivePayloadGate -> [protective payload gate]               |
| @ActiveProbeDriver -------------------------------------+        |
|                                                        |        |
| @ordinary-side IP portal <==== managed payload =====> @VPN-side |
|          ^                    policy                    IP portal |
+----------|-----------------------------------------------|-------+
           |                                               |
           | IP                                            | IP
+----------+----------------+                   +----------+----------+
| Ordinary-side transition  |                   | VPN external ends   |
| @private-side IP handoff   |                   | @vpn-interface API  |
+----------------------------+                   +---------------------+
```

# VPN external ends

VPN-специфичная среда по другую сторону общих смыслов Device/Profile. Она содержит как
внешне подготовленные VPN-каналы, так и реализации, управление которыми явно передано VPN-GATE.
Физическое размещение не задает владение: один VPN-процесс может выполняться внутри
управляемом network namespace, оставаясь в этом Space. Владение его конфигурацией и жизненным
циклом определяется только явным режимом конкретного Device.

API

    @VPNChannel[].<vpn-interface endpoint> — bidirectional IP endpoint текущей VPN channel generation, доступный `Private network`.
    @VPNChannel[].<transport provenance> — optional integration-proven transport endpoint fact; отсутствует, если supported integration не умеет доказать его без inference.
    @VPNChannel[].<path route realization> — integration-specific capability, которая для exact verified PathBinding дает допустимую current Linux route shape (endpoint/gateway/onlink) без generic inference.
    @ManagedVPNAdapter.converge_present(desired_base) — для явно управляемого Device привести принадлежащую базовую VPN-конфигурацию/экземпляр к desired generation и fresh-confirm результат.
    @ManagedVPNAdapter.converge_absent(device_id) — удалить только принадлежащую VPN-GATE базовую VPN-реализацию и fresh-confirm отсутствие.
    @ManagedVPNAdapter.observe(device_id) — fresh-observe exact owned base realization без неявного adoption внешнего экземпляра.
    @WireGuardPeerManager.<current realization publication> — публиковать confirmed/problem peer-realization с поколением, не меняющим LogicalPathId.
    @WireGuardPeerOwnershipEnforcer.converge(desired) — bounded converge полного desired AllowedIPs peer-owner state с fresh verification.

Residents

1. `@VPNChannel[]` *Конкретный экземпляр поддерживаемой VPN-интеграции. Он может оставаться полностью внешне управляемым либо, после явного включения управления для Device, иметь базовую реализацию под управлением VPN-GATE.*
2. `@ManagedVPNAdapter` *Direct Adapter от нормализованного контракта управляемого Device к подготовке, запуску, остановке и свежему подтверждению базовой реализации конкретной VPN-технологии.*
3. `@WireGuardPeerManager` *Manager изменяемого владения общим префиксом для управляемого WireGuard: наблюдает пригодность пиров, выбирает текущего владельца и публикует подтвержденное поколение реализации.*
    1. `@WireGuardPeerOwnershipEnforcer` *Direct Enforcer полного требуемого состояния владельца в `AllowedIPs`; не выбирает пира и не планирует проверки.*

Artifacts

1. `VPN-specific configuration` — конфигурации конкретной VPN-технологии. Для внешнего Device она остается принадлежащей администратору; для явно управляемого Device VPN-GATE владеет только своим точно ограниченным экземпляром/путем конфигурации и не превращает его содержимое в Device/Profile policy.
2. `VPN channel runtime/session state` — состояние процесса/службы/сессии VPN. Внешний режим оставляет его внешнему lifecycle owner; режим управления VPN-GATE допускает изменение только через D.001 и только в пределах явно принятого области владения Device.
3. `VPN endpoint generation` *(observed by VPN-GATE)* — current concrete interface generation, которую channel предоставляет в `Private network`; identity включает фактическую interface generation и не наследуется same-name replacement автоматически.
4. `remote path availability property` *(observed)* — внешнее сетевое свойство, которое активные checks пытаются наблюдать относительно configured normalized criterion/target; VPN-GATE его не актуирует.
5. `transport endpoint provenance` *(optional, observed)* — доказанный integration-specific transport fact exact current channel generation; не выводится из interface name/peer/ambient routes.
6. `path route-realization capability` — integration-specific available capability/contract, связывающая exact verified PathBinding с route next-hop semantics. Для доказанной direct-device integration результат имеет `gateway=none`, `onlink=false`, `dev=current endpoint`; эта форма не переносится автоматически на другие integrations.
7. `managed VPN base realization` *(observed, managed)* — подтвержденное D.001 состояние принадлежащих VPN-GATE protocol configuration + service/session generation; успешная команда сама по себе таким состоянием не является.
8. `WireGuard peer readiness properties` *(observed)* — техническая пригодность отдельных configured peer members, наблюдаемая через их постоянные in-tunnel probe /32; это не Profile business availability.
9. `WireGuard peer realization` *(observed, managed)* — exact подтвержденное состояние владельца общего префикса и поколение реализации для одного текущего управляемого `wg0`; изменение владельца или базового поколения инвалидирует прежний контекст поколения.

`VPN endpoint inventory` не дублируется здесь: это локальная fresh observation projection
в `Private network`. Аналогично availability confirmation/hysteresis принадлежат STACK,
а не наблюдаемой внешней среде.

Interactions

| From | Interaction | To |
| --- | --- | --- |
| `Operator.OperatorClient` | provision VPN-specific configuration / stack-specific service integration | `@VPNChannel[]` |
| `Ambient host and external world.@systemd` | start/stop/restart explicitly bound supported VPN service/cgroup | `@VPNChannel[]` |
| `STACK.@ManagedDeviceManager` | desired managed base realization / cleanup | `@ManagedVPNAdapter` |
| `@ManagedVPNAdapter` | create/update/stop only explicitly owned protocol configuration and service/session | `@VPNChannel[]` / `managed VPN base realization` |
| `STACK.PayloadTrafficManager` | confirmed current PathBinding for managed wg0 | `@WireGuardPeerManager` |
| `STACK.@ManagedDeviceManager` | confirmed managed WireGuard base realization / desired peer set | `@WireGuardPeerManager` |
| `@WireGuardPeerManager` | materialize distinct peer-probe precondition | `Private network.@NetworkPolicyAdapter` |
| `@WireGuardPeerManager` | execute one exact peer-specific /32 check | `Private network.@ActiveProbeDriver` |
| `@WireGuardPeerManager` | converge selected shared-prefix owner | `@WireGuardPeerOwnershipEnforcer` |
| `@WireGuardPeerOwnershipEnforcer` | fresh observe / complete-state wg set / fresh verify | `WireGuard peer realization` |
| `@WireGuardPeerManager` | опубликовать подтвержденное/problem состояние и поколение реализации | `STACK.@ManagedDeviceManager` |
| `@VPNChannel[]` | maintain protocol-specific runtime/session | `VPN channel runtime/session state` |
| `@VPNChannel[]` | realize current concrete endpoint generation | `VPN endpoint generation` |
| `Private network.@VPNPathAdapter` | fresh observe / verify current endpoint identity | `@VPNChannel[].<vpn-interface endpoint>` |
| `Private network.@VPNPathAdapter` | optionally consume proven integration transport fact | `@VPNChannel[].<transport provenance>` |
| `Private network.@NetworkPolicyAdapter` | consume exact route realization for an already verified binding; never infer gateway/onlink generically | `@VPNChannel[].<path route realization>` |
| `@VPNChannel[].<vpn-interface endpoint>` | bidirectional tunneled IP handoff | `Private network.@VPN-side IP portal.<IP handoff>` |
| `@VPNChannel[]` | VPN underlay IP exits/enters ordinary side | `Private network.@ordinary-side IP portal.<IP handoff>` |
| `STACK.AvailabilityProbeAgent` via `Private network.@ActiveProbeDriver` | configured active observation | `remote path availability property` |
| `Ambient host and external world.@systemd` | supported deployment stop removes bound process/cgroup and endpoint before managed-domain teardown | `VPN channel runtime/session state` / `VPN endpoint generation` |

Release-1 support boundary сохраняется без изменения: существующие внешне управляемые
OpenVPN/systemd и другие опубликованные интеграции не становятся управляемыми автоматически.
Новый D.001 применяется только после явного включения управления для Device. Поддержка управляемой конкретной
VPN technology требует собственного integration contract и applicability evidence; общий
interface shape не дает такого права. `EV-00050` подтверждает нижний WireGuard-механизм
peer ownership, но не определяет пользовательский формат секретов или реализацию диспетчера служб D.001.

Component diagram

```text
+----------------------------- STACK --------------------------------+
| ManagedDeviceManager        PayloadTrafficManager / ProbeAgent     |
+-----------+--------------------------+------------------------------+
            |                          ^
            v                          | realization generation
+-----------+--------------------------+------------------------------+
|                       VPN external ends                             |
|                                                                     |
| @ManagedVPNAdapter --> @VPNChannel[] --> [base realization]        |
|                              |                                      |
|                              +--> [vpn-interface endpoint]          |
|                                                                     |
| @WireGuardPeerManager                                                |
|      | peer probes --> Private network.@ActiveProbeDriver           |
|      +--> @WireGuardPeerOwnershipEnforcer                           |
|              +--> [WireGuard peer realization + generation]        |
+------------------------------+--------------------------------------+
                               |
                               | tunneled IP
                               v
+------------------------------+--------------------------------------+
| Private network: @VPNPathAdapter / policy / probe execution         |
+---------------------------------------------------------------------+
```

# VPN-GATE-managed host state

Явно owned часть ordinary-host network state. Этот Space существует потому, что VPN-GATE
имеет ограниченные host-side postconditions, которые нельзя ни прятать внутрь
`Private network`, ни смешивать с administrator-owned ambient host. В Release 1 здесь
сосуществуют два owner scope: обязательная при запрошенной server publication host mapping
и optional peaceful host-routing contribution. Отдельный явно включаемый aggressive owner
scope определен архитектурой, но ограничен из Release 1 требованием `VPNG-U001-R5.R2.C1`.

API

    @HostPublicationAdapter.observe(...) — fresh observation отдельного host-publication owner scope.
    @HostPublicationAdapter.apply(...) — converge desired host publication mappings и fresh verify.
    @HostPublicationAdapter.cleanup(...) — удалить только owned host-publication objects и подтвердить отсутствие.
    @HostRoutingContribution.converge(∅) — установить complete lifecycle-scoped peaceful host-routing contribution.
    @HostRoutingContribution.cleanup(∅) — удалить только still-identifiable owned contribution.
    @AggressiveHostRoutingManager.activate(...) — установить и подтвердить initial aggressive postcondition и начать continuous ownership.
    @AggressiveHostRoutingManager.deactivate(∅) — прекратить continuous ownership, безопасно снять routing capture и затем escape protection.
    @AggressiveHostRoutingManager.current_state(∅) — вернуть current confirmed / degraded / problem projection.
    @host publication mapping state.<selected publication traffic> — passive host-side mapping point для explicitly selected publication surface.
    @peaceful host routing contribution.<selected host traffic> — passive dispatch point optional helper scope.

Residents

1. `@HostPublicationAdapter` *Самостоятельный semantic Adapter host-side Device publication mapping; он потребляет тот же normalized publication intent, но не является occurrence `Private network.NetworkPolicyAdapter`.*
2. `@HostRoutingContribution` *Direct lifecycle Machinery optional peaceful helper. Current Release-1 realization — `LinuxPeacefulHostRoutingContribution`; continuous host-routing supervision отсутствует.*
3. `@AggressiveHostRoutingManager` *Manager continuous ownership явно включенной aggressive host-routing области.*
    1. `AggressiveHostRoutingEnforcer` *Bounded Enforcer составного postcondition: managed delivery подтверждена, non-managed escape запрещен.*

Artifacts

1. `host publication mapping state` *(observed, managed)* — отдельный ownership-marked host DNAT/publication scope, переводящий только явно выбранную local host publication surface в current stack-local publication target.
2. `peaceful host routing contribution` *(observed, managed)* — complete lifecycle-scoped host-routing state для выбранного helper traffic scope.
    1. `helper destination route state` *(observed, managed)* — remote Profile destinations и при необходимости Profile-SNAT identity routes в dedicated helper table.
    2. `helper dispatch RPDB state` *(observed, managed)* — selector-scoped preserve-main + helper lookup pairs и absolute managed-boundary bypass.
3. `aggressive host-routing state` *(observed, managed)* — current desired/confirmed/problem projection continuous aggressive owner.
    1. `aggressive routing state` *(observed, managed)* — owned route/RPDB realization требуемой managed delivery.
    2. `aggressive escape-protection state` *(observed, managed)* — independently verifiable fail-closed state, запрещающий managed scope уйти через non-managed egress.

Эти Artifacts не являются children общего «host networking» Artifact: у них разные semantic
owners, lifecycle и postconditions. Общая Linux namespace лишь physical container.

Не принадлежат этому Space:

- host-global IPv4 forwarding;
- foreign/admin routing, RPDB, nft firewall/NAT;
- ordinary host interface/address lifecycle;
- managed L3 door itself — `Ordinary-side transition`.

Interactions

| From | Interaction | To |
| --- | --- | --- |
| `STACK.@ProductLifecycleControl` / runtime policy assembly | after exact managed local admission, apply desired Device publication mapping | `@HostPublicationAdapter` |
| `@HostPublicationAdapter` | observe/converge/cleanup distinct owner scope | `host publication mapping state` |
| `@HostPublicationAdapter` | observe host forwarding/interface/address prerequisites without ownership | `Ambient host and external world.@OrdinaryHostNetwork.<host network observation>` |
| `Ambient host and external world.@OrdinaryHostNetwork.<IP handoff>` | inbound traffic to selected local publication surface | `@host publication mapping state.<selected publication traffic>` |
| `host publication mapping state` | DNAT toward current stack-local service/publication identity through managed boundary | `Ordinary-side transition.@managed L3 boundary realization.<host-side IP handoff>` |
| `STACK.@ProductLifecycleControl` | build/converge enabled helper contribution | `@HostRoutingContribution` |
| `@HostRoutingContribution` | converge/cleanup | `peaceful host routing contribution` |
| `STACK.@ProductLifecycleControl` | activate/deactivate configured aggressive helper against current managed-boundary generation | `@AggressiveHostRoutingManager` |
| `@AggressiveHostRoutingManager` | bounded converge/verify current desired aggressive state | `AggressiveHostRoutingEnforcer` |
| `AggressiveHostRoutingEnforcer` | converge/verify owned routing + escape-protection state | `aggressive host-routing state` |
| `AggressiveHostRoutingEnforcer` | observe effective host routing facts without ownership | `Ambient host and external world.@OrdinaryHostNetwork.<host network observation>` |
| `@AggressiveHostRoutingManager` | request global protective mode after unrecoverable/unconfirmed local guarantee | `STACK.@ProtectiveModeManager` |
| `Ambient host and external world.@OrdinaryHostNetwork.<IP handoff>` | selected host traffic enters helper-owned RPDB scope | `@peaceful host routing contribution.<selected host traffic>` |
| `peaceful host routing contribution` | route selected traffic to explicit managed host endpoint | `Ordinary-side transition.@managed L3 boundary realization.<host-side IP handoff>` |
| `Ordinary-side transition.@managed L3 boundary realization.<host-side IP handoff>` | traffic emitted from Private network bypasses helper recapture and resumes ordinary host routing | `Ambient host and external world.@OrdinaryHostNetwork.<IP handoff>` |

Publication machinery may observe host-global forwarding as an external prerequisite and
report publication unready, but current ownership does not authorize enabling it. Peaceful
host routing is lifecycle-scoped: Release 1 owns start/update/stop contribution only;
administrator changes between lifecycle operations are not helper drift and do not justify a
Manager.

Component diagram

```text
+---------------------------- STACK --------------------------------+
| runtime policy assembly              @ProductLifecycleControl     |
+-----------+-----------------------------------+--------------------+
            | publication mapping               | helper lifecycle
            v                                   v
+-----------+--------------------------------------------------------+
|                  VPN-GATE-managed host state                       |
|                                                                    |
| @HostPublicationAdapter      @HostRoutingContribution              |
| @AggressiveHostRoutingManager -> AggressiveHostRoutingEnforcer      |
|              |                                |                    |
|              v                                v                    |
| [host publication mapping]      [peaceful host routing contribution]|
|                                  [aggressive routing + escape state] |
|              |                                |                    |
+--------------|--------------------------------|--------------------+
               |                                |
               v                                v
+---------------------------+        +------------------------------+
| Ordinary-side transition  |        | Ordinary-side transition     |
+---------------------------+        +------------------------------+
               ^
               |
+--------------+----------------------------------------------------+
|                Ambient host and external world                    |
| forwarding/interfaces/routes not explicitly owned above           |
+-------------------------------------------------------------------+
```


# Ambient host and external world

Обычный host и внешний IP-мир за пределами явно owned VPN-GATE state. Этот Space является
источником/приемником ordinary-side traffic и предоставляет host/deployment mechanisms,
которыми VPN-GATE может пользоваться или которые может наблюдать, но не получает право
менять их только потому, что они влияют на его работу.

API

    @OrdinaryHostNetwork.<IP handoff> — ordinary-side IP environment, связанная с managed boundary.
    @OrdinaryHostNetwork.<host network observation> — наблюдение interface/address/routing/forwarding prerequisites там, где это требуется owned contracts.
    @systemd.<unit lifecycle> — selected Release-1 deployment/service-management interface для controller и explicitly bound VPN services.
    @ExternalConfigurationSource.read(...) — предоставить external configuration representation; current deployment may realize this as host file input.

Residents

1. `@OrdinaryHostNetwork` *Administrator/kernel-owned ordinary host network environment: interfaces, addresses, routing/RPDB, forwarding и foreign firewall/NAT.*
2. `@systemd` *Selected Release-1 deployment/service manager; обеспечивает controller readiness ordering и lifecycle explicitly bound VPN service units/cgroups.*
3. `@ExternalConfigurationSource` *Replaceable source external configuration representation consumed by STACK configuration boundary.*

Artifacts

1. `ordinary host interface/address state` *(observed where required; not core-managed)*.
2. `administrator routing/RPDB state` *(used; not core-managed)* — включает ordinary main/default и любые foreign policy rules вне явно reserved VPN-GATE owner scopes.
3. `host-global IPv4 forwarding state` *(observed where required; not core-managed)*.
4. `foreign host firewall/NAT state` *(not managed)*.
5. `ordinary external IP connectivity` — external network reality reachable through host; VPN-GATE не принимает ее ownership.
6. `deployment service state` — systemd controller/VPN unit state and ordering owned by deployment/service manager.
7. `external configuration representation` — operator-maintained input representation, из которой STACK строит normalized intent.

Явно owned host publication/helper objects исключены отсюда и находятся в
`VPN-GATE-managed host state`. Managed L3 door исключена и находится в
`Ordinary-side transition`.

Interactions

| From | Interaction | To |
| --- | --- | --- |
| `Ordinary-side transition.managed L3 boundary realization` | bidirectional ordinary-side IP handoff | `@OrdinaryHostNetwork` |
| `@OrdinaryHostNetwork` | ordinary traffic / underlay connectivity | `ordinary external IP connectivity` |
| `VPN-GATE-managed host state.@HostPublicationAdapter` | observe forwarding/interface/address prerequisites only | `@OrdinaryHostNetwork` |
| `Operator.OperatorClient` | create/change external configuration representation | `@ExternalConfigurationSource` |
| `@ExternalConfigurationSource` | candidate representation | `STACK.@ConfigurationAdapter` |
| `Operator.OperatorClient` | start/stop/restart controller deployment | `@systemd` |
| `@systemd` | invoke/contain controller service lifecycle and wait for readiness semantics | `STACK.@ProductLifecycleControl` |
| `Operator.OperatorClient` | start/stop/restart supported stack-specific VPN service | `@systemd` |
| `@systemd` | supervise explicitly bound VPN process/cgroup | `VPN external ends.@VPNChannel[]` |
| `@systemd` | reverse dependency/order stops the bound VPN unit before controller final managed-domain teardown | `VPN external ends.@VPNChannel[]` / `STACK.@ProductLifecycleControl` |

Этот Space намеренно остается широким: ordinary host и внешний ordinary IP world не
разделяются только из-за количества Linux/network objects. Новая boundary потребуется лишь
при появлении самостоятельной VPN-GATE-visible/managed semantics, которой нужен собственный
контракт.

Component diagram

```text
+---------------------------- Operator ------------------------------+
| config / lifecycle / VPN-service commands                          |
+----------+----------------------+----------------------------------+
           |                      |
           v                      v
+----------+-----------+   +------+----------------------------------+
| ExternalConfigSource|   | systemd                                  |
+----------+-----------+   +------+----------------+-----------------+
           |                      |                |
           v                      v                v
+----------+-----------+     +----+-----+   +------+-----------------+
|        STACK         |     |  STACK   |   | VPN external ends      |
+----------------------+     +----------+   +------------------------+

+-------------------------------------------------------------------+
|               Ambient host and external world                     |
|                                                                   |
| @OrdinaryHostNetwork                                              |
|   [interfaces/addresses] [admin routing/RPDB] [host forwarding]   |
|   [foreign firewall/NAT]                                          |
|              |                                                    |
|              v                                                    |
|      [ordinary external IP connectivity]                          |
+--------------^----------------------------------------------------+
               |
               | ordinary-side IP
+--------------+-------------------+
| Ordinary-side transition          |
+-----------------------------------+
```


# Operator

Человеческая либо automation-среда, задающая deployment/product intent и потребляющая
наблюдаемое состояние продукта. Operator не является владельцем внутреннего semantic
runtime state VPN-GATE и не получает implicit authority над managed lower state в обход
опубликованных control/configuration boundaries.

Residents

1. `OperatorClient` *Человек или automation, использующие документированные configuration, lifecycle, VPN-onboarding и status/diagnostic surfaces.*

Artifacts

1. `operator configuration intent` *(managed by operator)* — желаемая Device/Profile/helper configuration до ее проверки STACK.
2. `VPN onboarding intent` *(managed by operator)* — VPN-specific configuration/service preparation, остающаяся отделенной от VPN-GATE Device/Profile policy.
3. `observed product status` *(observed)* — current truthful status/diagnostic projection, а не источник authoritative runtime truth.

Interactions

| From | Interaction | To |
| --- | --- | --- |
| `OperatorClient` | edit/provide candidate product configuration | `Ambient host and external world.@ExternalConfigurationSource` |
| `OperatorClient` | product `start / stop / restart / supported update` through deployment/control mechanism | `Ambient host and external world.@systemd` / `STACK.@ProductLifecycleControl` |
| `OperatorClient` / authorized automation | request protective active / inactive and inspect current mode result | `STACK.@ProtectiveModeManager` |
| `OperatorClient` | prepare stack-specific VPN service/config according to supported onboarding contract | `VPN external ends.@VPNChannel[]` |
| `OperatorClient` | VPN service start/stop/restart through selected service manager | `Ambient host and external world.@systemd` |
| `STACK.@RuntimeStatusAgent` / presentation environment | current status/diagnostics | `OperatorClient` |
| `OperatorClient` | inspect current result; choose later explicit action if required | `observed product status` |

Не существует interaction «Operator напрямую исправляет owned kernel state» как нормального
product API. Root/admin intervention вне supported boundaries остается внешним вмешательством
и может привести к containment/unready state; оно не превращается в штатную management
semantics.

Component diagram

```text
+-------------------------------------------------------------------+
|                              Operator                             |
|                                                                   |
| OperatorClient                                                    |
|    | config             | lifecycle/protective control | VPN onboarding |
|    |                    |                           |                |
|    +--------------------+---------------------------+------------+   |
|                                                           ^   |   |
|                                                status ----+   |   |
+---------------------------------------------------------------|---+
            |                    |                    |          |
            v                    v                    v          |
+-----------+-----------+  +-----+------+  +----------+-------+  |
| External config source|  |   systemd   |  | VPN external ends|  |
+-----------------------+  +-----+------+  +------------------+  |
                                |                                |
                                v                                |
                         +------+----------------+               |
                         |       STACK           |---------------+
                         | lifecycle / status    |
                         +-----------------------+
```



# Annex A. STACK components

## [A.001] ProductLifecycleControl

Direct procedural Machinery, coordinating independent lifecycle operations and their dependency
order without merging their ownership or cleanup into one technical method. It does not
introduce a long-lived lifecycle Engine or independent lifecycle policy.

**Implements:**
- `VPNG-U004-R4.R4` — [`full`]
- `VPNG-U004-R4.R5` — [`full`]
- `VPNG-M001-R1` — [`full`]
- `VPNG-M001-R1.R1` — [`full`]
- `VPNG-M001-R1.R1.R1` — [`full`]
- `VPNG-M001-R1.R1.R3` — [`full`]
- `VPNG-M001-R1.R1.R4` — [`full`]
- `VPNG-M001-R1.R1.R5` — [`full`]
- `VPNG-M001-R1.R1.R6` — [`full`]
- `VPNG-M001-R1.R1.R6.R1` — [`full`]
- `VPNG-M001-R1.R1.R6.R2` — [`full`]
- `VPNG-M001-R1.R1.R6.R3` — [`full`]
- `VPNG-M001-R2.R1.R3` — [`full`]
- `VPNG-M001-R2.R1.R4` — [`full`]
- `VPNG-M001-R2.R1.R5` — [`full`]
- `VPNG-D001-R1.R1.R1` — [`full`]

**Constrained by:**
- `VPNG-M001-R1.R1.C1`

Implementation

    design/NG3/code/python/rou/controller_startup.py — current bounded ordering of stack/transition/policy startup operations.
    design/NG3/code/python/rou/controller_stop.py — current bounded ordering of independent cleanup operations.
    design/NG3/code/python/rou/controller_restart.py — stop-then-start composition without hidden resume state.
    design/NG3/code/python/rou/alpha_runtime.py — daemon/bootstrap composition, host helpers/publication and final systemd readiness/termination boundary.

Current alpha normal reconciliation uses one bounded composition:
fresh C.004 presence -> A.013/A.012 managed-presence and release-plan preparation ->
fresh normal binding -> payload/full probe-plane convergence -> D.002 realization and
dependent A.007 confirmation -> guarded exact retirement -> mandatory fresh nonrecursive
F2 reconvergence whenever lower state was affected. Undemanded managed instances are
released only after dependent lower state is confirmed removable, including D.003 dynamic
ownership. A release attempt is never the final published state by itself: affected state is
freshly observed and converged again before final effective/status admission.

The same normal reconciliation path is reused by startup, periodic audit and the
protective-mode explicit normal-release precondition. Startup does not publish READY until
the required presence, normal policy and applicable D.002/A.007 postconditions are confirmed.
A.001 owns only this procedural ordering. Structural demand, survivor/retirement selection
and release authorization remain owned by A.013/A.012; ProductLifecycleControl does not
become a second reclaim-policy owner.

**Current-model note:** source implementation and evidence historically used D.002
peer/group terminology. In current architecture the same orchestration point applies to the
current D.002 realization model after its exact-subnet refactor; A.001 does not define that
realization structure.


**Evidence:** `EV-00000`, `EV-00240`, `EV-00300`, `EV-00310`

API

    @start(...) — выполнить product startup через независимые lifecycle operations с соблюдением dependency order.
    @stop(...) — выполнить product shutdown, пытаясь очистить независимые areas отдельно и удерживая основной процесс до teardown STACK.
    @restart(...) — stop + новый start из authoritative post-stop state.
    @reload(...) — optional management operation; если surface ее предоставляет, она не может молча означать restart.

Architectural decisions

1. `Procedural coordinator, not lifecycle monolith`
   *Product lifecycle задает partial order независимых операций, но не превращает bootstrap, STACK, ordinary-side transition и host helpers в один общий lifecycle object или один cleanup method.*

2. `Startup dependency order`
   *Bootstrap получает ownership/validated intent; базовая materialization STACK должна существовать до ordinary-side transition. Зависимые host-side exposure/helper operations выполняются только после их prerequisites.*

3. `Shutdown dependency order`
   *Ordinary-side transition и независимые host helpers/exposure могут быть погашены раньше STACK и не обязаны очищаться одним методом. Основной daemon process не завершается, пока teardown STACK не завершен либо не получен явный failure outcome: иначе живущие в STACK VPN-процессы могут остаться без управляющей среды.*

4. `Independent cleanup attempts`
   *Failure одной cleanup area не отменяет bounded attempts других independent owned domains. Success соответствующей операции требует свежего подтверждения ее собственного postcondition.*

5. `Intermediate statuses are local contracts`
   *Имена промежуточных состояний (`done`, `complete` и т.п.) не являются compatibility boundary alpha. Они могут меняться вместе с декомпозицией; сохраняться должны ordering, ownership, safety и final product-operation semantics.*

6. `Single-controller ownership`
   *Lifecycle удерживает один hardened lifetime ownership token/session. Startup, interrupted cleanup и stop не могут обходить этот ownership contract.*

7. `Restart adds no mechanism`
   *Restart не сохраняет скрытый cross-stop token, command journal или resume state; после подтвержденного stop обычный start заново получает ownership и строит state из fresh reality.*

8. `Replaceable control surface`
   *CLI/systemd/socket/API являются deployment mechanisms вне component semantics. Alpha вправе не иметь distinct reload, если changed configuration применяется поддержанным restart path.*

## [A.002] ConfigurationAdapter

Direct Adapter между внешним configuration representation и validated normalized domain
intents. Он является единственной границей, где human-facing grammar превращается в
semantic Device/Profile/binding/policy/availability contracts.

**Implements:**
- `VPNG-U001-R4.R1` — [`full`]
- `VPNG-U001-R4.R2` — [`full`]
- `VPNG-U001-R4.R3` — [`full`]
- `VPNG-U001-R4.R4` — [`full`]
- `VPNG-U001-R4.R5` — [`full`]
- `VPNG-U001-R4.R4.R7` — [`partial`]
- `VPNG-U001-R4.R4.R8` — [`none`]
- `VPNG-U001-R4.R4.R9` — [`partial`]
- `VPNG-U001-R4.R4.R10` — [`partial`]
- `VPNG-U001-R4.R4.R11` — [`none`]
- `VPNG-U001-R4.R4.R12` — [`partial`]
- `VPNG-U001-R4.R4.R13` — [`partial`]
- `VPNG-U001-R4.R4.R14` — [`full`]
- `VPNG-U001-R4.R4.R6.R2.R1` — [`full`]
- `VPNG-U001-R4.R4.R6.R2.R5` — [`full`]
- `VPNG-U001-R4.R4.R6.R3` — [`full`]
- `VPNG-U001-R4.R4.R6.R4` — [`full`]
- `VPNG-U001-R1.R3.C1.R1` — [`full`]
- `VPNG-U002-R2.R1` — [`full`]
- `VPNG-U002-R2.R2` — [`full`]
- `VPNG-U002-R2.R3` — [`full`]
- `VPNG-U002-R2.R3.C1.R1` — [`full`]
- `VPNG-U002-R2.R4` — [`full`]
- `VPNG-U002-R2.R5` — [`full`]
- `VPNG-U004-R4.R1` — [`full`]
- `VPNG-D001-R1.R1.R3.R1` — [`full`]
- `VPNG-D001-R1.R1.R3.R2` — [`full`]
- `VPNG-D001-R1.R1.R5` — [`full`]

**Current managed-configuration remainder:** перенесенная DM-реализация использует более ранний
configuration contract. Явное управление задается наличием `managed_vpn`, а не текущим
`managed = true|false`; `keep_present` отсутствует; `peer_balancing` отсутствует;
peer order/reserve принадлежат Profile-derived recoverable group, а не WireGuard Device/peer;
`warm_paths` имеет текущую базовую grammar, но ошибочно отклоняет достижимый только частично
numeric target; release policy задана как `managed_reclaim = careful|strict`, а не текущим
`device_release_policy = gentle|strict`. VPN-specific группа и secret-reference boundary
существуют, но ее прежняя форма не считается окончательным текущим контрактом
`VPNG-U001-R4.R4.R13`.

**Constrained by:**
- `VPNG-U001-R4.R4.R6.R2.R5.C1`

API

    @normalize(...) — строго распарсить/валидировать candidate representation и вернуть explicit normalized domain intents либо rejection без dependent network mutation.

Architectural decisions

1. `Declarative boundary`
   *Пользователь задает product intent, а не Linux operation recipe. Route metrics, tables, ifindex, RPDB priorities и другие lower realization values не являются input configuration.*

2. `No global mutable config object`
   *Adapter выпускает несколько explicit normalized contracts — Device, Profile, binding, policy, availability — вместо общего runtime configuration singleton.*

3. `Strict canonical parsing`
   *Unknown/ambiguous/contradictory active configuration отклоняется. Lower components не парсят повторно human strings и не repair'ят их молча.*

4. `Disabled placeholders are not active objects`
   *Known disabled Device/Profile может существовать без полной active semantic completeness; operational consumers работают только с normalized active demand.*

5. `Policy-owner separation`
   *Device transport policy, Profile payload policy, publication, VPN integration transport permission и availability selection остаются разными normalized owner classes, даже если исходно находятся рядом в TOML.*

6. `No topology guessing`
   *Concrete paths появляются только после accepted binding; availability target и integration realization не выводятся из случайных interface/route facts на configuration boundary.*

7. `Rule-local path selector`
   *Device firewall rule имеет ровно один из трёх scopes: без `via` — все current paths Device; `via if <exact-ifname>` — current path этого Device с указанным exact interface name; `via peer <IPv4>` — current P2P path этого Device с указанным verified private/inner peer. Два вида `via` взаимоисключающи и не создают отдельного user-facing path object; peer не означает external VPN transport endpoint или payload address.*


8. `Явное намерение управлять Device`
   *Нормализованное намерение управления VPN существует только при наличии канонической `[device.<id>.managed_vpn]`. Отсутствие таблицы означает прежнее внешнее управление. Для `kind = "wireguard"` Adapter получает намерение создать один точный интерфейс, базовый адрес, ссылки на секреты и упорядоченный набор пиров. `expected_interfaces` для такого Device выводится из `managed_vpn.interface`, а не задается повторно.*

   **Refactor gap:** *Это сохраненная реализованная semantics DM-ветки. Текущий `VPNG-U001-R4.R4.R7` требует отдельный boolean `managed` с default `false`; текущий `VPNG-U001-R4.R4.R8` дополнительно вводит `keep_present`, которого в перенесенной реализации нет. Наличие VPN-specific группы больше не должно само по себе быть общим признаком ownership.*

9. `Производные транспортные разрешения и Profile-derived WireGuard groups`
   *Для `kind = "wireguard"` UDP transport intent выводится из `endpoint` каждого peer, permanent `probe_target` нормализуется как отдельный технический /32, а каждый enabled `(Profile, managed WireGuard Device)` membership нормализуется в typed recoverable group с bundle из `Profile.destinations`. Optional `device_membership.<device>.peer_order` задает ordered subset peers и group-local `:reserve`; при отсутствии override используются все peers в declaration order как ordinary. Qualifying Profile availability description может быть переиспользовано как group endpoint description, но не как общий evidence verdict.*

   **Refactor gap:** *Profile-derived group, group-local peer order/reserve и optional group endpoint являются implemented-history. Текущие `VPNG-U001-R4.R4.R11`, `VPNG-U001-R4.R4.R12` и `VPNG-U003-R5*` требуют явный Device-level `peer_balancing`, peer-local `reserve`, порядок пиров WireGuard Device и вывод альтернатив для каждой повторяющейся точной подсети внутри Device; Profile не должен выбирать/идентифицировать конкретные WireGuard peers.*

10. `Секреты нормализуются как ссылки`
   *ConfigurationAdapter проверяет только каноническое написание абсолютных ссылок на файлы секретов и не читает значение секрета. Проверка типа файла, владельца, прав доступа и свежего содержимого принадлежит D.001 непосредственно перед изменением базовой реализации. Нормализованные контракты и отчет о состоянии не содержат значения секрета.*

   **Current mapping:** *Граница ответственности сохраняется. Конкретные старые имена полей и форма `managed_vpn` остаются implemented-history до завершения текущего VPN-specific configuration contract по `VPNG-U001-R4.R4.R13`.*

11. `Конфигурационно заданное число теплых обычных путей`
   *Profile нормализует canonical current field `warm_paths` как `0 | positive N | "all"`. Цель относится только к ordinary memberships; `:reserve` не входит в warm capacity. Отсутствие поля означает `"all"` для ordinary memberships. Конечное N больше суммарной configured ordinary capacity enabled memberships отклоняется до runtime mutation.*

   **Refactor gap:** *Grammar `0 | positive N | "all"` и default `"all"` соответствуют текущему `VPNG-U001-R4.R4.R9`, но последнее предложение является исторической semantics и больше не соответствует текущим `VPNG-U001-R1.R3.R1.R2.R2` / `VPNG-U001-R1.R3.R1.R2.R2.R3`: numeric target выше настроенной capacity не должен отклоняться только по этой причине и должен оставаться наблюдаемым deficit.*

12. `Общая политика освобождения управляемых VPN`
   *Canonical current surface принимает одно domain-level поле `managed_reclaim = "careful" | "strict"`; отсутствие поля нормализуется в `careful`. Иные значения, типы и локальные Profile/Device overrides отклоняются до network mutation. A.002 выпускает typed normalized value в `CurrentConfig`, снимая это расширение перед frozen Release-1 parser. A.012 потребляет его; A.013 не получает reclaim policy. В реализованной DM-ветке `parse_current_config` нормализует поле в `CurrentConfig.managed_reclaim: ManagedReclaimPolicy` (`CAREFUL` по умолчанию, `STRICT` при opt-in); direct Profile/Device override отвергается даже на disabled placeholders.*

   **Refactor gap:** *Текущий `VPNG-U001-R4.R4.R10` задает внешний контракт `device_release_policy = "gentle" | "strict"` с default `gentle`. Старая форма и название `careful` сохраняются как implemented-history; release policy по-прежнему не должна становиться входом A.013 или менять условия включения managed Device.*

13. `Profile-local reserve Device membership`
   *Элемент `Profile.device_order` задает membership Device в форме `<deviceid>` для обычной роли либо `<deviceid>:reserve` для reserve-роли этого Device в данном Profile. Любой иной membership suffix отклоняется как ошибка конфигурации. После снятия suffix один Device не может повторяться в `device_order` одного Profile. Reserve-роль принадлежит membership `(Profile, Device)`, а не Device глобально; один Device может быть обычным в одном Profile и reserve в другом.*

**Implemented-history materialization:** в исходной DM-ветке `parse_current_config` в
`design/NG3/code/python/rou/release1_config.py` строго разбирает `managed_vpn`, сохраняет
внешний Device mode при отсутствии `managed_vpn`, выводит exact binding/UDP transport intent,
нормализует ordered WireGuard peers, secret refs и permanent `probe_target /32`, а также
публикует typed `CurrentConfig.wireguard_groups`. Каждая старая group identity — точный
`(profile_id, device_id)`; prefixes берутся из `Profile.destinations`; peer memberships
получаются из optional `device_membership.<device>.peer_order` либо default all-peer order;
qualifying Profile availability description нормализуется как optional group description.
Invalid nonmember Device detail, unknown/duplicate peer и unknown membership suffix
отклоняются до runtime materialization.

Та же исходная materialization нормализует `CurrentConfig.warm_paths`, включая историческую
проверку configured ordinary capacity, и `CurrentConfig.managed_reclaim`. D.002 исходной
реализации потребляет `CurrentConfig.wireguard_groups` напрямую. Эти implementation/evidence
артефакты еще не считаются перенесенными в clean-history branch только из-за переноса
архитектуры; их перенос и восстановление traceability относятся к следующему этапу.


## [A.003] AvailabilityDescriptionResolver

Pure Calculator, превращающий Profile selection и соответствующий Device default в один
конкретный subject-scoped availability description до runtime observation.

**Implements:**
- `VPNG-U003-R3.R6.R1` — [`full`]
- `VPNG-U003-R3.R6.R3.R1` — [`full`]
- `VPNG-U003-R3.R6.R3.R1.R1` — [`full`]
- `VPNG-U003-R3.R6.R3.R1.R1.R1` — [`full`]
- `VPNG-U003-R3.R6.R3.R1.R1.R2` — [`full`]
- `VPNG-U003-R3.R6.R3.R1.R1.R3` — [`full`]
- `VPNG-U003-R3.R6.R3.R1.R1.R4` — [`full`]
- `VPNG-U003-R3.R6.R3.R2` — [`full`]
- `VPNG-D001-R1.R1.R1` — [`full`]
- `VPNG-D001-R1.R1.R3.R1` — [`full`]
- `VPNG-D001-R1.R1.R5` — [`full`]

**Constrained by:**
- `VPNG-U003-R3.R6.R3.R1.C2`

API

    resolve_description(subject, profile_selection, device_default?) — вернуть concrete AvailabilityProbeDescription, disabled либо invalid.

Architectural decisions

1. `Subject scope`
   *Identity проверки — `(Profile, logical path)`. Использование Device default копирует description, но не создает Device-global availability state/evidence.*

2. `Concrete runtime input`
   *Release-1 runtime получает уже разрешенные `ICMP + exact IPv4 target`; выбор default/override не переносится в probe execution.*

3. `Pure semantic projection`
   *Calculator не наблюдает interfaces/peers/routes, не выполняет probe и не хранит runtime state.*

4. `Missing selected default is invalid`
   *Если Profile явно требует Device default, а соответствующего валидного description нет, candidate configuration отклоняется до runtime materialization.*


## [A.004] PayloadTrafficManager

Manager текущей semantic payload-policy projection. Он объединяет structural membership,
baseline preference и bounded availability adaptation в одного writer'а effective payload
policy.

**Implements:**
- `VPNG-U001-R1.R1` — [`full`]
- `VPNG-U002-R2.R1` — [`full`]
- `VPNG-U002-R2.R2` — [`full`]
- `VPNG-U002-R2.R3` — [`full`]
- `VPNG-U002-R2.R4` — [`full`]
- `VPNG-U002-R2.R5` — [`full`]
- `VPNG-U003-R3.R1` — [`full`]
- `VPNG-U003-R3.R2` — [`full`]
- `VPNG-U003-R3.R3` — [`full`]
- `VPNG-U003-R3.R4` — [`full`]
- `VPNG-U003-R3.R5` — [`full`]
- `VPNG-U003-R3.R7` — [`full`]
- `VPNG-U004-R4` — [`full`]
- `VPNG-U004-R4.R1` — [`full`]
- `VPNG-U004-R4.R2` — [`full`]
- `VPNG-U001-R1.R3.R1.R2.R2.R7` — [`full`]
- `VPNG-U001-R1.R5.R2.R1` — [`full`]
- `VPNG-U001-R1.R5.R4.R1` — [`full`]
- `VPNG-U003-R5` — [`partial`]
- `VPNG-U003-R5.R3` — [`full`]
- `VPNG-M001-R1.R1.R2` — [`full`]
- `VPNG-M001-R1.R1.R3` — [`full`]
- `VPNG-M001-R2.R1.R2` — [`full`]
- `VPNG-M001-R2.R1.R4` — [`full`]
- `VPNG-D001-R1.R1.R1` — [`full`]
- `VPNG-D001-R1.R1.R3` — [`full`]
- `VPNG-D001-R1.R1.R5` — [`full`]
- `VPNG-D001-R1.R1.R6` — [`full`]

API

    <accepted-intent / binding / availability Events> — обновить current semantic inputs.
    <payload projection InfoEvent> — опубликовать текущую подтвержденную semantic projection для observers.
    <ConfirmedCurrentUse InfoEvent> — current подтвержденное использование ordinary paths по Profile, с exact realization context, либо explicit unknown.
    <reconciliation trigger> — fresh-observe dependent lower domains и при необходимости converge через Adapters.

Implementation

    design/NG3/code/python/rou/accepted_effective_state.py — immutable accepted effective context и read-only admission по exact C.004 intersection и fresh D.001 facts.
    design/NG3/code/python/rou/alpha_runtime.py — runtime capture/invalidate/publish boundary; only final confirmed effective generation, including post-release recovery.

Architectural decisions

1. `One effective-policy writer`
   *Path membership и priority adaptation принадлежат одному Manager. Их разделение на независимых Managers создало бы двух writers одной routing semantics и потребовало бы дополнительный transaction protocol.*

2. `Profile survives zero-path state`
   *Structural Profile intent остается current даже при `ordered_paths=[]`; disappearance bindings не удаляет fail-closed Profile domain.*

3. `Bounded availability state`
   *Для каждого subject сохраняются только current problem flag и bounded degradation/recovery progress. Unbounded evidence history/replay journal отсутствуют.*

4. `Availability is a priority modifier`
   *Evidence не создает membership, direction или permission. Problem paths остаются structurally present и перемещаются ниже usable paths в effective order.*

5. `Sticky current active path is Profile state`
   *Current active path сохраняет route-level failback semantics. Подтвержденный effective selection также является фактом для A.012 reclaim policy, но не создает structural presence demand и не превращается в flow/session affinity либо conntrack ownership.*

6. `Fresh reconciliation`
   *Manager хранит accepted desired semantics и при audit/event заново наблюдает reality; failed lower command sequence не ставится в durable retry queue и не replay'ится вслепую.*

7. `Поколения привязки и реализации интеграции различаются`
   *Логический путь связан с текущим поколением конкретного endpoint. То же имя интерфейса при новом ifindex означает новый контекст привязки и делает зависимые факты устаревшими. Для управляемого WireGuard с несколькими пирами дополнительно учитывается поколение подтвержденной `WireGuardPeerRealization`: смена владельца общего префикса меняет фактическую реализацию пути, даже когда `LogicalPathId` и `(ifname, ifindex)` не изменились.*

8. `Готовность управляемого WireGuard не равна привязке`
   *Подтвержденный `PathBinding` к `wg0` сохраняет идентичность логического пути, но сам по себе не доказывает, что общий префикс полезного трафика назначен пригодному пиру. До подтвержденной `WireGuardPeerRealization` такой путь не считается готовым для зависимой материализации полезного трафика. Пиры не становятся синтетическими `LogicalPathId`.*

9. `Политика полезного трафика не создает потребность в VPN`
   *A.004 сохраняет structural membership и зависимое состояние полезного трафика, необходимое в том числе для безопасного снятия Device, но наличие пакетов и availability outcome не создают и не продлевают managed Device presence demand. Availability по-прежнему только переупорядочивает уже существующие пути. Managed presence определяется отдельной конфигурационно заданной warm-проекцией.*

10. `Подтвержденное текущее использование для reclaim`
   *A.004 передает A.012 per-Profile факт текущего использования exact ordinary path: enabled Profile, logical path, C.004 binding с exact InterfaceIdentity, подтвержденное базовое поколение D.001 и, где необходимо, актуальный D.002 realization context. Источник — фактически подтвержденная effective policy после применимых C.001/A.007/D.002 verification boundaries, не tentative desired last_profiles/last_bindings, packet counters, idle или отдельный availability verdict. Для outbound это фактически выбранный effective ordinary path (включая материализованный fallback при всех problem paths), для разрешенного single-path inbound/bidirectional — его подтвержденный единственный ordinary path. Наличие лишь standby eligibility не доказывает use. Для каждого relevant Profile отличать подтвержденное отсутствие use от unknown/stale; затронутая partial policy transition, failure, смена binding/base/group generation инвалидирует зависимые факты до свежего подтверждения. Строгое освобождение по явной пользовательской policy не является availability-driven failback; R3.R8 сохраняет смысл для остающихся допустимыми paths. Локальный current-use contribution для `VPNG-U001-R1.R5.R2.R1` и `VPNG-U001-R1.R5.R4.R1` материализован полностью: pure `project_confirmed_current_use` в `rou/confirmed_current_use.py` принимает от вызывающего один уже подтвержденный effective-policy generation, проверяет его cross-links и выпускает per-Profile `CONFIRMED`, `NONE` или `UNKNOWN` с exact ordinary path/realization context при `CONFIRMED`. Для выбранного managed WireGuard проверяется D.001 и полный current Device-wide набор D.002 group owners, в том числе для выбранного reserve path до вывода `NONE`. Проектор сам не доказывает свежесть принятого generation, не наблюдает Linux и не выполняет policy/lifecycle mutation; tentative desired-building поля по-прежнему не являются подтвержденным контрактом. В alpha runtime материализованы admission/invalidation отдельного immutable effective snapshot и pre-reclaim read-only проекция; в принятой реализации #41 ее факты потребляются активным контуром A.012; точная приемка зафиксирована в EV-00310.*

**Материализация:** По `VPNG-U003-R5` / `VPNG-U003-R5.R3` A.004 материализует собственную
lower-dependency обязанность: он получает уже current A.007 availability projection после
D.002-generation synchronization и сходится только по этой projection; peer остается внутренней
деталью managed WireGuard Device и не становится отдельным `LogicalPathId`. По
`VPNG-U001-R1.R3.R1.R2.R2.R7` локальная обязанность A.004 материализована полностью [`full`]:
Manager сохраняет structural membership и зависимое payload state для безопасного dependency
release; packet activity/availability не создают presence demand. Отдельная конфигурационная проекция требуемого присутствия Devices
принадлежит A.013 и используется в normal lifecycle A.012. A.004 поставляет отдельные
подтвержденные факты current-use для reclaim и не владеет structural demand (EV-00300/EV-00310).

По `VPNG-U001-R1.R5.R2.R1` и `VPNG-U001-R1.R5.R4.R1` локальный вклад A.004 [`full`]:
pure confirmed-current-use projector дополнен runtime admission. В начале normal trigger
`AlphaPreparedPolicy` захватывает previous accepted snapshot и инвалидирует current admission.
После bounded presence convergence, до normal eligibility-filtered policy, read-only observation
получает полную C.004 проекцию без commit binding state; для A.004 допускается только exact
intersection accepted/fresh PathBinding. D.001 non-mutating confirmation и D.002 realization
из захваченного accepted snapshot проверяются через существующий pure projector. Ошибка
или partial transition не создает новый admitted snapshot; следующий trigger без полного
подтверждения получает UNKNOWN. Новый snapshot публикуется только после final confirmed
payload/priority/D.002 result, в том числе после bounded exact reclaim/F2 recovery.
Exact step-1 pure source `eeb8e4dc44aa2577a098c5d9d5d6c485011720c1` прошел NG3 Python
run `46076998937` (984 unit tests, 25 jobs PASS) и независимую приемку pure projection/trace.
Runtime evidence boundary теперь потребляется единым normal reclaim контуром #41; snapshot A.004 сам не разрешает retirement. Интеграционные проверки базовой реализации прошли, независимая терминальная приемка #41 завершена (EV-00310). Старое review #48 принимало более широкую R7.R4/R1/R2 формулировку; в текущем requirement tree этот A.004 current-use contribution трассируется только к `VPNG-U001-R1.R5.R2.R1` и `VPNG-U001-R1.R5.R4.R1`. Strict-policy использование current-use как предпочтения между равноценными вариантами остается implemented detail и не заявляется как coverage `VPNG-U001-R1.R5.R4.R2`.

**Evidence:** `EV-00280`, `EV-00310`.

## [A.005] PayloadPolicyCalculator

Pure Calculator structural payload semantics. Он строит allowed traffic/path policy из
normalized Profile/Device intent и уже подтвержденных current bindings, не наблюдая Linux.

**Implements:**
- `VPNG-U001-R1.R4.R2.R1` — [`full`]
- `VPNG-U001-R1.R4.R2.R1.R1` — [`full`]
- `VPNG-U002-R2.R1` — [`full`]
- `VPNG-U002-R2.R1.R1` — [`full`]
- `VPNG-U002-R2.R1.R2` — [`full`]
- `VPNG-U002-R2.R2` — [`full`]
- `VPNG-U002-R2.R2.R1` — [`full`]
- `VPNG-U002-R2.R3` — [`full`]
- `VPNG-U002-R2.R3.R3` — [`full`]
- `VPNG-U002-R2.R4` — [`full`]
- `VPNG-U002-R2.R5` — [`full`]
- `VPNG-U002-R2.R5.R1` — [`full`]
- `VPNG-D001-R1.R1.R3.R1` — [`full`]
- `VPNG-D001-R1.R1.R5` — [`full`]

API

    calculate(normalized_intent, current_bindings) — вернуть complete structural payload policy без I/O и runtime history.

Architectural decisions

1. `Pure structural policy`
   *Calculator определяет membership/direction/permission, но не availability ordering, Linux resource IDs или convergence steps.*

2. `Profile independence`
   *Каждый enabled Profile сохраняет собственную policy domain и destination ownership даже при отсутствии usable paths.*

3. `Device policy can only narrow`
   *Device firewall/transport policy не расширяет destinations, directions или path eligibility, заданные Profile semantics.*

4. `First-release inbound capacity`
   *Для inbound/bidirectional Profile применяется принятый Release-1 path-capacity constraint; это semantic validation, а не свойство конкретной route implementation.*

5. `Flow stability is separate`
   *Established-flow return affinity и outbound no-unnecessary-failback не выводятся из случайной route affinity: Calculator предоставляет structural intent, а соответствующие runtime/lower mechanisms остаются отдельными owners.*

6. `Path-relative Device-rule applicability`
   *Ordered Device firewall intent может содержать не более одного rule-local path predicate. Rule без predicate применим ко всем current paths Device; `via if` применим только к current path с соответствующим exact ifname; `via peer` — только к current path с соответствующим verified private/inner peer fact. Это изменяет только область применимости rule и не создаёт Profile membership, destination или path eligibility.*


## [A.006] AvailabilityPriorityCalculator

Pure Calculator effective path order из current structural membership, baseline order,
Profile-local reserve roles, established availability problems и current active path.

**Implements:**
- `VPNG-U003-R3.R1` — [`full`]
- `VPNG-U003-R3.R2` — [`full`]
- `VPNG-U003-R3.R3` — [`full`]
- `VPNG-U003-R3.R4` — [`full`]
- `VPNG-U003-R3.R4.R1` — [`full`]
- `VPNG-U003-R3.R4.R1.R1` — [`full`]
- `VPNG-U003-R3.R7` — [`full`]
- `VPNG-U003-R3.R8` — [`full`]
- `VPNG-U003-R3.R8.R1` — [`full`]
- `VPNG-U003-R3.R8.C1` — [`full`]
- `VPNG-D001-R1.R1.R1` — [`full`]
- `VPNG-D001-R1.R1.R5` — [`full`]

API

    calculate(current_membership, baseline_order, reserve_roles, problems, current_active_path) — вернуть deterministic effective order и next active-path projection.

Architectural decisions

1. `No membership authority`
   *Calculator только упорядочивает уже allowed current paths; он не создает/удаляет policy membership.*

2. `Negative adaptation`
   *Availability problem понижает path относительно usable paths, но не исключает его из набора текущих разрешенных путей.*

3. `No unnecessary failback`
   *Healthy ordinary active path остается первым после recovery другого path. Reserve active path является explicit exception: более высокий baseline usable path может его preempt.*

4. `Deterministic and pure`
   *Одинаковый current input дает один результат; timers, probes, Linux metrics и hidden history не входят в Calculator.*


## [A.007] AvailabilityProbeAgent

Agent ongoing availability observation. Он управляет расписанием/контекстом observation и
публикует normalized evidence, но не управляет наблюдаемым remote availability property.

**Implements:**
- `VPNG-U003-R3.R6` — [`full`]
- `VPNG-U003-R3.R6.R1` — [`full`]
- `VPNG-U003-R3.R6.R2` — [`full`]
- `VPNG-U003-R3.R6.R3` — [`full`]
- `VPNG-U003-R3.R6.R3.R1` — [`full`]
- `VPNG-M001-R2.R1.R3` — [`full`]
- `VPNG-D001-R1.R1.R1` — [`full`]
- `VPNG-D001-R1.R1.R3` — [`full`]
- `VPNG-D001-R1.R1.R5` — [`full`]

API

    <intent/binding synchronization> — заменить current requested subjects/contexts.
    <timer or explicit observation trigger> — попытаться выполнить bounded current observation.
    <AvailabilityEvidence InfoEvent> — опубликовать positive / negative / no_evidence для exact current subject/context.

Architectural decisions

1. `Agent, not Manager`
   *Agent не может сделать remote path healthy/unhealthy; он только организует observation и публикует evidence.*

2. `Контекст привязан к поколениям реализации`
   *Контекст наблюдения включает точный текущий логический путь, поколение endpoint и, когда интеграция меняет фактическую транспортную реализацию за тем же endpoint, поколение этой реализации. Для управляемого WireGuard применимый confirmed Device-wide D.002 generation является частью currentness identity A.007 context: его смена делает прежнее свидетельство доступности Profile устаревшим, даже если `LogicalPathId`, `wg0` и ifindex остались прежними. Отсутствие D.002 dependency для обычного/non-D.002 path и наличие применимой, но неподтвержденной D.002 generation являются разными состояниями; во втором случае A.007 не может принять remote evidence как current.*

3. `No local-failure fabrication`
   *Local execution/precondition failure возвращает `no_evidence`, если он сам не доказывает remote path failure.*

4. `Configured criterion only`
   *Mechanism/target приходят из concrete normalized description; Agent не выводит target из interface peer, routing или transport topology.*

5. `Bounded scheduling state`
   *Timers, current generation tokens и bounded in-flight diagnostics допустимы; unbounded observation history и durable retry journal не требуются.*

6. `Ownership generation precedes evidence acceptance`
   *Для A.007 subject, зависящего от recoverable WireGuard group, один normal reconciliation обязан сначала подтвердить полный C.001 probe-routing lower state, затем выполнить D.002 reconciliation и получить applicable confirmed D.002 generation, и только после этого синхронизировать A.007 context, принимать fresh A.007 evidence и сходить основанный на нем route-priority state. Недопустимо сначала применить A.007 verdict к effective order, затем подтвердить смену D.002 owner и оставить этот verdict действующим до следующего timer tick. Эквивалентная реализация через немедленную invalidate+fresh re-observe допустима только если между D.002 confirmation и повторным A.007 postcondition продукт не публикует и не использует state, опирающийся на старое evidence.*

**Материализация:** production alpha получает A.007 intents как semantic subset одного
полного A.007+D.002 probe-plane desired union. Нижний runtime сначала materializes и
fresh-confirm полный C.001 probe-routing union, после чего alpha выполняет D.002 reconciliation
до A.007 context synchronization. `ProbeObservationContext` содержит typed ownership
dependency: обычный/non-D.002 subject получает `not_applicable`, применимый managed-WireGuard
subject без подтвержденной D.002 realization получает `unconfirmed`, а подтвержденная
realization — exact Device-wide D.002 generation. Смена generation при неизменных
`LogicalPathId`, ifname и ifindex меняет immutable A.007 context, сбрасывает confirmation
state в `AvailabilityManager` и делает прежнее evidence неприменимым. `unconfirmed`
dependency синхронизирует новый current context, но блокирует remote attempt/evidence только
для затронутого subject; independent non-D.002 subjects продолжают наблюдаться. После fresh
A.007 observation сходится A.004 route-priority state; ordinary/reserve stickiness остаётся
отдельным Manager state и не превращается в старое evidence.


**Current-model note:** D.002 dependency semantics после refactor должны относиться к новой
exact-subnet realization semantics вместо старой Profile-derived recoverable-group model.
A.007 сам по себе не определяет granularity probing для таких реализаций. Текущий
`VPNG-U003-R5.R11.C1` фиксирует принятую на данный момент границу scope — одну точку проверки
на Device до отдельного продуктового решения — и не является архитектурным утверждением о
недопустимости per-subnet probing.

**Evidence:** `EV-00210`, `EV-00280`.

## [A.008] RuntimeStatusAgent

Agent, составляющий truthful current user-facing status из authoritative current projections
других owners. Он не актуирует представляемые domains и не становится system-of-record.

**Implements:**
- `VPNG-M001-R2.R1` — [`full`]
- `VPNG-M001-R2.R1.R1` — [`full`]
- `VPNG-M001-R2.R1.R2` — [`full`]
- `VPNG-M001-R2.R1.R3` — [`full`]
- `VPNG-M001-R2.R1.R4` — [`full`]
- `VPNG-D001-R1.R1.R1` — [`full`]
- `VPNG-D001-R1.R1.R1.R1` — [`full`]
- `VPNG-D001-R1.R1.R3.R1` — [`full`]
- `VPNG-D001-R1.R1.R5` — [`full`]
- `VPNG-D001-R3.R1.R1` — [`full`]

**Материализация:** release version читается из канонического корневого `VERSION` и входит в текущий A.008 snapshot; alpha/release presentation публикует ее и в JSON, и в compact text status. Тот же current snapshot принимает `ManagedDeviceRealization` от A.012 и сохраняет для каждого явно управляемого Device желаемое и подтвержденное поколения базовой VPN-реализации, confirmed state и problem/waiting state; A.008 не выводит эти значения из configuration intent самостоятельно. Snapshot также принимает authoritative `WireGuardPeerRealization` от D.002 — current realization ownership, D.002 generation и problem state — как отдельную typed projection; это состояние входит в semantic snapshot/JSON, но не расширяет нормативную compact-text grammar A.009 автоматически. Alpha подает результат каждого состоявшегося D.002 trigger в A.008; если новый D.002 trigger не состоялся из-за broader D.001/C.001 failure, прежняя projection удаляется и поле помечается unknown. Локальная D.002 problem переводит runtime в DEGRADED, сохраняя уже подтвержденные unrelated effective/availability projections. Current configured intent дополнительно сохраняет normalized `warm_paths`; `managed_profile_demands` — отдельная диагностическая A.013 projection из последнего подтвержденного normal binding (повторно вычисляется после selective release, unknown/null при неподтвержденном normal binding). A.008 не выводит из нее фактический actuation: последний принятый A.012 desired set и его подтвержденные реализации остаются в `managed_device_realizations`. Managed lifecycle problem также сохраняет независимую подтвержденную effective policy в DEGRADED. **Evidence:** `EV-00220`, `EV-00240`, `EV-00300`.

API

    <current owner-snapshot InfoEvents> — принять latest authoritative projection каждого owner.
    @<current snapshot publication> — опубликовать RuntimeStatusSnapshot для replaceable presentation surface.

Architectural decisions

1. `Truthful composition`
   *Desired/configured value не превращается в confirmed actual без authoritative confirmation. Missing/stale/conflicting input становится unknown/unconfirmed/problem.*

2. `Current-only state`
   *Agent хранит только latest relevant snapshot per source. Event history, transition reconstruction и durable status journal отсутствуют.*

3. `Owners retain semantic truth`
   *StatusAgent не знает kernel commands и не переопределяет verdict владельца domain; он только соединяет current projections.*

4. `Snapshot/presentation split`
   *Agent contract заканчивается на truthful RuntimeStatusSnapshot. Обязательный compact text является отдельным pure Calculator contract, а конкретный CLI/file/API transport остаётся presentation machinery.*

5. `Change-driven publication`
   *Periodic observation/reconciliation может повторно получить семантически тот же RuntimeStatusSnapshot, но presentation publication boundary не создает новый publication event и не переписывает current surfaces, пока snapshot равен последнему успешно опубликованному. После semantic change новый snapshot публикуется; failed publication не считается принятым baseline для дедупликации.*

6. `No hidden Profile verdict model`
   *Более сильный aggregated ProfileState не вводится без отдельного requirement; current status достаточно truthful composition существующих owner projections.*

7. `Наблюдаемость reclaim не подменяет structural demand`
   *A.008 принимает normalized release policy, отдельную A.013 per-Profile structural target/presence/deficit projection и отдельную подтвержденную A.012 survivor/retirement projection. Для managed Device независимыми facts являются accepted policy, selected/retained realization, current-use protection (confirmed/none/unknown), retirement eligibility/reason и действующее desired/confirmed generation/problem state. Не выводить единственного structural owner среди нескольких равноценных covers и не изображать отсутствие structural demand как confirmed absence. Эти сведения являются вкладом в существующие `VPNG-M001-R2.R1*` observability obligations, а не отдельным lifecycle requirement: A.008 только составляет truthful status из authoritative owner projections и не вычисляет demand, release eligibility или actuation самостоятельно. В принятой реализации #41 normalized release policy, отдельные truthful reclaim reasons, realization intent basis и payload eligibility материализованы. Current A.013 status использует допущенную lifecycle-ёмкость: external bindings и только exact C.004/D.001 managed bindings; raw all-interface pre-prune observation сохраняется внутри evidence/plan. Fresh status после F2 не разрешает новый retirement.*

**Current-model note:** реализованная D.002 status projection исторически описывала
Profile-derived group owners. После refactor D.002 тот же status boundary должен представлять
актуальную realization новой exact-subnet модели и ее generation/problem state, не закрепляя
старые recoverable groups как текущую product architecture. A.008 остается presentation/
composition boundary и не определяет структуру D.002 realization.

## [A.009] RuntimeStatusTextRenderer

Direct Calculator, преобразующий один authoritative `RuntimeStatusSnapshot` в compact
human-readable current-state report. Он не наблюдает kernel state, не хранит историю, не
изменяет status semantics и не является configuration serializer.

**Implements:**
- `VPNG-M001-R2.R2` — [`full`]
- `VPNG-M001-R2.R2.R1` — [`full`]
- `VPNG-M001-R2.R2.R2` — [`full`]
- `VPNG-M001-R2.R2.R3` — [`full`]
- `VPNG-M001-R2.R2.R4` — [`full`]

API

    @render(snapshot) -> text

Architectural decisions

1. `One authoritative snapshot`
   *Renderer использует только RuntimeStatusSnapshot и не реконструирует состояние из kernel/logs.*

2. `Stable human shape, replaceable delivery`
   *Нормативны две секции Devices/Profiles, four-space nesting, Device rows, truthful `unknown` при неподтверждённом current state, numbered effective-order path rows и availability wording. CLI/file/API path не входит в этот semantic contract.*

3. `Not configuration`
   *Report не обязан round-trip в configuration parser и не представляет effective configuration dump.*

4. `No diagnostic overloading`
   *Compact rows показывают operator-level current state. Детальные lower diagnostics остаются в blocking diagnostics/logging surfaces и не расширяют row grammar автоматически.*

Implementation

    design/NG3/code/python/rou/runtime_status.py — pure text rendering from RuntimeStatusSnapshot plus atomic text publication.

## [A.010] OperationalLogAdapter

Direct Adapter, переводящий semantic operational records компонентов VPN-GATE в logging
facility текущего deployment. Он не является current-state owner, не заменяет
`RuntimeStatusAgent` и не является developer execution trace.

**Implements:**
- `VPNG-M001-R2.R3` — [`full`]
- `VPNG-M001-R2.R3.R1` — [`full`]
- `VPNG-M001-R2.R3.R2` — [`full`]
- `VPNG-M001-R2.R3.R2.R1` — [`full`]
- `VPNG-M001-R2.R3.R2.R2` — [`full`]
- `VPNG-M001-R2.R3.R2.R3` — [`full`]
- `VPNG-M001-R2.R3.R2.R4` — [`full`]
- `VPNG-M001-R2.R3.R3` — [`full`]
- `VPNG-M001-R2.R3.R4` — [`full`]
- `VPNG-M001-R2.R3.R5` — [`full`]
- `VPNG-M001-R2.R3.R6` — [`full`]
- `VPNG-M001-R2.R3.R6.C1` — [`full`]

API

    emit(level, component_tag, message, safe_context) -> emitted | suppressed

Architectural decisions

1. `Severity is product semantics`
   *Threshold ordering is DEBUG < INFO < WARNING < ERROR. Components classify records by the
   requirement semantics rather than by implementation convenience; the Adapter only filters
   records below the configured minimum.*

2. `Event/reaction split`
   *INFO describes material environment/lifecycle transitions; DEBUG describes component-level
   reaction or changed semantic desired/effective state. A periodic audit that observes no
   semantic transition emits neither an INFO copy nor a DEBUG reaction copy.*

3. `Component log identity`
   *Every component that emits attributed records owns one explicit implementation constant
   named `LOG_TAG`. All its attributed records use that value. The value is log-oriented and
   is not derived automatically from class/module/architecture names. Requirement constraint
   `VPNG-M001-R2.R3.R6.C1` limits the tag to six characters.*

4. `Safe context boundary`
   *Callers pass only diagnostic context already safe for operational disclosure. Credentials,
   key material and equivalent secret-bearing values are not valid operational-log context.
   The Adapter must not obtain secrets merely in order to redact them.*

5. `Human log, not stable machine protocol`
   *Release 1 requires operator-readable level/tag/context semantics, but exact punctuation,
   field ordering and journal transport metadata are replaceable presentation details unless a
   later requirement promotes them to a machine-consumed API.*

6. `Deployment boundary`
   *Current systemd alpha emits to its standard process stream captured by journald and prefixes
   the stream with the corresponding syslog priority so journal metadata preserves
   DEBUG/INFO/WARNING/ERROR filtering. That transport is alpha deployment machinery, not a
   requirement that all future deployments use systemd/journald.*

Implementation

    design/NG3/code/python/rou/operational_log.py — threshold/filter/format Direct Adapter.

Integration note

    Existing architecture-owned component modules declare their local LOG_TAG constants, and
    A.001 alpha composition emits semantic transitions/reactions through A.010. Those files
    retain their existing single architecture ownership in implementation-traceability; A.010
    does not claim them as duplicate implementation owners.


## [A.011] ProtectiveModeManager


Manager явного административного защитного режима. Он владеет source-scoped request set и
confirmed/problem состоянием public protective mode и непрерывно поддерживает gate, пока хотя
бы один авторизованный source сохраняет запрос защиты.

**Implements / supports:**
- `VPNG-U004-R5` — [`full`]
- `VPNG-U004-R5.R1` — [`full`]
- `VPNG-U004-R5.R2` — [`full`]
- `VPNG-U004-R5.R3` — [`full`]
- `VPNG-U004-R5.R4` — [`full`]

**Материализация:** публичные source-scoped операции подключены к root-local operator/automation
control surface; отдельный audit worker с конечной cadence fresh-наблюдает C.010 gate независимо
от control-client lifecycle и восстанавливает exact owned drift. Финальный leave сериализован с
normal reconciliation, заново подтверждает обычное desired/runtime состояние и сохраняет/
восстанавливает protective block при неподтвержденном выходе.

**Evidence:** `EV-00030`;
`tests/integration_protective_mode_manager.py`;
`tests/integration_protective_mode_runtime.py`;
`release/0.1.0/qa/release_deployment_qa.py`.

API

    @request_active(source, ...) — добавить/обновить запрос данного source и вернуть success только после fresh confirmation полного protective postcondition.
    @request_inactive(source, ...) — снять только запрос данного source; если другие sources остаются active, gate сохраняется; иначе подтвердить normal release precondition, снять gate и вернуть success только после final verification.
    @current_state(∅) — вернуть current request-source set и confirmed / problem projection.

Architectural decisions

1. `Independent public owner`
   *Protective mode не является побочным режимом aggressive helper или C.003 structural transition. Operator/automation и E.003 являются независимыми request sources, но gate и агрегированное состояние режима принадлежат этому Manager. Один source не может снять запрос другого.*

2. `Confirmed entry`
   *Принятие команды не означает active. Manager считает режим подтвержденным только после fresh exact C.010 protective-gate postcondition.*

3. `Continuous confirmation`
   *Пока requested intent active, Manager с конечной cadence начинает каждый audit из нового observation и восстанавливает C.010 state, если exact safe recovery возможно. Wakeup events могут ускорять audit, но не являются source of truth.*

4. `Safe leave`
   *C.010 gate может сниматься только когда source-scoped request set пуст. После этого Manager заново подтверждает применимое normal desired/binding/policy readiness по authoritative owner projections STACK. Failed validation или failed gate removal оставляют gate active и публикуют problem result. Optional aggressive recovery снимает только свой request source; его local escape protection остается ответственностью E.003/E.004 и не создает обратного synchronous вызова A.011 -> E.003.*

5. `State preservation`
   *Protective mode меняет отдельный containment Artifact и не использует teardown namespace/routes/interfaces/configuration intent как штатный способ остановки трафика.*

Implementation

    design/NG3/code/python/rou/protective_mode_manager.py — source-scoped Manager core, bounded C.010 composition, blocked-leave handling and safety re-containment attempt.
    design/NG3/code/python/rou/protective_mode_control.py — replaceable root-local control machinery plus independent finite-cadence audit worker owned by A.011.
    design/NG3/code/python/rou/alpha_runtime.py — Release-1 composition, normal-state serialization and A.011 lifecycle wiring.



## [A.012] ManagedDeviceManager

Manager текущей базовой VPN-реализации только для Devices, которым пользователь явно
передал управление VPN-GATE. Он принимает вычисленную конфигурационную потребность в присутствии управляемых Devices,
отдельную reclaim policy и подтвержденные факты текущей реализации/use, определяет допустимое
удержание/освобождение, вызывает D.001 и публикует подтвержденное поколение базовой реализации. Внешне управляемые Devices в его предметную область не входят.

**Implements:**
- `VPNG-U001-R1.R5` — [`full`]
- `VPNG-U001-R1.R5.R1` — [`full`]
- `VPNG-U001-R1.R5.R2` — [`full`]
- `VPNG-U001-R1.R5.R2.R1` — [`full`]
- `VPNG-U001-R1.R5.R3` — [`partial`]
- `VPNG-U001-R1.R5.R3.R3` — [`full`]
- `VPNG-U001-R1.R5.R3.R4` — [`full`]
- `VPNG-U001-R1.R5.R4` — [`full`]
- `VPNG-U001-R1.R5.R4.R1` — [`full`]
- `VPNG-U001-R1.R5.R4.R2` — [`full`]
- `VPNG-U001-R1.R5.R5` — [`full`]
- `VPNG-U001-R1.R3.R1.R2.R2.R3` — [`full`]
- `VPNG-U001-R1.R3.R1.R2.R2.R6` — [`full`]
- `VPNG-U001-R1.R3.R1.R2.R2.R7` — [`full`]

**Partial remainder for `VPNG-U001-R1.R5.R3`:** позднее добавленная конфигурационная потребность `keep_present` еще не является входом lifecycle demand A.012 и не материализована в перенесенном решении.

API

    <нормализованное намерение управления / structural demand / normalized reclaim policy / ConfirmedCurrentUse / подтверждение снятия зависимостей> — заменить текущий требуемый контекст.
    @project_reclaim(...) — pure deterministic projection допустимого набора present survivors и exact retirement candidates по fresh structural contribution matrix, confirmed generations/use и обязательным non-GC dependencies; без actuation.
    <ManagedDeviceReclaimProjection InfoEvent> — независимые survivor/retirement facts/reasons, включая unknown/unconfirmed, без подмены structural demand.
    <reconciliation trigger> — заново наблюдать фактическое состояние и при необходимости привести его к требуемому через D.001.
    <ManagedDeviceRealization InfoEvent> — публиковать подтвержденное отсутствие/наличие с поколением либо problem.

Implementation

    design/NG3/code/python/rou/managed_device_manager.py — current-only Manager базового присутствия явно управляемых Devices; отделяет desired/confirmed generation, удерживает удаление базовой реализации до явного подтверждения снятых зависимостей и сохраняет ownership удаленного из конфигурации Device до confirmed absent.
    design/NG3/code/python/rou/managed_reclaim_projection.py — pure A.012 reclaim projection over caller-admitted structural/use/realization facts; exact survivor/candidate/deferred decisions, no actuation.
    design/NG3/code/python/rou/managed_reclaim_runtime.py — #41 accepted implementation: immutable plan composition, exact lifecycle demand/eligibility/retention intent, scoped fresh guard and bounded retirement batch. Включен в startup/periodic reconcile; executable evidence и точная терминальная приемка #41 зафиксированы в EV-00310.
    design/NG3/code/python/rou/accepted_effective_state.py — read-only pre-reclaim evidence: all-interface structural contribution facts, exact non-mutating D.001 confirmation and scoped A.004 use; not a retirement decision.
    design/NG3/code/python/rou/alpha_runtime.py — current composition: read-only fresh C.004 presence до A.012, fresh normal binding после actuation, reclaim-aware replacement policy, bounded exact retirement and F2 recovery, global teardown при stop и передача current `ManagedDeviceRealization` в A.008.

Architectural decisions

1. `Только явное включение управления`
   *Manager вообще не создает управляемое состояние для Device без явного нормализованного намерения управления. Внешний Device продолжает появляться только через наблюдение и привязку C.004, как до введения `VPNG-U001-R1.R5`.*

2. `Потребность задается warm-конфигурацией, а не трафиком`
   *A.012 использует A.013 для вычисления structural warm demand и absent ordinary/reserve candidates по свежему C.004 presence. `warm_paths` считает только ordinary memberships; payload, idle и availability outcome не являются входами structural lifecycle demand. Выбор сохраняемых present managed instances и разрешение на retirement принадлежат отдельной reclaim projection A.012 и не подменяют этот demand.*

3. `Поколение базовой реализации задано явно`
   *Manager различает желаемое поколение конфигурации и подтвержденное D.001 поколение фактической реализации. Команда запуска или сам факт существования службы не превращаются в подтвержденное поколение.*

4. `Наличие VPN не равно готовности пути`
   *Успешная реализация D.001 лишь позволяет VPN-endpoint появиться. C.004 независимо заново наблюдает и подтверждает `PathBinding`; для WireGuard по `VPNG-U003-R5` D.002 дополнительно подтверждает реализацию выбранного пира. Manager не подменяет ни одну из этих границ.*

5. `VPN-экземпляр удаляется после зависимостей`
   *Только после авторизации retirement по reclaim projection либо по явной disable/remove/global stop/safety semantics политика полезного трафика перестает использовать retiring Device, а специфичное для VPN динамическое состояние снимается до подтвержденного удаления базовой реализации D.001. Независимые действия, сужающие доступ, могут идти параллельно, но базовый VPN-экземпляр удаляется последним относительно принадлежащих продукту зависимостей. Само исчезновение structural demand не разрешает retirement.*

6. `Общая остановка продукта сохраняет единственного владельца`
   *A.001 при общей остановке задает отсутствие потребности во всех управляемых Devices и ожидает подтвержденного A.012 отсутствия до уничтожения Private network. Это не превращает A.001 во второго владельца состояния и не делает A.012 глобальным Manager жизненного цикла.*

7. `Ограниченное восстановление из свежего состояния`
   *Неудача D.001 публикуется как problem; новую попытку можно выполнить по событию или с конечной периодичностью. Долговечного журнала команд и слепого повторного выполнения нет: каждая попытка начинается с нового наблюдения фактического состояния.*

8. `Правдивое текущее состояние`
   *A.012 передает A.008 желаемое и подтвержденное поколения, а также problem-state. Для внешне управляемого Device отсутствие состояния A.012 не изображается как результат управляемого жизненного цикла.*

9. `Один Device агрегирует потребность всех Profiles`
   *Один физический Device учитывается один раз при lifecycle actuation; structural ordinary/reserve demand объединяется по Profiles. Снятие reserve-потребности одним Profile не разрешает физическую остановку, если Device требуется либо защищен ordinary-use в другом Profile. Reclaim survivor selection является shared-aware: per-Profile structural capacity vectors и mandatory obligations объединяются до решения о retirement, а не после независимого выбора минимальных наборов.*

10. `Regular before reserve; reserve before release`
   *Один reconciliation сначала получает fresh presence, вычисляет ordinary demand через A.013 и converges недостающие ordinary managed Devices через D.001, не снимая уже действующий reserve только из-за промежуточной фазы. После fresh повторного C.004 observation A.013 заново вычисляет regular deficit и окончательный reserve exception. Только этот второй verdict может добавить reserve либо снять его demand. Поэтому startup не будит reserve одновременно с еще не испробованным regular, а recovery не выключает reserve до подтверждения ordinary replacement.*

11. `Независимый отказ кандидата не запрещает reserve fallback`
   *Problem одного ordinary managed candidate остается диагностикой этого Device и не превращается в глобальный запрет продолжить fresh reconciliation для остальных candidates и reserve exception. Успех каждого D.001 действия по-прежнему требует собственного подтвержденного postcondition.*

12. `Careful reclaim по умолчанию; strict по явному выбору`
   *После bounded ordinary/reserve convergence и fresh C.004/D.001 observation A.012 отделяет mandatory present support от optional present ordinary candidates. Careful защищает exact current realization, подтвержденно используемую хотя бы одним enabled Profile как ordinary path; ее capacity учитывается при выборе остальных survivors, чтобы не держать одновременно лишний baseline Device. Подтвержденная защита не создает absent-start/restart demand. Unknown/stale use или generation не является разрешением retirement: affected decision откладывается, выполняется fresh re-observation/containment в пределах действующих safety rules, не GC-driven actuation. При подтвержденной возможности освобождения освобождаются ненужные ordinary Devices. Явное disable/remove/global stop и более сильная safety/ownership semantics имеют приоритет. Reserve-only use не защищает instance от снятия reserve demand по `VPNG-U001-R1.R3.R1.R2.R2.R6`; если иной Profile требует/защищает тот же физический Device, снимается только reserve presence demand, а разрешенные Profile memberships остаются под существующей policy.*

13. `Strict reclaim preserves attainable coverage`
   *Для каждого enabled Profile resolved numeric ordinary target берется из A.013 (включая нормализованное all). Fresh eligible ordinary capacity до retirement включает внешние пути и подтвержденные текущие managed contributions; это structural binding/presence eligibility, не availability verdict. Coverage floor равен min(resolved_ordinary_target, fresh_eligible_capacity_before). Один physical Device дает per-Profile contribution vector; reserve не уменьшает ordinary deficit. Удерживаются обязательные non-GC obligations и достигаемая обычная избыточность. Strict не защищает active-only surplus: каждый успешно согласованный retained ordinary set должен быть single-removal irreducible относительно всех floors/mandatory constraints. Для изолированного Profile применим точный minimum Device count с предпочтением current-use при том же count; для общих Devices — deterministic shared-aware marginal coverage selection и prune, с возможным bounded 2->1 improvement / same-count use preference. Глобальный set-cover optimum и глобальный sticky optimum не обещаются; cap improvement не отменяет обязательный single-removal check. Выбор касается лишь подтвержденно present candidates, не запускает отсутствующие Devices для identity/footprint rebalance.*

14. `Retention observation и retirement authorization предшествуют policy exclusion`
   *Перед исключением Device из payload/probe policy A.012 должен получить допустимый reclaim verdict с exact retiring identity/generation и survivor context. Retained Device без structural demand подтверждается через D.001 confirm_present без мутации; converge_present не используется для GC protection. При unknown relevant use/presence/generation нельзя предположить removability. После normal replacement policy и D.003 cleanup перед exact D.001 retirement свежо сверяются исходная retirement plan, непропущенные structural observations, coverage floors, mandatory constraints, protection и exact binding/base generations; уже pruned effective policy не становится более слабой исходной емкостью. Drift/неподтвержденный prerequisite отменяет stale retirement. D.001 guard сам проверяет ожидаемую identity/generation непосредственно на своей mutation boundary. После D.003 touch или retirement attempt применяется F2 fresh normal convergence, не рекурсивный release. Эти правила не утверждают атомарность относительно неподдерживаемой root out-of-band mutation.*

15. `Раздельные truthful projections`
   *A.012 не изображает GC-retained surplus как structural demand или waiting_for_dependencies. Отдельно публикуются accepted survivor intent, exact confirmed realization, confirmed current-use protection, retirement candidate/reason и unknown/problem; A.013 per-Profile target/presence/deficit остается отдельным owner projection. При нескольких равноценных structural covers не утверждается уникальный per-Device structural owner.*

**F1 materialization frontier:** common owned lifecycle, confirmed generation и existing F2 dependency-drain/re-observation ниже уже реализованы. A.002 предоставляет normalized careful/strict policy, A.013 — structural contribution facts, A.004 — pure confirmed-current-use projection, D.001 — exact non-mutating confirmation и exact retirement operations. В A.012 материализована pure `project_reclaim`: принимает полный caller-admitted snapshot enabled Profiles (membership, ordinary target/presence, external capacity, managed contribution rows), managed inventory, exact D.001 observations, mandatory support и A.004 use facts. Сам projector не наблюдает свежесть; проверяет внутренние cross-links и выдает exact survivors, retirement candidates, scoped deferred/reasons и исходные floors. Careful protection учитывается в capacity cover; strict использует exact minimum count/current-use preference в изолированных residual components и deterministic shared selection/prune с bounded same-count use improvement. Не меняет A.013 demand и не выполняет lifecycle mutation. Unit evidence исходного pure-code SHA `8b1afff627f7b66d84bb06daa4a422f7d03ba08b`: run `46086816144`, unit job `140798273844`, 1007 tests OK, включая 23 directed/property reclaim tests. Это evidence только pure projection, не runtime behavior. Pure projection сама по себе не исчерпывает локальные обязанности A.012 по `VPNG-U001-R1.R5.R4` / `VPNG-U001-R1.R5.R4.R1` / `VPNG-U001-R1.R5.R4.R2`. Runtime admission/invalidation и read-only pre-reclaim evidence теперь материализованы отдельно: полный C.004 inventory до normal policy exclusion передается A.013 без eligibility pruning; exact D.001 presence/generation подтверждается через Manager без converge/start/restart, несовпадающие C.004/D.001 facts остаются unresolved. A.004 use берется из exact intersection captured accepted и fresh bindings. В принятой реализации #41 эти факты потребляются единым startup/periodic prepare → replacement → exact retirement → F2 контуром. Runtime call sites материализованы, интеграционное evidence и независимая терминальная приемка #41 зафиксированы в EV-00310. Raw pre-prune A.013 contribution/floor snapshot сохранен; для lifecycle obligations A.012 применяет тот же A.013 project_final к external bindings и exact C.004/D.001-confirmed managed bindings. Эта exact-capacity проекция определяет mandatory reserve, independent eligibility, recovery, pre/post-retirement reserve guard и публикуемый A.013 status. Неподтвержденный одноименный ordinary link не снимает обязательный reserve. Локальные обязанности A.012 по `VPNG-U001-R1.R5.R4` / `VPNG-U001-R1.R5.R4.R1` / `VPNG-U001-R1.R5.R4.R2` материализованы полностью (`full`): selection, admission, replacement, guarded exact retirement, bounded batch и F2. Архитектурное закрытие всех трех требований принято отдельным review #48 (EV-00310). Существующее EV-00300 подтверждает только pre-F1 behavior и неизмененный dependency-drain subcontract, не приемку новых reclaim requirements.

**Evidence:** `EV-00080`, `EV-00090`, `EV-00300`, `EV-00310`.

**Материализация:** `ManagedDeviceManager` принимает явный `desired_device_ids`.
`converge_managed_device_presence` связывает A.013 с bounded D.001 attempts и fresh
наблюдением через переданную функцию; failed candidate не считается подтвержденной
managed capacity, а следующий candidate может быть рассмотрен в том же trigger.
Промежуточные фазы не снимают зависимости и не останавливают Devices. Alpha использует
эту композицию при startup и normal reconciliation; прежнее правило referenced managed
Devices больше не является источником lifecycle demand. Локальная обязанность A.012 по `VPNG-U001-R1.R5.R2`, `VPNG-U001-R1.R5.R2.R1`, `VPNG-U001-R1.R5.R3.R3`, `VPNG-U001-R1.R5.R3.R4`, `VPNG-U001-R1.R3.R1.R2.R2.R3`, `VPNG-U001-R1.R3.R1.R2.R2.R6` и `VPNG-U001-R1.R3.R1.R2.R2.R7`
материализована полностью [`full`]: lifecycle actuation по принятому structural demand,
shared Device aggregation, dependency-safe release и truthful realization. A.002/A.013/C.004/D.001
предоставляют собственные входы и нижние операции (EV-00300/EV-00310).

В уже реализованной части A.012 получает `desired_generation` через D.001 до мутации,
принимает только совпадающее подтвержденное поколение D.001, переводит ошибки lifecycle в
problem-state и не вызывает `converge_absent`, пока caller не включил Device в
`dependency_free_device_ids`. Если управление Device удалено из новой конфигурации после
прежнего владения, Manager сохраняет этот Device в текущем наборе очистки до подтвержденного
отсутствия.

Текущая alpha composition вызывает A.012 после создания и проверки Private network/ordinary-side
portal. Startup и normal reconciliation используют двухфазную последовательность:
fresh C.004 endpoint observation с tentative projection без commit binding state →
A.013 ordinary-demand projection → bounded ordinary A.012/D.001 convergence с удержанием
существующего reserve → fresh C.004 observation → A.013 final reserve-exception
projection → bounded reserve A.012/D.001 convergence → еще одно fresh C.004 observation и
обычная binding projection. Каждому managed candidate предоставляется не более одной
попытки за trigger; ошибка не прерывает попытки независимых candidates. В normal binding принятой реализации #41 принимается точная идентичность управляемого пути по
structural demand, подтвержденному reclaim survivor либо независимо сохраненному exact
предыдущему участию deferred path, за исключением retirement candidates; external endpoints
сохраняют прежний contract.

При selective release normal C.001 payload/probe policy и D.002 reconciliation сначала
исключают retiring Device. D.003 затем подтверждает отсутствие dynamic payload ownership
при сохранении permanent peer-probe /32. Перед разрешением D.001 exact retirement свежо сверяются исходный неизменный план,
точные поколения, затронутые floors, mandatory support и replacement policy/D.003. Отказ
останавливает дальнейший batch; после ошибки либо изменения нижнего состояния выполняется
один нерекурсивный F2. Текущая проекция статуса строится отдельно по final accepted generation. Managed lifecycle
problem публикуется отдельно и не отменяет подтвержденную unrelated policy.

При общей остановке
A.001 сначала закрывает forwarding и подтвержденно снимает product-owned payload policy и
return-affinity dependencies, затем передает все управляемые Devices как
`dependency_free_device_ids`, требует confirmed A.012 absence и только после этого начинает
обычный teardown Private network. Если dependency release либо A.012 absence не подтверждены,
teardown Private network не начинается и stop остается failed/unconfirmed. Текущая alpha не
имеет hot config reload: изменение конфигурации применяется через product restart, поэтому
тот же stop/start path является текущей materialization restart semantics. Current
`ManagedDeviceRealization` передается A.008. Kernel integration EV-00090 подтверждает global stop/start порядок; EV-00300 подтверждает
selective ordinary/reserve lifecycle на production D.001 WireGuard Adapter.

## [A.013] ManagedDeviceDemandCalculator

Pure Calculator конфигурационно заданной востребованности managed Devices. Он получает
normalized `warm_paths`, Profile-local ordinary/reserve membership roles, fresh current
PathBinding/presence и ownership mode Devices и возвращает per-Profile warm deficit плюс
детерминированные ordinary/reserve managed-Device demands. Он не запускает VPN, не наблюдает
Linux самостоятельно и не владеет lifecycle.

**Implements:**
- `VPNG-U001-R1.R3.R1.R2.R2` — [`full`]
- `VPNG-U001-R1.R3.R1.R2.R2.R1` — [`full`]
- `VPNG-U001-R1.R3.R1.R2.R2.R2` — [`full`]
- `VPNG-U001-R1.R3.R1.R2.R2.R3` — [`full`]
- `VPNG-U001-R1.R3.R1.R2.R2.R4` — [`full`]
- `VPNG-U001-R1.R3.R1.R2.R2.R6` — [`full`]
- `VPNG-U001-R1.R3.R1.R2.R2.R7` — [`full`]
- `VPNG-U001-R1.R5.R3` — [`full`]
- `VPNG-U001-R1.R5.R3.R3` — [`full`]
- `VPNG-U001-R1.R5.R3.R4` — [`full`]
- `VPNG-U001-R1.R5.R4` — [`full`]

API

    @project_regular(config, fresh_presence) — вернуть per-Profile ordinary target/presence/deficit и aggregate ordinary managed Device demand без reserve actuation.
    @project_final(config, fresh_presence) — после ordinary convergence вернуть тот же ordinary demand плюс минимальный reserve-exception demand для сохраняющегося regular deficit.
    <ManagedDeviceDemandProjection> — immutable result: per-Profile resolved ordinary target, fresh ordinary presence/deficit, external and per-Device eligible ordinary contributions, ordered absent ordinary candidates and aggregate required reserve support; any per-Profile baseline present cover is diagnostic, not retirement authorization.

Architectural decisions

1. `Warm считает только ordinary paths`
   *Для Profile regular target равен numeric `warm_paths` либо суммарной configured capacity ordinary enabled memberships при `"all"`. Reserve memberships не входят ни в target, ни в regular-present count.*

2. `Fresh external и managed presence равноправны для удовлетворения warm`
   *Fresh current ordinary PathBinding любого ownership mode уменьшает regular deficit. Ownership влияет только на возможность actuation: Calculator никогда не превращает external Device в managed subject.*

3. `Numeric target не означает proactive rebalance`
   *Если текущие ordinary paths уже удовлетворяют resolved target, отсутствующий более предпочтительный ordinary managed Device не запускается только ради замены живого lower-baseline path. Calculator передает observed per-Device ordinary contribution vectors; при избытке present memberships выбор survivor identity не является structural demand decision и принадлежит A.012 reclaim projection. Baseline present cover может быть diagnostic/start preference, но не разрешает retirement.*

4. `Дефицит заполняется baseline-порядком`
   *Если ordinary presence меньше target, уже присутствующие ordinary managed Devices сохраняют demand, затем отсутствующие managed ordinary memberships выбираются в `Profile.device_order -> Device.expected_interfaces` baseline до покрытия недостающей configured capacity. Один Device может неизбежно дать capacity больше точного дефицита; lifecycle granularity остается Device-level.*

5. `Reserve — exception, а не warm`
   *Final projection рассматривает reserve только при сохраняющемся после ordinary convergence regular deficit. Уже присутствующие reserve paths могут покрывать аварийную reserve-support потребность, но никогда не уменьшают regular deficit. Недостающие managed reserve memberships выбираются baseline-порядком только до configured capacity, достаточной для этого дефицита.*

6. `Regular recovery demand сохраняется одновременно с reserve`
   *Появление reserve path не снимает ordinary demand. Поэтому более предпочтительный regular Device продолжает восстанавливаться обычным lifecycle, а после его появления следующий final projection естественно снимает ставший лишним reserve demand без отдельной failback state machine.*

7. `Shared Device агрегируется через OR`
   *Per-Profile structural ordinary и reserve demands объединяются по Device. Роль Device остается Profile-local: один Device может быть ordinary в одном Profile и reserve в другом. Calculator не объединяет независимые per-Profile present-survivor selections в окончательную retirement policy; A.012 получает совместимые contribution vectors и обязательные structural demands.*

8. `Availability и payload отсутствуют во входном контракте`
   *Calculator не получает packet activity, idle timers или availability verdicts. Его current-state input ограничен конфигурацией и fresh structural presence.*

9. `Impossible numeric target rejected earlier`
   *A.013 вправе считать accepted config корректной: A.002 отклоняет numeric `warm_paths`, превышающий суммарную configured ordinary path capacity enabled memberships. Runtime absence такой capacity является deficit/problem, а не config error.*

   **Refactor gap:** *Утверждение выше о pre-runtime rejection сохранено как факт текущей материализации DM-ветки, но противоречит актуальному `VPNG-U001-R4.R4.R9` и семантике `VPNG-U001-R1.R3.R1.R2.R2` / `VPNG-U001-R1.R3.R1.R2.R2.R3`: положительный numeric `warm_paths`, превышающий доступную configured capacity, не должен отклоняться только по этой причине. Соответствующая нормализация A.002 требует refactor; A.013 должен оставаться способным отражать сохраняющийся deficit.*

Implementation

    design/NG3/code/python/rou/managed_device_demand.py — чистые проекции ordinary demand и final reserve exception.

**Evidence:** `EV-00300`

**Материализация:** Calculator и current-surface нормализация реализованы; direct unit
tests проверяют их отдельно от Linux. A.012 использует обе проекции при bounded
ordinary/reserve convergence, подтвержденной kernel integration. Локальные обязанности A.013
по перечисленным выше актуальным `Implements` edges материализованы полностью [`full`]: ordinary target/presence/deficit,
missing ordinary demand, reserve exception, агрегация demand по Profiles и сохранение ordinary recovery demand. A.013 не
выполняет actuation либо dependency release — это обязанности A.012 и нижних компонентов
(EV-00300/EV-00310).

F1 materialization: A.013 дополнительно публикует `external_ordinary_present` и упорядоченный
по ordinary membership вектор `managed_ordinary_contributions` из `ManagedOrdinaryContribution`
(включая нулевые `fresh_path_count`). Оба вклада вычисляются из той же дедуплицированной
`LogicalPathId`-проекции, что и `regular_present`, с сохранением Profile-local membership.
Raw all-interface наблюдения служат диагностическим pre-prune contribution/floor input. Для lifecycle obligation и current status A.012 вызывает тот же A.013 project_final над external и exact C.004/D.001 managed bindings. Baseline selection A.013 остается неизменным и не разрешает retirement. A.013 не получает reclaim
policy, current-use, payload или availability; выбор survivor/reclaim остается за A.012,
подтвержденный current-use — за A.004. Точные structural contribution/floor inputs без изменения structural demand по-прежнему используются A.012 для strict reclaim, но в актуальном requirement tree не образуют отдельный `Implements` edge A.013 к `VPNG-U001-R1.R5.R4.R2`: выбор survivor/reclaim и обязанность выключения принадлежат A.012; использование normal reclaim подтверждено EV-00310.

# Annex B. Ordinary-side transition components

## [B.001] ManagedL3BoundaryLifecycle

Direct lifecycle Machinery ordinary-side transition. Она материализует и проверяет exact
managed-L3 door между Private network и ordinary host, не принимая ownership
Private-network service identity/default route или traffic-selection policy соседних Spaces.

**Implements / supports:**
- `VPNG-U001-R1.R3.R2` — [`full`]
- `VPNG-U004-R4.R6` — [`full`]
- `VPNG-M001-R1.R1.R1` — [`full`]
- `VPNG-M001-R1.R1.R2` — [`full`]
- `VPNG-M001-R1.R1.R4` — [`full`]
- `VPNG-M001-R1.R1.R5` — [`full`]
- `VPNG-D001-R1.R1.R3` — [`full`]
- `VPNG-D001-R1.R1.R3.R3` — [`full`]
- `VPNG-D001-R1.R1.R7` — [`full`]

**Evidence:** `EV-00000`

API

    @preflight(...) — fresh-classify absent / established / conflict without creating transition.
    @ensure(...) — create absent transition, repair provable owned drift, or confirm exact existing realization.
    @destroy(...) — remove owned transition and fresh-confirm endpoint absence.

Architectural decisions

1. `Independent transition lifecycle`
   *Component owns only managed-L3 boundary realization. Namespace/loopback belong to `C.007`; local identity/default route belong to `C.009`.*

2. `Recoverable absent transition and owned drift`
   *Exact Private-network environment with no boundary is valid and may be completed by ensure. If transition identity/ownership is proven, divergent properties owned by this realization should be repaired and re-verified where repair is safely expressible. Host-side endpoint with no environment remains conflict because name alone is insufficient ownership evidence.*

3. `Transport-ready, not portal-ready`
   *Established confirms reciprocal endpoint/backend invariants and handoff endpoints. Private ordinary-side readiness additionally requires `OrdinarySidePortalLifecycle`.*

4. `Realization-specific door`
   *Release 1 uses routed veth + Proxy ARP; reciprocal identity, UP state, Proxy ARP/rp_filter and host-side service reachability belong to this realization. Property drift is repairable only after reciprocal identity/ownership is proven; ambiguous or foreign structure is not adopted. Alternate netkit L3 remains behind the same contract.*

5. `Physical placement does not move ownership`
   *Concrete endpoints may reside in host and managed namespaces; that does not transfer host routing policy or Private service/default ownership into transition.*

Implementation

    design/NG3/code/python/rou/managed_network_domain.py — decomposed boundary lifecycle functions and current routed-veth realization.
    design/NG3/code/python/rou/controller_startup.py — ProductLifecycleControl startup composition.
    design/NG3/code/python/rou/controller_stop.py — ProductLifecycleControl cleanup composition.

# Annex C. Private network components

## [C.001] NetworkPolicyAdapter

Adapter является shared boundary от owner-scoped semantic network policy клиентов STACK к
lower network-policy domain Private network. Общая physical realization не сливает
различные semantic owners.

**Implements:**
- `VPNG-U001-R1.R1` — [`full`]
- `VPNG-U001-R1.R3.R6.R2` — [`full`]
- `VPNG-U003-R5` — [`partial`]
- `VPNG-U003-R5.R1` — [`full`]
- `VPNG-U001-R1.R4.R2.R1` — [`full`]
- `VPNG-U001-R1.R4.R2.R1.R1` — [`full`]
- `VPNG-U001-R4.R4.R6.R2.R1` — [`full`]
- `VPNG-U001-R4.R4.R6.R2.R5` — [`full`]
- `VPNG-U004-R4.R2` — [`full`]
- `VPNG-U004-R4.R3` — [`full`]
- `VPNG-U004-R4.R5` — [`full`]
- `VPNG-M001-R1.R1.R2` — [`full`]
- `VPNG-M001-R1.R1.R3` — [`full`]
- `VPNG-M001-R1.R1.R4` — [`full`]
- `VPNG-D001-R1.R1.R3` — [`full`]
- `VPNG-D001-R1.R1.R3.R2` — [`full`]
- `VPNG-D001-R1.R1.R5` — [`full`]

API

    @observe_owned_policy(...) — наблюдать текущее owned policy state.
    @apply(...) — применить desired semantic policy и подтвердить postcondition.
    @cleanup(...) — удалить owned policy и подтвердить отсутствие.

Architectural decisions

1. `Semantic boundary`
   *Upper callers передают semantic policy, а не Linux realization. Route tables, RPDB priorities, protocol markers, gateway/onlink representation, nft/sysctl syntax, command ordering и transaction scratch state остаются ниже Adapter.*

2. `Owner preservation`
   *Payload policy, probe policy и другие semantic owner scopes остаются различимыми при allocation, observation, mutation и cleanup даже при общей physical machinery.*

3. `Realization composition`
   *Для lower policy Adapter соединяет semantic Profile/path intent, current verified path/integration facts и internal owned-resource layout. Ни один из этих lower фактов не добавляется в human configuration только потому, что он нужен Linux.*

4. `Fail-closed incomplete realization`
   *Missing/ambiguous gateway, onlink или другой required physical fact нельзя угадывать из ambient routing либо молча выбрасывать. Зависимый lower policy остается unconfirmed/restrictive, пока достаточная realization не будет доказана.*

5. `Internal resource allocation`
   *Numeric/internal resource layout выбирается ниже semantic boundary. `NetworkPolicyLayoutCalculator` строит layout из semantic owner demand и injected platform space; route-priority realization types являются consumers этого layout, а не authority его глобального выбора.*

6. `Convergence delegation`
   *`NetworkPolicyEnforcer` получает уже выбранный desired lower state/postcondition и отвечает за его достижение/verification. Он не выбирает semantic policy и не расширяет API Space вокруг Adapter.*

7. `Cross-Space Device publication`
   *Один normalized Device publication intent требует двух independently verified postconditions: managed-domain local admission в `Private network` и host publication mapping в `VPN-GATE-managed host state`. Host-side occurrence того же semantic Adapter показывается в соседнем Space как отдельный `HostPublicationAdapter`; физическое размещение host nft state не расширяет ownership этого Private-network occurrence.*

8. `Path-scoped Device firewall lowering`
   *Для каждого current exact path Adapter сохраняет исходный порядок Device firewall rules и исключает только rules, чей optional selector не относится к этому path. Rule без selector остаётся Device-wide; `via if` сравнивается с уже текущим exact interface name path binding; `via peer` — с verified private-peer fact C.004. Explicit firewall остаётся одной ordered policy с terminal no-match DROP даже если после path filtering не осталось explicit rules; отдельный path-policy gate или второй user policy object не вводится. Сопоставление полей `IN/OUT` выполняется в цепочке `forward` до последующего преобразования исходного адреса VPN-GATE. Поэтому адреса и порты в Device firewall означают буквальные L3/L4-поля полезного трафика в этой точке фильтрации, а не внешнюю транспортную точку VPN и не значения после NAT.*

9. `Selector evidence is minimal and Device-scoped`
   *Exact-if selector использует только уже подтверждённый current PathBinding и не добавляет observation dependency. Peer selector разрешается только из verified current path facts C.004. Если `via peer` отсутствует во всех rules, peer observation вообще не является prerequisite policy realization. Если peer selector запрошен, confirmed absence другого peer является обычным non-match; observation failure либо неоднозначное совпадение requested peer не трактуется как отсутствие restriction и не разрешает allowing structural policy для затронутого Device.*

10. `Локальное разрешение probe является производным состоянием`
   *`probe local admission policy` не является самостоятельной пользовательской политикой. C.001/C.003 формируют ее как нижнюю часть точного предусловия выполнения проверки доступности, которым владеют A.007/C.008 по требованиям `VPNG-U003-R3.R6*`. Это состояние может разрешать только трафик, необходимый для конкретной попытки проверки и ее ответа, и не может расширять разрешения Profile или Device для полезного трафика.*

11. `Проверка WireGuard-пира имеет отдельного смыслового владельца`
   *Проверка постоянного внутритуннельного /32 конкретного WireGuard-пира может использовать ту же нижнюю Machinery маршрутизации и локального допуска только при отдельной области владения и точном текущем `PathBinding`. Это состояние служит D.002 для выбора пира, не является свидетельством доступности Profile, не меняет политику Profile и не создает разрешений для полезного трафика.*

12. `Общий physical probe plane не означает общий readiness verdict`
   *A.007 и D.002 используют один collision-free allocation/physical convergence scope, поэтому lower desired state должен сходиться как полный union всех текущих probe owners и sibling-owner state нельзя считать stale только потому, что конкретный consumer его не запрашивал. Readiness при этом подтверждается отдельно для semantic owner subset из одного fresh physical snapshot. Scoped verification обязана знать полный accepted union: физические объекты другого принятого owner игнорируются как sibling state, физически совпадающий rule может удовлетворять нескольким owners, а неизвестный owned объект вне полного accepted union остается конфликтом и не маскируется как sibling. Generalized R8 добавляет отдельный group-endpoint semantic owner рядом с A.007 Profile owner и WireGuard peer owner; group verdict не наследует peer/Profile verdict даже при совпадении physical target/rule. Таким образом missing/problem одного accepted semantic owner не обязан автоматически запрещать точный sibling attempt, но неприписываемый конфликт общей probe ownership boundary остается fail-closed.*

**Материализация:** lower probe owners теперь различают A.007 `ProbePolicyOwner(profile_id, LogicalPathId)`, peer technical owner `WireGuardPeerProbeOwner(device_id, peer_id)` и stable recoverable-group owner `WireGuardGroupProbeOwner(profile_id, device_id)`. Group owner намеренно не содержит current `peer_id`: peer является изменяемым владельцем группы, а не частью ее semantic identity. Peer и group wrappers используют один `bound_probe_policy.py` projector и потому имеют одинаковый physical route/RPDB/local-admission contract без создания новых `LogicalPathId`. `verify_probe_execution_precondition_scoped(snapshot, full_desired, requested_owners, platform)` материализует owner-scoped readiness из одного fresh snapshot и полного accepted union: missing sibling state не блокирует requested owner, missing requested state блокирует, physical local rule может подтверждать несколько semantic owners, а reserved probe object вне полного union остается global fail-closed stale/conflict. `WireGuardGroupProbeExecutor` требует exact confirmed group context до обращения к общему C.008 ICMP Driver и дополнительно проверяет canonical group identity и внутригрупповую цель. Legacy whole-scope verifier сохранен без изменения semantics.

`probe_plane_desired.py` теперь собирает typed A.007 Profile intents, D.002 peer intents и
stable recoverable-group intents в один детерминированный C.001 allocation и один полный
`ProbeNetworkPolicyDesiredState` union. Composition fail-closed проверяет current
Profile/path membership, exact current `RoutePriorityPathRoute` для D.002 intents и
уникальность semantic owner до allocation; physical lowering по-прежнему принадлежит одному
`bound_probe_policy.py`, а не новому projector.

**Evidence:** `EV-00160`, `EV-00170`, `EV-00200`, `EV-00210`, `EV-00280`.

Production alpha materializes эту composition: current managed-WireGuard group memberships
проецируются только на подтвержденные current Device paths; peer/group owners входят в тот же
structural probe-local desired и в тот же probe-routing convergence, что A.007 owners.
Availability cycle проверяет A.007 subset через
`verify_probe_execution_precondition_scoped(...)`, сохраняя полный union как global
stale/conflict boundary. Legacy A.007-only direct test/experiment seam сохранен без изменения
whole-scope semantics.

**Материализация:** C.001 полностью материализует peer-probe lower contribution к
`VPNG-U003-R5.R1` [`full`] и общий local contribution к `VPNG-U003-R5` [`partial`]: полный
A.007+D.002 probe-owner union, collision-free lower allocation, full-union convergence и
owner-scoped readiness работают в production alpha. Peer/group
selection и Profile-evidence semantics принадлежат D.002/A.007 и не входят в локальную
peer-probe обязанность C.001. Корневой edge `VPNG-U003-R5` остается [`partial`], потому что
C.001 предоставляет только нижний probe-policy/readiness contribution к более широкому
WireGuard multi-peer поведению.

**Current-model note:** peer-specific technical owner / owner-scoped readiness остаются
прямо применимыми к текущему `VPNG-U003-R5.R1`. Реализованные
`WireGuardGroupProbeOwner(profile_id, device_id)` и optional group-endpoint probing ниже
сохраняются как implemented-history старой Profile-derived group model и требуют remap к
текущей exact-subnet realization semantics. C.001 не определяет необходимую granularity
такого probing. Текущий `VPNG-U003-R5.R11.C1` фиксирует принятую на данный момент границу
scope до отдельного продуктового решения, но не является архитектурным запретом на более
мелкую network/subnet-specific проверку.

## [C.002] NetworkPolicyLayoutCalculator

Pure Calculator внутреннего resource layout.

**Implements:**
- `VPNG-U001-R1.R1` — [`full`]
- `VPNG-U003-R3.R6` — [`full`]
- `VPNG-U004-R4` — [`full`]
- `VPNG-U004-R4.R1` — [`full`]
- `VPNG-U004-R4.R2` — [`full`]
- `VPNG-U004-R4.R5` — [`full`]
- `VPNG-U004-R4.R6` — [`full`]
- `VPNG-M001-R1.R1.R2` — [`full`]
- `VPNG-M001-R1.R1.R4` — [`full`]
- `VPNG-M001-R1.R1.R5` — [`full`]
- `VPNG-D001-R1.R1.R1` — [`full`]
- `VPNG-D001-R1.R1.R3` — [`full`]
- `VPNG-D001-R1.R1.R3.R1` — [`full`]
- `VPNG-D001-R1.R1.R3.R2` — [`full`]
 Он получает semantic owner demand и injected
platform resource space и возвращает детерминированное распределение внутренних
routing-table, RPDB, route-marker, metric и nft namespace ресурсов.

API

    allocate(payload_profiles, probe_routing_demands, platform) — построить NetworkPolicyLayout без observation или mutation внешней среды.

Его API не входит в API Space: numeric/internal allocation требуется только
`NetworkPolicyAdapter` и не является самостоятельным контрактом для STACK.

Architectural decisions

1. `Semantic ownership first`
   *Allocation начинается от semantic owner scopes. Kernel table/rule/protocol/metric numbers являются internal realization и не становятся identity пользователя или policy owner.*

2. `Deterministic current allocation`
   *Одинаковый accepted owner set и platform space дают одинаковый layout. Durable allocation journal/hash map не требуется, а стабильность numeric IDs между structural configuration changes не обещается.*

3. `Separated resource classes`
   *Payload и probe используют раздельные table/RPDB pools. Probe RPDB должен иметь более высокий precedence, payload RPDB — выполняться до ambient/main lookup.*

4. `Payload domain completeness`
   *Каждый enabled payload Profile получает собственную internal routing table даже при zero-path state. Zero-path Profile сохраняет table/terminal guard allocation, но не получает preference/scratch metric space.*

5. `Metric workspace`
   *Для Profile с реализованными paths выделяются strictly increasing preference slots, при необходимости отдельный scratch slot для make-before-break и отдельный terminal guard metric. Непредставимый path count отвергается до mutation.*

6. `Dispatch ordering`
   *Payload dispatch priorities распределяются детерминированно: longest prefix first, затем network address, затем Profile ID только как deterministic tie-break.*

7. `Allocation is not cleanup authority`
   *Reserved pool membership и current allocation map сами по себе не доказывают ownership произвольного kernel object. Stale/foreign cleanup требует отдельной exact observation/shape classification.*

8. `Injected platform contract`
   *Конкретные Linux numeric pools, protocol markers и nft namespace приходят через platform contract, не из user configuration. Их конкретные значения являются evidence-gated platform facts, а не частью semantic API Calculator.*

9. `Граница вклада в безопасность`
   *Для `VPNG-U004-R4` полный вклад C.002 ограничен представимостью внутреннего распределения ресурсов: непредставимое или противоречивое распределение должно быть отклонено до изменения сетевого состояния. Ограничивающее применение политики и подтверждение безопасного состояния принадлежат C.003/C.005. Поэтому [`full`] у C.002 означает полную материализацию обязанности именно этого компонента, а не самостоятельное выполнение им всего `VPNG-U004-R4`.*

## [C.003] NetworkPolicyEnforcer

Enforcer отвечает только за достижение и подтверждение переданного desired state.
Он не является Space API: в дереве `Residents` его parent — `NetworkPolicyAdapter`,
а independently demanded safety/lifecycle API вынесен в sibling `@ForwardingGate`.

**Implements:**
- `VPNG-U004-R4.R2` — [`full`]
- `VPNG-U004-R4.R3` — [`full`]
- `VPNG-U003-R3.R9` — [`full`]
- `VPNG-U004-R4.R3.R2` — [`full`]
- `VPNG-U004-R4.R5` — [`full`]
- `VPNG-M001-R1.R1.R2` — [`full`]
- `VPNG-M001-R1.R1.R3` — [`full`]
- `VPNG-D001-R1.R1.R1` — [`full`]
- `VPNG-D001-R1.R1.R5` — [`full`]

API

    converge_priority(...) — изменить только effective order неизменного набора eligible paths.
    converge_structural(...) — привести более широкое structural policy state к desired postcondition.

Architectural decisions

1. `Общий контракт convergence`
   *Каждая попытка строится от fresh authoritative observation: observe -> plan -> bounded actuation -> fresh observation -> exact postcondition verification. Успех lower command не является подтверждением результата; stale plan не переигрывается, hidden retry отсутствует.*

2. `Два класса transition`
   *Pure-priority transition и structural transition имеют разные safety proofs и не должны схлопываться в один универсальный mutation algorithm.*

   1. `Pure priority`
      *Когда меняется только порядок того же eligible path set, используется make-before-break permutation внутри одного independently observable route-key domain. Path membership сохраняется; временная duplicate route допустима только для того же logical path; Profile считается converged только после fresh verification всех затронутых domains.*

   2. `Structural`
      *Изменение membership, direction, filtering/NAT или другой structural semantics допускает временное ограничение forwarding. Enforcer принимает complete desired lower state как input и не является владельцем его semantic compilation.*

3. `Structural barrier dependency`
   *Перед allowing structural mutation Enforcer требует независимо подтвержденный `ForwardingGate=DISABLED`. Сам `ForwardingGate` не является child Enforcer: его API независимо востребован lifecycle/safety клиентами. Gate блокирует routed IPv4 forwarding, но не делает автоматически безопасным local `stack_input/stack_output` traffic; такие owner classes сохраняют собственные atomic/exact safety contracts.*

4. `Exact-before-release`
   *Structural state изменяется под закрытым gate: сначала restrictive guards и удаление stale activation/routing state, затем required routes и nft state, затем activation dispatch. Gate может быть открыт только после exact routing+nft postcondition; после открытия выполняется fresh final verification.*

5. `Failure postcondition`
   *После partial/failed mutation Enforcer заново наблюдает authoritative state и не продолжает stale plan. Неподтвержденное состояние остается restrictive. Если final verification после открытия gate не проходит, Enforcer пытается вернуть gate в verified DISABLED и сообщает failure, а не success. Любая более поздняя retry/reconciliation attempt принадлежит caller/Manager и начинается из нового fresh state.*

6. `Lower technical boundary`
   *Drivers/Readers/Executors и Backend-композиции предоставляют observation/actuation primitives, но не выбирают desired state и не владеют convergence. Linux JSON/argv shapes, numeric pools и platform constants принадлежат lower technical realization, а не API Enforcer.*


## [C.004] VPNPathAdapter

Adapter является boundary между logical VPN-path semantics и уже provisioned concrete VPN
endpoint внутри Private network. Он наблюдает/проверяет lower-domain facts, но не создает и
не управляет VPN session как таковой.

**Implements:**
- `VPNG-U001-R1.R3.R1` — [`partial`]
- `VPNG-U001-R1.R3.R1.R2.R1` — [`full`]
- `VPNG-U001-R1.R3.R1.R3` — [`full`]
- `VPNG-U001-R1.R3.R1.R3.R2` — [`full`]
- `VPNG-U001-R1.R3.R1.R3.R2.R1` — [`full`]
- `VPNG-U001-R1.R3.R1.R3.R2.R2` — [`full`]
- `VPNG-U001-R1.R3.R1.R3.R2.R3` — [`partial`]
- `VPNG-U001-R1.R4.R2.R1.R1` — [`full`]
- `VPNG-U001-R4.R4.R6.R2.R5` — [`full`]
- `VPNG-D001-R1.R1.R3` — [`full`]
- `VPNG-D001-R1.R1.R5` — [`full`]

API

    @observe_device_endpoints(require_private_peer=false) — получить свежие candidate endpoints из Private network; при `require_private_peer=true` дополнительно получить confirmed private/inner P2P peer fact либо confirmed absence такого fact для exact endpoint generation.
    @verify_path_binding(...) — подтвердить current endpoint для logical path либо вернуть absent/ambiguous/wrong-domain/unusable result.

Architectural decisions

1. `Observation, not provisioning`
   *Adapter только наблюдает и проверяет уже существующий endpoint. Создание VPN session, credentials, protocol configuration и помещение endpoint в Private network принадлежат либо внешней VPN integration/admin side, либо D.001 для явно управляемого Device; сам C.004 provisioning не выполняет.*

2. `Fresh authoritative observation`
   *Каждое observation получает новый полный snapshot relevant endpoint inventory. Periodic timer является только wakeup mechanism; cache/generation registry не становится source of truth.*

3. `Failure is not absence`
   *Command/parse/observation failure возвращается как observation failure и не превращается в пустой endpoint set. Неизвестное состояние нельзя интерпретировать как доказанное отсутствие.*

4. `Concrete endpoint identity`
   *Current endpoint различается по concrete interface generation, включая exact `(ifname, ifindex)`. Same-name replacement не наследует current binding автоматически.*

5. `Binding postcondition`
   *Успешный binding должен доказать, что endpoint находится в Private network, соответствует normalized logical-path intent, выбран однозначно и не является superseded generation. Новый endpoint становится current только после нового observation+verification.*

6. `No upper policy ownership`
   *Adapter не выбирает Profile policy, Device preference, payload eligibility или availability health и не определяет human configuration grammar.*

7. `Exact-if selector consumes existing binding identity`
   *Rule-local `via if <exact-ifname>` не требует нового observation contract: applicability проверяется только после обычного Device binding по current exact `InterfaceIdentity(ifname, ifindex)`. Совпадение имени вне current paths этого Device не имеет значения.*

8. `Private P2P peer is a demand-scoped endpoint fact, not path identity`
   *Для current Linux point-to-point endpoint Adapter может fresh-observe inner/private peer IPv4 из interface address state и привязать его только к exact `(ifname, ifindex)` generation. Эта дополнительная observation требуется только когда accepted Device policy содержит `via peer`; конфигурация без такого selector сохраняет прежний link-only endpoint-observation contract. При запрошенной peer observation link/address snapshots должны быть взаимно совместимы; race/mismatch является observation failure. Peer fact не создаёт Device ownership: selector resolution выполняется только после обычного Device binding.*

9. `Inner peer is not transport provenance`
   *Внутренний адрес удаленной стороны point-to-point-интерфейса принципиально отличается от внешней транспортной точки VPN-соединения или сервера. `EV-00020` подтверждает, что такой внутренний адрес виден при обычном наблюдении адресов TUN-интерфейса, тогда как транспортная точка VPN, реализованного в пользовательском пространстве, из этих данных не выводится. Если поддерживаемая интеграция отдельно подтверждает происхождение транспортной точки, она по-прежнему связывается с точным текущим `PathBinding` и не подменяется внутренним адресом удаленной стороны.*

10. `Binding is not route realization`
   *`VPNPathAdapter` доказывает current concrete endpoint, но не угадывает Linux `gateway/onlink`. Exact route realization предоставляет отдельная capability supported integration contract в `VPN external ends`; generic `NetworkPolicyAdapter` только потребляет этот уже доказанный lower fact. Direct-device realization является одной explicit integration capability, а не универсальным свойством bound interface.*

11. `Fresh presence observation может предшествовать lifecycle demand`
   *`observe_device_endpoints(...)` может использоваться как свежий read-only вход для расчета числа уже присутствующих Profile-eligible endpoints до A.012. Такое наблюдение не создает `PathBinding`, не меняет retained binding state и не становится lifecycle owner; после возможной D.001 mutation обычный binding postcondition подтверждается новым observation.*

**Evidence:** `EV-00300`

**Материализация:** C.004 получает fresh inventory как для обычного binding, так и для
read-only presence observation до A.012 и между ordinary/reserve attempts. Alpha использует
tentative binding projection, не сохраняя ее next state; normal binding после lifecycle
mutation выполняется заново. Stable logical path slots сохраняют exact
`InterfaceIdentity(ifname, ifindex)` при сохранении текущего endpoint и освобождаются при его
исчезновении; same-name replacement с новым generation получает binding только после fresh
observation. Release guard сверяет exact current binding generations с подтвержденной
replacement policy.

Локальные обязанности C.004 по `VPNG-U001-R1.R3.R1.R2.R1`,
`VPNG-U001-R1.R3.R1.R3`, `VPNG-U001-R1.R3.R1.R3.R2`,
`VPNG-U001-R1.R3.R1.R3.R2.R1` и `VPNG-U001-R1.R3.R1.R3.R2.R2`
materialized полностью [`full`]. Для `VPNG-U001-R1.R3.R1.R3.R2.R3` C.004 предоставляет
точную generation boundary, по которой зависимое состояние может быть признано устаревшим,
но само invalidation availability и иного owner-specific состояния принадлежит соответствующим
владельцам; поэтому edge остается [`partial`]. Общий `VPNG-U001-R1.R3.R1` также [`partial`]:
C.004 обеспечивает различимость и binding VPN-путей, но не владеет всей availability/failover
семантикой этого parent.

C.004 не владеет `warm_paths`, расчетом target/deficit или lifecycle demand. Его свежие
presence/binding facts являются входами A.013/A.012; выбор и actuation demand принадлежат этим
верхним компонентам. Использование наблюдений подтверждено EV-00300/EV-00310.

## [C.005] ForwardingGate

Самостоятельный bounded Enforcer корневого IPv4 forwarding state Private network.

**Implements:**
- `VPNG-U004-R4.R2` — [`full`]
- `VPNG-U004-R4.R3.R2` — [`full`]
- `VPNG-U004-R4.R4` — [`full`]
- `VPNG-U004-R4.R5` — [`full`]
- `VPNG-U004-R4.R6` — [`full`]
 Его
verified DISABLED state используется как structural safety barrier, но тот же contract нужен
startup, shutdown и recovery независимо от `NetworkPolicyAdapter`.

API

    @observe(∅) — получить свежий authoritative gate state.
    @converge(...) — observe, при необходимости выполнить mutation и свежим reread подтвердить requested state.

Architectural decisions

1. `Owned state`
   *Gate управляет IPv4 forwarding state внутри Private network. Это не host-global forwarding state и не право изменять ordinary host namespace.*

2. `Verified state change`
   *Один converge-вызов выполняет fresh observe -> optional mutation -> fresh observe. Lower write result не является подтверждением. Даже failed write может завершиться success только если независимое финальное observation уже доказывает exact desired state.*

3. `Barrier postcondition`
   *Для structural mutation достаточным barrier является только freshly observed `DISABLED`. Невозможность наблюдать или подтвердить это состояние не разрешает начинать/продолжать allowing structural rebuild.*

4. `Scope of protection`
   *`DISABLED` блокирует routed IPv4 forwarding во всем Private network и поэтому может временно затронуть Profiles, чья policy не менялась. Он не блокирует local INPUT/OUTPUT traffic; соответствующие local owner classes требуют собственных safety contracts.*

5. `Mechanism independence`
   *Gate находится ниже пользовательской configuration/policy и не зависит от Profile direction, NAT/firewall grammar или текущего resource allocation. Глобальный forwarding primitive выбран в том числе потому, что остается применимым, когда nft ownership или routing/path realization еще не доверены.*

6. `Bounded lifecycle`
   *Enforcer не содержит hidden retry loop и не владеет continuous maintenance. Повторная попытка, если она нужна, начинается caller'ом из нового fresh state.*

## [C.006] ForwardingGateDriver

Технический Driver к managed-domain forwarding state.

**Supports implementation of:**
- `VPNG-U004-R4.R2` — [`full`]
- `VPNG-U004-R4.R3.R2` — [`full`]
- `VPNG-U004-R4.R4` — [`full`]
- `VPNG-U004-R4.R5` — [`full`]
- `VPNG-U004-R4.R6` — [`full`]

Сам по себе Driver не реализует semantic requirement postcondition: он предоставляет
technical read/write primitive для `ForwardingGate`, который выполняет fresh
observe/mutate/re-observe verification.
 В дереве `Residents` он является
child `ForwardingGate`, но его spec остается плоским addendum-соседом остальных компонентов
Space.

API

    observe_forwarding_gate(∅) — вернуть свежий technical gate state.
    set_forwarding_gate(...) — выполнить одну lower mutation attempt без implied confirmation.

Architectural decisions

1. `Technical boundary`
   *Driver предоставляет только fresh observation и одну mutation attempt. Он не выбирает desired state, не подтверждает Enforcer postcondition и не владеет retry/reconciliation.*

2. `Linux realization`
   *Текущая Linux-реализация читает/изменяет managed-network-namespace `net.ipv4.ip_forward`; process/command success остается техническим результатом и не заменяет fresh observation.*


## [C.007] ManagedNetworkEnvironmentLifecycle

Direct lifecycle Machinery базовой Linux-materialization Private network: named network
namespace + loopback. Она не материализует ordinary-side transition и не конфигурирует
stack-local address/default route.

**Implements / supports:**
- `VPNG-U004-R4.R6` — [`full`]
- `VPNG-M001-R1.R1.R1` — [`full`]
- `VPNG-M001-R1.R1.R2` — [`full`]
- `VPNG-M001-R1.R1.R4` — [`full`]
- `VPNG-M001-R1.R1.R5` — [`full`]
- `VPNG-D001-R1.R1.R3` — [`full`]
- `VPNG-D001-R1.R1.R7` — [`full`]

**Evidence:** `EV-00000`

API

    @preflight(...) — fresh-read namespace/loopback under protective containment; absent environment is valid.
    @ensure(...) — create absent namespace + loopback, repair provable owned drift, or confirm exact existing state.
    @destroy(...) — remove environment after dependent cleanup and fresh-confirm namespace absence.

Architectural decisions

1. `Space is not namespace`
   *Owned artifacts are namespace instance + loopback state. Absence of materialization does not remove the architectural Space.*

2. `Containment before trust`
   *До признания существующего namespace пригодным разрешены вход в него и чтение состояния ForwardingGate, необходимые только для установления защитного ограничения. Наблюдение и исправление остальных принадлежащих VPN-GATE свойств среды начинается лишь после свежего подтверждения `ForwardingGate=DISABLED`. После подтверждения принадлежности и идентичности среды отклонение ее управляемых свойств, например состояния loopback-интерфейса, исправляется, а не считается само по себе основанием отвергнуть среду.*

3. `Environment without door is valid`
   *Exact namespace/loopback with absent ordinary-side transition is a normal recoverable intermediate state.*

4. `No transition/portal ownership`
   *This component neither creates host-side boundary endpoints nor manages stack-local address/default routing.*

5. `Destroy is dependency-last`
   *Normal cleanup destroys environment only after portal/transition cleanup attempts. Namespace absence is a stronger final postcondition for all contained Private-network artifacts.*

Implementation

    design/NG3/code/python/rou/managed_network_domain.py — decomposed environment lifecycle functions.
    design/NG3/code/python/rou/controller_startup.py — ProductLifecycleControl startup composition.
    design/NG3/code/python/rou/controller_stop.py — ProductLifecycleControl cleanup composition.


## [C.008] ActiveProbeDriver

Technical Driver одного bounded physical availability attempt через exact current VPN path.
Он скрывает mechanism-specific execution от Agent и не владеет scheduling, confirmation или
remote availability semantics.

**Implements:**
- `VPNG-U003-R3.R6` — [`full`]
- `VPNG-U003-R5` — [`partial`]
- `VPNG-U003-R5.R1` — [`full`]
- `VPNG-U003-R3.R6.R1` — [`full`]
- `VPNG-U003-R3.R6.R3` — [`full`]
- `VPNG-U003-R3.R6.R3.R1` — [`full`]
- `VPNG-U003-R3.R6.R3.R1.R1` — [`full`]
- `VPNG-D001-R1.R1.R3.R2` — [`full`]
- `VPNG-D001-R1.R1.R5` — [`full`]

API

    @execute(current_path, mechanism, target, deadline) — выполнить один bounded attempt и вернуть reply / no_reply / local_error с bounded diagnostic.

Architectural decisions

1. `One attempt only`
   *Driver не планирует cadence, не повторяет попытку и не меняет availability state. Release-1 implementation выполняет один ICMP echo attempt.*

2. `Exact path execution`
   *Physical attempt привязан к current endpoint (`ping -I <current-ifname>` для Release 1) и запускается только после подтвержденного caller'ом probe execution precondition.*

3. `Technical result is not semantic evidence`
   *`reply/no_reply/local_error` — lower facts. Mapping в positive/negative/no_evidence и stale-context rejection принадлежат AvailabilityProbeAgent/execution gate.*

4. `Bounded failure`
   *Reply deadline и outer process grace являются finite lower runtime parameters. Spawn/timeout/other execution error не может оставить attempt indefinitely in flight.*

5. `Probe isolation, not conntrack freshness for its own sake`
   *Release 1 требует, чтобы probe-local state не выбирал/мигрировал payload routing и не восстанавливался как payload packet mark. Отдельный conntrack cleanup лишь ради новой technical identity каждой probe generation не является correctness prerequisite.*

6. `Portal boundary`
   *Driver отправляет/принимает probe IP через VPN-side IP portal; remote target и VPN endpoint остаются предметностью соседнего VPN external ends / local endpoint inventory, а не становятся child artifacts Driver.*

7. `Повторное использование точного контракта одной проверки`
   *D.002 вправе использовать этот Driver для peer probe и optional recoverable-group endpoint probe только после materialization отдельного semantic owner/precondition для каждого смысла. Совпадает полный технический контракт: одна exact IPv4 target через один exact current endpoint, bounded attempt и `reply/no_reply/local_error`. Смысл результата как peer health, group end-to-end health или Profile availability определяется upper owner, а не C.008.*

**Материализация:** `LinuxIcmpProbeDriver.execute(IcmpProbePhysicalContext)` принимает только exact current `InterfaceIdentity` и IPv4 target и возвращает тот же bounded `reply/no_reply/local_error` technical result без Profile/path semantic identity. Существующий A.007 `check(ProbeObservationContext)` сохранен как совместимый wrapper и unit-equivalence подтверждает идентичную physical command shape. D.002 сможет вызывать тот же Driver после отдельного C.001 peer-probe precondition; выбор пира и смысл результата в C.008 не перенесены.

**Current-model note:** reusable exact single-attempt contract directly supports peer-specific
technical checks of current `VPNG-U003-R5.R1`. Упоминание optional recoverable-group endpoint
probe сохраняется как implemented-history; required network/subnet-specific probe granularity
не определяется C.008 и остается предметом отдельного product/architecture decision.

## [C.009] OrdinarySidePortalLifecycle

Direct lifecycle Machinery Private-network ordinary-side portal realization. Работает после
established `ManagedL3BoundaryLifecycle` и владеет exact stack-local IPv4 identity +
ordinary-side default routing state на current private-facing endpoint.

**Implements / supports:**
- `VPNG-U004-R4.R6` — [`full`]
- `VPNG-M001-R1.R1.R1` — [`full`]
- `VPNG-M001-R1.R1.R2` — [`full`]
- `VPNG-M001-R1.R1.R4` — [`full`]
- `VPNG-M001-R1.R1.R5` — [`full`]
- `VPNG-D001-R1.R1.R3` — [`full`]
- `VPNG-D001-R1.R1.R7` — [`full`]

**Evidence:** `EV-00000`

API

    @observe(...) — fresh-observe owned address/default-route state on exact current private-facing endpoint.
    @ensure(...) — converge exact owned portal state and fresh-verify it.
    @cleanup(...) — remove owned portal state and fresh-confirm absence when endpoint exists.

Architectural decisions

1. `Transition dependency, not ownership`
   *Lifecycle requires an exact current private-facing transition endpoint but does not create/delete that transition.*

2. `Authoritative exclusive portal convergence`
   *Dedicated private-facing endpoint is an exclusive realization of this portal, not a shared architectural object. Its IPv4/default-route contents are therefore exact owned state: extra or missing state is repairable drift, and whole-scope flush/rebuild is permitted for this endpoint.*

3. `Cleanup before door removal`
   *Normal stop removes portal state before destroying transition. If later transition removal proves endpoint absence, that stronger postcondition proves portal artifacts cannot remain active.*

4. `No generic routing role`
   *Payload/Profile routes remain NetworkPolicyAdapter artifacts; this lifecycle owns only stack-local identity and ordinary-side default.*

Implementation

    design/NG3/code/python/rou/managed_network_domain.py — decomposed portal lifecycle functions/current Linux realization.
    design/NG3/code/python/rou/controller_startup.py — ProductLifecycleControl startup composition.
    design/NG3/code/python/rou/controller_stop.py — ProductLifecycleControl cleanup composition.


## [C.010] ProtectivePayloadGate

Bounded Enforcer dedicated protective-mode containment state Private network.

**Implements / supports:**
- `VPNG-U004-R5` — [`full`]
- `VPNG-U004-R5.R2` — [`full`]
- `VPNG-U004-R5.R3` — [`full`]
- `VPNG-U004-R5.R4` — [`full`]

**Evidence:** `EV-00030`.

API

    @observe(∅) — fresh-observe exact dedicated protective containment state.
    @converge(ENABLED|DISABLED) — достичь и fresh-verify requested protective postcondition либо вернуть failure.

Architectural decisions

1. `One owned gate`
   *Защитное ограничение трафика является одним самостоятельно наблюдаемым и управляемым Artifact, а не композицией C.005 с отдельным host-side gate. Результаты, сведенные в `EV-00030`, подтверждают техническую осуществимость двухбарьерного варианта, но выбранная архитектура использует один владеющий этим состоянием компонент.*

2. `Complete IPv4 containment`
   *ENABLED запрещает ordinary-boundary IPv4 INPUT, ordinary-boundary IPv4 OUTPUT и весь IPv4 FORWARD внутри Private network. Поэтому ordinary->VPN, VPN->ordinary и VPN->VPN не требуют разных public gates.*

3. `Preserve runtime state`
   *Gate не уничтожает namespace, interfaces, routes, bindings или normal policy state. Подтвержденный в `EV-00030` вариант Linux-реализации использует отдельную принадлежащую компоненту таблицу nftables.*

4. `Bounded verification`
   *Один converge-вызов выполняет fresh observation -> optional bounded mutation -> fresh observation. Continuous retry/recovery принадлежит A.011.*

5. `Independent from structural ForwardingGate`
   *C.005 остается structural-transition barrier. Protective mode не переопределяет его API/ownership и не зависит от изменения `ip_forward`.*

Implementation

    design/NG3/code/python/rou/protective_payload_gate.py — C.010 bounded convergence contract and explicit observation/result states.
    design/NG3/code/python/rou/linux_protective_payload_gate.py — strict Linux nft observation and one-transaction owned mutation realization.

# Annex D. VPN external ends components

## [D.001] ManagedVPNAdapter

Direct Adapter от нормализованного намерения управляемого Device к базовой реализации
конкретной поддерживаемой VPN-интеграции. Он не выбирает политику Profile, не определяет
доступность бизнес-сети и не принимает под управление уже существующие внешние VPN-службы.

**Implements:**
- `VPNG-U001-R1.R5` — [`full`]
- `VPNG-U001-R1.R5.R1` — [`full`]
- `VPNG-U001-R1.R5.R2` — [`full`]
- `VPNG-U001-R1.R5.R2.R1` — [`full`]
- `VPNG-U001-R1.R5.R5` — [`full`]
- `VPNG-U001-R1.R5.R6` — [`partial`]
- `VPNG-U001-R1.R5.R6.R1` — [`full`]
- `VPNG-U001-R1.R5.R6.R2` — [`partial`]

**Partial remainder for `VPNG-U001-R1.R5.R6` / `VPNG-U001-R1.R5.R6.R2`:** реализованный managed-WireGuard configuration contract требует явно заданный transport `endpoint` для каждого peer и поэтому пока не покрывает server-side/incoming peer без заранее известной удаленной transport endpoint; поддержка такого server/bidirectional режима требует refactor.

API

    @converge_present(desired_base) — заново наблюдать принадлежащую VPN-GATE область, подготовить или обновить конфигурацию и VPN-экземпляр, затем вернуть success только после свежего подтверждения требуемой базовой реализации.
    @converge_absent(device_id) — остановить и удалить только принадлежащую VPN-GATE реализацию и свежим наблюдением подтвердить ее отсутствие.
    @desired_generation(device_id, desired_base) — свежо проверить входные secret references и вычислить непрозрачный токен желаемого базового поколения без сетевой мутации.
    @observe(device_id) — заново наблюдать принадлежащую VPN-GATE базовую реализацию либо доказанное отсутствие/problem, не принимая под управление внешний экземпляр.
    @confirm_present(device_id, desired_base) — read-only fresh verification exact owned base realization; вернуть confirmed generation + InterfaceIdentity либо unconfirmed/problem без repair/start/stop.
    @retire_exact(device_id, expected_identity, expected_generation, desired_base) — selective retirement только указанной freshly confirmed реализации после upper dependency authorization; mismatch/unconfirmed не удаляет replacement.

Implementation

    design/NG3/code/python/rou/managed_wireguard_adapter.py — Linux Direct Adapter для базового поколения управляемого WireGuard: безопасное чтение ссылок на секреты, ownership marker, fresh observation, подтвержденные present/absent и перезапуск измененного базового поколения.

Architectural decisions

1. `Только явно переданное владение`
   *D.001 вызывается только для Device с явно нормализованным намерением управления. Если такого намерения нет, существующие конфигурация и служба администратора остаются внешними, а C.004 продолжает прежнее наблюдение и привязку.*

2. `Завершение определяется подтвержденным результатом`
   *Успех означает подтвержденное фактическое состояние, а не запись файла, нулевой код завершения команды диспетчера служб или отправку запроса. Желаемое поколение конфигурации и подтвержденное поколение работающего VPN-экземпляра различаются явно.*

3. `Особенности VPN-технологии остаются ниже Adapter`
   *OpenVPN, WireGuard, L2TP и другие поддерживаемые интеграции могут требовать разных способов подготовки конфигурации, запуска и наблюдения. Совпадение команды systemd не создает самостоятельный универсальный `SystemdDriver`; нижняя граница переиспользуется только при совпадении полного технического контракта.*

4. `Измененная базовая конфигурация образует новое поколение`
   *Если изменение принадлежащей конфигурации нельзя доказанно применить точной операцией reload конкретной интеграции, D.001 выполняет stop → подтвержденное отсутствие → новую базовую конфигурацию → start → свежее подтверждение. Скрытого состояния продолжения между поколениями нет.*

5. `Базовая конфигурация WireGuard не содержит изменяемого владельца общего префикса`
   *Для WireGuard под управлением D.002 базовая реализация содержит постоянные идентичности пиров, их транспортные точки и индивидуальные проверочные /32, но не содержит текущего владельца общего префикса полезного трафика. После полного перезапуска базовой реализации владелец сначала отсутствует и выбирается заново по свежему наблюдению.*

6. `Секреты являются входом, а не скрытым хранилищем`
   *D.001 получает нормализованные абсолютные ссылки на файлы секретов. Непосредственно перед изменением базовой реализации он должен свежим наблюдением подтвердить, что это обычный файл, а не символическая ссылка, что файл принадлежит эффективному UID процесса, который читает секрет, и недоступен группе и остальным пользователям. Значение секрета не возвращается в верхние компоненты и не публикуется. Изменение содержимого по прежней ссылке образует новое желаемое поколение; для сравнения допустим только необратимый криптографический хэш.*

7. `Управляемый WireGuard имеет один источник transport facts`
   *Точный interface и peer endpoints приходят из `managed_vpn`. D.001 не требует параллельного `expected_interfaces` или `allow_vpn_client`: точное намерение привязки и разрешения транспорта UDP выводятся из того же нормализованного управления. Для внешнего Device прежние поля сохраняют прежний смысл.*

8. `WireGuard не требует отдельной службы для базовой реализации`
   *Для `kind = "wireguard"` D.001 реализует базовое поколение непосредственно как kernel WireGuard netdevice внутри управляемого network domain. Создание, применение base configuration, наблюдение и удаление интерфейса составляют одну protocol-specific нижнюю границу; отдельный WireGuard systemd unit не является обязательным архитектурным объектом.*

9. `Принадлежность интерфейса проверяется до изменения или удаления`
   *Созданный D.001 WireGuard-интерфейс получает наблюдаемый `ifalias` ownership marker. Same-name объект без точного marker либо с другим netdevice kind считается конфликтом и не усыновляется/не удаляется. Marker является техническим доказательством происхождения объекта в принятой operating boundary, а не security boundary против root out-of-band mutation.*

10. `Изменение базового поколения безопасно проходит через отсутствие`
   *Exact present является идемпотентным. При изменении базовой конфигурации подтвержденно принадлежащий интерфейс удаляется, absence свежо подтверждается, затем создается и полностью проверяется новое поколение. Успех команды создания или `wg setconf` сам по себе не является подтверждением результата.*

11. `Диспетчер служб остается свойством конкретной VPN-интеграции`
   *OpenVPN/OpenConnect/L2TP могут использовать systemd или другой service lifecycle, если это требуется их полным нижним контрактом. Совпадение команды `systemctl` не вводит универсальный `SystemdDriver` и не заставляет WireGuard становиться службой.*

12. `Read-only exact base confirmation для GC retention`
   *confirm_present повторно проверяет desired secret references и prepared base generation локально, fresh-observes точный ownership/kind/ifname/ifindex, проверяет base configuration и permanent peer-probe /32, затем повторно сверяет identity. Не изменяет сеть и не выводит секреты. Совпадение возвращает exact confirmed generation/identity, отсутствие, mismatch или observation failure — unconfirmed/problem; никакого converge_present repair/start/restart/delete для одного retention verdict. Контракт использует текущую verification machinery D.001, но является отдельной read-only операцией.*

13. `Selective retire bound to expected generation`
   *Для A.012 selective reclaim D.001 принимает exact expected InterfaceIdentity и confirmed base generation. Непосредственно внутри D.001 ownership/delete guard повторно подтверждается именно эта реализация и действующее поколение; отсутствие или замена не позволяют удалить другой экземпляр, даже с тем же ownership marker. После actuation свежо подтверждается требуемый postcondition; replacement/drift не изображается как подтвержденное отсутствие. Не заявляется атомарная compare-delete вне принятой operating boundary. Broad owner-wide converge_absent остается отдельным explicit/global cleanup contract и не используется вместо exact selective retire.*

**F1 materialization frontier:** D.001 реализует отдельный read-only `confirm_present` и exact generation/identity-bound `retire_exact`. Локальные обязанности D.001 по `VPNG-U001-R1.R5.R2` и `VPNG-U001-R1.R5.R2.R1` материализованы полностью (`full`): exact confirmation и selective retirement. Careful/strict survivor selection, A.004 current-use protection и A.012 reclaim authorization/runtime integration принадлежат другим компонентам. Existing evidence ниже не является F1 acceptance; интеграционная приемка reclaim зафиксирована в EV-00310.

**Evidence:** `EV-00050`, `EV-00060`, `EV-00070`.

**Материализация:** Рабочий `LinuxManagedWireGuardAdapter` реализует выбранную
WireGuard-границу D.001: перед изменением проверяет файлы секретов, отличает принадлежащий
интерфейс по устойчивому ownership marker, не усыновляет одноименный внешний объект,
подтверждает exact base-state свежим наблюдением, сохраняет D.002-owned изменяемые
`AllowedIPs` при неизменном базовом поколении и выполняет измененное базовое поколение через
подтвержденное отсутствие старого интерфейса. Порядок пиров не входит в D.001 base generation,
поскольку является политикой D.002. Для daemon-based VPN нижняя service realization остается
integration-specific; существующие внешние VPN-службы остаются во внешнем управлении.
Локальные обязанности D.001 по `VPNG-U001-R1.R5`, `VPNG-U001-R1.R5.R1`, `VPNG-U001-R1.R5.R2` и `VPNG-U001-R1.R5.R5` материализованы полностью [`full`] в принятой
managed-WireGuard границе: exact owned base realization, fresh confirmation и removal по
принятому lifecycle demand. Ordinary/reserve selection принадлежит верхним компонентам;
EV-00300/EV-00310 подтверждают использование нижней границы в lifecycle.

F1 exact confirmation/retirement: `confirm_present` однократно подготавливает desired base,
дважды свежо проверяет точную принадлежащую реализацию (identity/ownership/kind и base-state)
и возвращает confirmed generation + `InterfaceIdentity` без network mutation. `retire_exact`
связывает expected generation и identity с той же prepared base, дважды проверяет реализацию,
выполняет существующий guarded delete не более одного раза без retry и подтверждает отсутствие
только по свежему валидированному inventory. Все exact inventory reads проверяют также unrelated
rows, duplicate names/indices и aliases до выводов об отношении или отсутствии; mismatch,
неоднозначность, malformed observation и replacement не превращаются в success. Broad cleanup
остается отдельным контрактом; атомарный compare-delete против произвольной root mutation не
заявляется. F1 evidence: implementation `846d8893a7191dfcc5e63388e070f6de94dbade8`,
NG3 Python run `45880822577` (25/25 jobs, 971 unit tests, real WireGuard exact confirm/retire PASS).
Исторические EV-00050/60/70 не заменяют это F1 evidence.




## [D.002] WireGuardPeerManager

Manager изменяемой peer/group realization одного явно управляемого WireGuard Device. Он
поддерживает отдельное техническое evidence пиров, выбирает подтвержденного владельца для
каждой recoverable network group, управляет поколением этой realization и публикует текущее
подтвержденное либо проблемное состояние.

**Implements:**
- `VPNG-U003-R5` — [`partial`]
- `VPNG-U003-R5.R1` — [`full`]
- `VPNG-U003-R5.R2` — [`partial`]
- `VPNG-U003-R5.R3` — [`partial`]
- `VPNG-U003-R5.R4` — [`partial`]
- `VPNG-U003-R5.R5` — [`partial`]
- `VPNG-U003-R5.R7` — [`partial`]
- `VPNG-U003-R5.R8` — [`partial`]
- `VPNG-U003-R5.R9` — [`partial`]
- `VPNG-U003-R5.R11` — [`partial`]

**Current-model refactor gaps:** перенесенная реализация использует `recoverable group`,
выводимую из `(Profile, managed WireGuard Device membership)`, тогда как текущая модель
`VPNG-U003-R5.R2` / `R5.R3` / `R5.R5` определяет альтернативы внутри Device по
дублирующейся точной подсети и не должна заставлять Profile выбирать или идентифицировать peer.
Перенесенные group-local peer order и `reserve` membership должны быть адаптированы к
текущим Device-level peer order / peer `reserve` semantics (`R5.R7` / `R5.R8` / `R5.R9`).
Optional per-group endpoint probing является implemented-history, но не соответствует текущему
`VPNG-U003-R5.R11.C1`, который до отдельного решения допускает только одну точку проверки на
Device. Текущий `VPNG-U003-R5.R6` (не задерживать failover на другой VPN-путь ожиданием
внутреннего WG recovery) и `VPNG-U003-R5.R10` (замедление повторного перебора) этой
перенесенной D.002 моделью не закрыты.

**Evidence:** `EV-00050`, `EV-00120`, `EV-00130`, `EV-00150`, `EV-00170`, `EV-00180`, `EV-00200`, `EV-00210`, `EV-00230`, `EV-00240`, `EV-00280`

API

    <подтвержденная базовая реализация WireGuard / нормализованные peer и recoverable-group policies / текущий PathBinding> — заменить текущий контекст.
    <timer or explicit reconciliation trigger> — fresh-наблюдать нужные peer/group evidence и определить требуемую group -> peer ownership map.
    @<current realization publication> — публиковать подтвержденную ownership map и generation либо отсутствие владельцев/problem.

Architectural decisions

1. `Пир и recoverable group не являются LogicalPathId`
   *Все альтернативные пиры одного `wg0` остаются внутренними членами одной реализации WireGuard. Recoverable group выводится из `(Profile, managed WireGuard Device membership)`, а ее payload bundle — из `Profile.destinations`. Ни group, ни выбор peer для нее не создают дополнительные Device slots, `LogicalPathId` или `PathBinding`. Отдельный user-facing group с дублирующим prefix list не вводится без нового требования.*

2. `Base/interface/group-ownership generations различаются`
   *Поколение базовой VPN-реализации D.001, поколение конкретного интерфейса C.004 и D.002 realization, включающая текущую group -> peer ownership map, являются разными фактами. Замена любого основания делает зависимое evidence устаревшим. Первая безопасная реализация может консервативно менять один Device-wide D.002 generation при смене любой группы; более узкая group generation допустима только при явной безопасной привязке зависимых availability subjects.*

3. `Peer health не является group/Profile availability`
   *Каждый настроенный пир имеет постоянный внутритуннельный `probe_target /32`, используемый как техническое evidence этого пира. `reply/no_reply` для него не доказывает доступность recoverable group или Profile. Optional group endpoint является отдельным semantic evidence текущего владельца группы; он обязан лежать внутри payload bundle группы и не совпадать ни с одним permanent peer `probe_target`.*

4. `Состояние ограничено текущими фактами`
   *Manager хранит только текущие normalized peer/group policies, ограниченный прогресс подтверждения, current group ownership, актуальные evidence/problem и generation. История попыток и долговечный журнал повторного выполнения не требуются.*

5. `Каждая группа может не иметь владельца`
   *После нового base/group context ни одна группа не обязана сохранять прежнего владельца без актуального подтверждения. Если для группы нет подтвержденного пригодного разрешенного кандидата либо фактическое ownership state неоднозначно, эта группа имеет no-confirmed-owner/problem; известный непригодный последний кандидат не сохраняется владельцем только ради continuity.*

6. `Preference policy group-local и повторяет ordinary/reserve semantics Profile`
   *Каждая группа имеет baseline order разрешенных peer memberships. Пригодный ordinary current owner sticky и не вытесняется одним восстановлением более предпочтительного ordinary peer. Reserve — свойство membership пира внутри конкретной группы, а не глобального peer; current reserve owner может быть вытеснен более предпочтительным пригодным ordinary candidate. Общая normalized ordered-membership machinery допустима только как type-safe reuse; Profile и recoverable group остаются разными semantic owners.*

7. `Peer failure и group failure имеют разные scopes`
   *Confirmed peer failure делает независимо recoverable все группы, которыми он владеет, даже если у группы нет endpoint. Confirmed group-endpoint failure при живом current peer делает recoverable только эту группу. Candidate сначала должен иметь fresh positive peer evidence; если у группы есть endpoint, после D.003-confirmed transfer этот endpoint проверяется через нового owner. `no_reply` отклоняет кандидата для этой группы; `local_error` остается unconfirmed/problem и не является отрицательным health evidence.*

8. `One-group case является частным случаем`
   *Одна группа, содержащая весь mutable payload-prefix set и разрешающая все managed peers без собственного endpoint, семантически совпадает с текущим one-selected-peer D.002 prototype. Отдельный legacy runtime mode для этого случая не нужен.*

9. `Generation публикуется только после применимых fresh postconditions`
   *Новая D.002 realization считается confirmed только после D.003 fresh exact `AllowedIPs` postcondition и, когда у группы настроен endpoint, после применимого positive group check через нового owner. Evidence предыдущего owner не остается current только потому, что `LogicalPathId`, `wg0` и ifindex не изменились.*

10. `Shared probe plane не сливает semantic evidence`
    *Peer probes и group endpoint probes используют общий C.008 physical ICMP contract и общий C.001 collision-free convergence scope вместе с A.007 только через distinct semantic owners и owner-scoped readiness. Stable group-probe owner совпадает с canonical group identity `(profile_id, device_id)`; current peer не входит в эту identity и проверяется D.002 sequencing через fresh D.003 ownership postcondition перед group attempt. Физически совпадающие lower objects могут переиспользоваться, но peer/group/Profile verdicts не объединяются.*

**Материализация:** `wireguard_peer_manager.py` принимает typed
`ManagedWireGuardGroupConfig` inputs A.002 и хранит current `group -> peer` ownership map,
а не один global selected peer. Для каждого reconciliation он использует один fresh
peer-health cache, поэтому один технический peer probe может подтвердить пригодность peer для
нескольких groups без слияния group semantics. Ordinary current owner остается sticky;
current reserve owner допускает failback к более предпочтительному fresh-confirmed ordinary
candidate. Confirmed peer failure приводит к независимому пересчету затронутых groups;
group без пригодного кандидата получает no-owner, не блокируя подтвержденный owner другой
group. Для endpoint-bearing group Manager выполняет bounded candidate sequence: fresh
technical peer `REPLY` -> один полный D.003 desired для всех groups -> fresh exact D.003
confirmation -> fresh group endpoint attempt. Endpoint `REPLY` подтверждает кандидата;
`NO_REPLY` отвергает только этот candidate для этой group в текущем reconciliation и
запускает следующий разрешенный technical candidate через новый полный D.003 postcondition;
`LOCAL_ERROR` завершает reconciliation как unconfirmed/problem и не становится negative
reachability evidence. Если endpoint-кандидаты исчерпаны, group получает no-owner и ее
payload prefixes удаляются следующим exact D.003 state. Любая смена ownership map возвращает
state machine к D.003, поэтому окончательный successful pass проверяет endpoint-bearing
groups уже относительно последнего exact ownership state. Rejected candidate set конечен
числом membership peers и не хранится между reconciliation. Device-wide D.002 generation
публикуется только после применимых final postconditions; group availability target входит в
generation context, поэтому изменение target инвалидирует прежнюю realization. Peer и group
executors используют принятые C.001 scoped-readiness/C.008 seams.

`wireguard_peer_runtime.py` материализует runtime-coordinator core: сохраняет один
`WireGuardPeerManager` на текущий managed WireGuard Device, принимает только согласованное
confirmed D.001 base generation и exact current path binding, сверяет D.002 typed owner union
с принятым full C.001 desired и перед каждой peer/group physical attempt заново получает
owner-scoped C.001 readiness. Group endpoint readiness наблюдается после D.003 convergence,
поэтому post-transfer attempt не наследует pre-transfer readiness snapshot. Исчезновение
current path удаляет retained Manager state; confirmed no-owner realization остается
отличимой от local/unconfirmed runtime problem.

Alpha runtime вызывает retained coordinator после подтвержденной full-union C.001
probe-routing preparation и до A.007 observation/priority: один initial trigger выполняется до
READY, periodic audit повторяет тот же ordered path, а protective-mode normal-release check
использует его же. Authoritative D.002 realizations передаются A.008 перед publication.
Confirmed no-owner остается валидным current state с non-null generation и не является local
runtime failure; D.002 problem или local reconciliation exception дают применимым A.007
subjects typed `unconfirmed` dependency, поэтому прежнее Profile evidence теряет current
force до A.004 priority convergence. Если generation меняется за тем же `wg0`, A.007 context
меняется до fresh remote attempt. D.003 split-group kernel acceptance закрыт EV-00190.

**Материализация:** current requirement trace для peer/group technical evidence
представлен выше прежде всего `VPNG-U003-R5.R1` и `VPNG-U003-R5.R11`. D.002 переиспользует
общий bounded probe mechanism для peer/group technical evidence, но не является владельцем
общей A.007 availability-attempt semantics. Эта общая semantics материализована A.007/C.008;
несовпадения перенесенной group-модели с текущим `VPNG-U003-R5*` перечислены как refactor
gaps выше.


## [D.003] WireGuardPeerOwnershipEnforcer

Direct Enforcer одного полного требуемого `AllowedIPs` state для текущей базовой реализации
управляемого WireGuard. Он не выбирает peer/group owners, не планирует проверки и не владеет
generation смысловой realization.

**Implements:**
- `VPNG-U003-R5` — [`partial`]
- `VPNG-U003-R5.R2` — [`partial`]
- `VPNG-U003-R5.R3` — [`full`]
- `VPNG-U003-R5.R4` — [`full`]
- `VPNG-U003-R5.R5` — [`full`]

**Evidence:** `EV-00050`, `EV-00100`, `EV-00190`, `EV-00300`

API

    @converge(desired) — заново наблюдать точные AllowedIPs текущих пиров, при необходимости применить полное требуемое состояние, затем повторить наблюдение и вернуть SUCCESS только при точном совпадении с требуемым состоянием.

Architectural decisions

1. `Применяется полное требуемое состояние`
   *Вызывающий компонент передает полный peer -> AllowedIPs projection для всех managed peers. Permanent peer-probe /32 сохраняются; mutable payload bundles могут одновременно принадлежать разным peers, причем каждый effective mutable prefix присутствует ровно у требуемого owner либо отсутствует у всех в no-owner state. Последовательные операции добавления/удаления отдельных групп не являются смысловым API.*

2. `Успех определяется свежим подтверждением`
   *Код завершения `wg set` не является подтверждением. Ошибка наблюдения, отсутствие пира, неоднозначное состояние или несовпадение после применения дают failure/unconfirmed.*

3. `Переключение group ownership не переписывает базовую конфигурацию`
   *Обычный перенос одной или нескольких групп не переписывает базовую конфигурацию D.001 и не требует перезапуска `wg0`. Полный перезапуск базовой реализации уничтожает изменяемое ownership state и требует нового цикла D.002.*

4. `В Enforcer нет скрытой политики выбора`
   *D.003 не знает baseline order, ordinary/reserve roles, group endpoints, hysteresis, смысл Profile или историю availability. Его задача ограничена достижением exact lower postcondition одного вызова.*

5. `Наблюдение не превращается в заявление об атомарности`
   *Архитектурная гарантия строится на fresh-confirmed exact postcondition, а не на предположении, что `wg set` является универсально неделимой транзакцией. Неопределенное/частично примененное состояние не является подтвержденной D.002 realization.*

**Материализация:** `wireguard_peer_ownership.py` принимает arbitrary complete
per-peer `allowed_ips` tuples, fresh-проверяет D.001-owned interface identity, не принимает
unexpected/incomplete peer set, применяет один полный `wg set` state и fresh-confirm exact
postcondition. Kernel acceptance EV-00190 подтверждает эту форму не только для transfer одного
bundle, но и для simultaneous exact split двух independent group bundles между разными peers
при сохранении permanent peer-probe /32 и неизменного ifindex общего `wg0`. Поэтому lower
D.003 contribution к `VPNG-U003-R5.R4` / `VPNG-U003-R5.R5` materialized [`full`], а к
`VPNG-U003-R5.R2` — [`partial`]: Enforcer materializes уже вычисленный полный
`peer -> AllowedIPs` state, но не определяет сам, какие дублирующиеся точные подсети образуют
набор альтернатив. Для selective release managed Device тот же exact Enforcer подтверждает
probe-only projection без dynamic payload ownership до D.001 stop; EV-00300 проверяет failure
gate и фактические AllowedIPs перед удалением. Exact removal/confirmation dynamic payload
ownership при сохранении permanent probe /32 остается нижней lifecycle-механикой; reserve
demand и итоговую готовность к release определяют верхние компоненты. Использование нижней
границы подтверждено EV-00300/EV-00310.

# Annex E. VPN-GATE-managed host state components

## [E.001] HostPublicationAdapter

Independent Adapter Device server publication в host-side owned scope. Один normalized
publication intent здесь materializes as a separate host mapping postcondition; managed-domain
local admission remains `Private network.NetworkPolicyAdapter` responsibility.

**Implements / supports:**
- `VPNG-U001-R1.R3.R6.R1` — [`full`]
- `VPNG-U001-R4.R4.R6.R3` — [`full`]
- `VPNG-U004-R4.R6` — [`full`]
- `VPNG-M001-R1.R1.R1` — [`full`]
- `VPNG-M001-R1.R1.R4` — [`full`]
- `VPNG-M001-R1.R1.R5` — [`full`]
- `VPNG-D001-R1.R1.R3` — [`full`]
- `VPNG-D001-R1.R1.R3.R3` — [`full`]
- `VPNG-D001-R1.R1.R7` — [`full`]

**Evidence:** `EV-00000`

API

    @observe(...) — fresh-observe exact owned host publication scope and conflicts.
    @apply(...) — converge complete desired mapping set and fresh-verify exact postcondition.
    @cleanup(...) — remove only owned mappings and fresh-confirm absence.

Architectural decisions

1. `Independent owner/API`
   *Host publication is not Profile routing and not Private-network nft state. Shared Device intent does not justify shared Adapter identity.*

2. `Two-postcondition publication`
   *Requested Device publication is READY only after managed local admission is exact and host mapping is exact. Addition orders local admission before host exposure; cleanup removes host exposure first.*

3. `Exact external claim`
   *Physical mapping identity includes protocol, host selector/port, current stack-local target and internal port. Conflicting targets for the same effective external claim fail rather than use rule order.*

4. `Local-destination ownership gate`
   *Linux DNAT first proves local destination ownership; broad interface/port matches do not capture unrelated transit.*

5. `No host-global forwarding ownership`
   *Adapter may observe host-forwarding prerequisite and report unready but does not enable it.*

Implementation

    design/NG3/code/python/rou/host_publication_adapter.py — semantic Adapter wrapper.
    design/NG3/code/python/rou/host_publication_policy.py — pure desired projection.
    design/NG3/code/python/rou/linux_host_publication.py — concrete Linux Driver for host nft/link/address/sysctl interaction.
    design/NG3/code/python/rou/alpha_runtime.py — current Release-1 runtime composition of host publication after managed local admission.


## [E.002] HostRoutingContribution

Direct lifecycle Machinery optional peaceful host-routing helper. Она устанавливает и удаляет
только complete identifiable contribution выбранного helper scope и не является host-routing
Manager/supervisor.

**Implements:**
- `VPNG-U001-R2` — [`full`]
- `VPNG-U001-R5.R1` — [`full`]
- `VPNG-U001-R5.R1.R1` — [`full`]

**Constrained by:**
- `VPNG-D001-R1.R1.R8`
- `VPNG-D001-R1.R1.R8.C1`
- `VPNG-D001-R1.R1.R8.C2`
- `VPNG-D001-R1.R1.R8.C3`
- `VPNG-D001-R1.R1.R8.R3`

API

    @converge(∅) — converge complete current peaceful helper contribution or fail.
    @cleanup(∅) — remove only still-identifiable owned contribution; tolerate foreign replacement rather than deleting it.

Architectural decisions

1. `Lifecycle scoped`
   *Contribution существует только по explicit helper configuration и обслуживается start/supported update/stop. Между lifecycle operations administrator changes не считаются helper drift; periodic repair отсутствует.*

2. `Scoped dispatch`
   *Release 1 поддерживает `:none`, `:local`, `:external`, `:any` и exact ingress selectors. Scope определяет, какие host routing decisions могут войти в helper table, но не меняет Profile destination semantics.*

3. `Per-selector main-first`
   *Каждый effective selector получает собственную preserve-main + helper-dispatch pair. Это сохраняет explicit administrator main routes внутри выбранного scope, не переупорядочивая unrelated RPDB policy вне scope.*

4. `Absolute no-recapture`
   *Traffic, уже пришедший из managed boundary, имеет higher-priority goto за helper range; failed ordinary lookup не может случайно вернуть его в helper capture.*

5. `Dedicated owned table`
   *Helper не переписывает host main. Его table содержит только derived remote Profile destinations и при необходимости effective Profile-SNAT identity routes.*

6. `No host forwarding authority`
   *External-ingress helper scope может требовать administrator-provided host IPv4 forwarding; helper только диагностирует prerequisite и не включает global sysctl.*

7. `Peaceful is not aggressive`
   *Authoritative aggressive routing и continuous repair принадлежат E.003/E.004; administrative containment принадлежит A.011/C.010. Существующая peaceful Machinery не получает эти semantics.*



## [E.003] AggressiveHostRoutingManager

Manager continuous ownership отдельно включенной authoritative host-routing области. Он
выбирает desired aggressive state из принятого intent/current boundary context, периодически
подтверждает effective postcondition и инициирует recovery или protective escalation.

**Implements / supports:**
- `VPNG-U001-R5.R2` — [`full`]
- `VPNG-U001-R5.R2.R2` — [`full`]
- `VPNG-U001-R5.R2.R3` — [`full`]
- `VPNG-U001-R5.R2.R3.R2` — [`full`]

**Constrained by:** `VPNG-U001-R5.R2.C1`

**Evidence:** `EV-00040`.

API

    @activate(...) — выполнить initial E.004 convergence и начать continuous ownership только после confirmed composite postcondition.
    @deactivate(∅) — прекратить continuous ownership и через E.004 подтвердить safe inactive state.
    @current_state(∅) — вернуть current confirmed / degraded / problem projection.

Architectural decisions

1. `Continuous semantic owner`
   *Manager, а не peaceful E.002 и не lower Driver, владеет обязанностью поддерживать aggressive guarantee между lifecycle operations.*

2. `Observe the guarantee`
   *Periodic audit подтверждает effective aggressive postcondition, а не пытается перечислить все виды foreign routing policy. Linux lower verification обязана учитывать факты, способные опровергнуть actual delivery.*

3. `Fresh reconciliation`
   *Каждый audit/recovery начинается с нового authoritative observation. Rtnetlink notifications допустимы как wakeup, но не заменяют finite-cadence resynchronization.*

4. `Fail-closed escalation`
   *Если E.004 не может восстановить/подтвердить delivery, local escape protection остается активной, а Manager устанавливает собственный source-scoped request в A.011. После подтвержденного recovery либо явного отключения aggressive mode E.003 снимает только свой request source. Failure подтвердить local/global containment остается explicit problem state.*

Implementation

    design/NG3/code/python/rou/aggressive_host_routing_manager.py — initial E.004 confirmation, finite-cadence continuous audit/recovery thread, current projection and source-scoped A.011 escalation/release composition.



## [E.004] AggressiveHostRoutingEnforcer

Bounded Enforcer одного composite aggressive postcondition. Он не выбирает continuous policy
и не является отдельным Manager.

**Implements / supports:**
- `VPNG-U001-R5.R2` — [`full`]
- `VPNG-U001-R5.R2.R1` — [`full`]
- `VPNG-U001-R5.R2.R3` — [`full`]
- `VPNG-U001-R5.R2.R3.R1` — [`full`]

**Constrained by:** `VPNG-U001-R5.R2.C1`

**Evidence:** `EV-00040`.

API

    converge(active_desired) — fresh-observe, установить escape protection до routing capture, converge routing, затем fresh-verify complete composite postcondition.
    converge(inactive_desired) — снять и fresh-verify routing capture до release escape protection, затем подтвердить inactive postcondition.

Architectural decisions

1. `Composite postcondition`
   *Active success требует одновременно exact current managed-boundary generation, подтвержденную effective delivery managed scope и невозможность non-managed escape.*

2. `Escape protection is state, not component`
   *Aggressive escape-protection state independently observable/owned, но не имеет самостоятельного product client или lifecycle. Поэтому это lower Artifact внутри одного Enforcer contract, а не отдельный component boundary.*

3. `Fail-closed ordering`
   *Activation materializes/verifies escape protection before enabling routing capture. Deactivation removes/verifies routing capture before releasing escape protection. Partial transition может deny traffic, но не должен открыть ordinary-path leak.*

4. `Effective verification`
   *Отрицательный результат, сведенный в `EV-00040`, не позволяет считать точность только принадлежащих VPN-GATE table/rule objects доказательством фактической маршрутизационной гарантии. Linux-реализация может проверять RPDB/effective lookup или эквивалентные факты, но их классификация остается подробностью нижнего уровня реализации.*

5. `Bounded ownership`
   *Enforcer завершает каждый вызов success/failure после fresh verification и не содержит hidden continuous retry; следующий recovery attempt принадлежит E.003.*

6. `Full-tunnel non-recapture`
   *При управляемой области `0.0.0.0/0` защита от выхода через обычный путь не трактует весь трафик вне managed boundary как утечку. Проверка полного туннеля, сведенная в `EV-00040`, подтверждает необходимость сохранять локальную доставку host и трафик, уже пришедший через точную managed boundary в обычную сеть, одновременно запрещая управляемый исходящий трафик через посторонний egress.*

Implementation

    design/NG3/code/python/rou/aggressive_host_routing_enforcer.py — bounded E.004 activation/deactivation ordering and composite result.
    design/NG3/code/python/rou/linux_aggressive_escape_guard.py — independently owned nft escape-protection state with full-tunnel exemptions.
    design/NG3/code/python/rou/linux_aggressive_routing_authority.py — fresh RPDB authority verification that rejects any non-owned rule able to execute before aggressive dispatch.


# Annex F. Ambient host and external world components

Все residents этого Space являются external systems/capability providers
(`OrdinaryHostNetwork`, `systemd`, `ExternalConfigurationSource`), а не компонентами
VPN-GATE. Отдельные VPN-GATE component specs в Annex F не требуются.


# Annex G. Operator components

`OperatorClient` является external actor, а не компонентом VPN-GATE. Его interaction
contracts описаны в Space `Operator`; отдельный VPN-GATE component spec не требуется.
