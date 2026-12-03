# NG3 — промежуточный разбор архитектуры реализованного Device Manager

**Статус:** исторический промежуточный материал завершенного переноса; ненормативный, не является текущей архитектурой или планом будущей работы.  
**Дата:** 2026-12-03.  
**Итог:** использован при переносе Device Manager; сам перенос завершен и опубликован snapshot-коммитом `34418ea15dcd03c98092dc8fd567c8cf59e790ec`.  
**Сравниваемые состояния:**
- реализованный Device Manager: `ng3-device-manager-main-integration-20261128@8bc85a5e0abdc457512e15b08b205a0ed7f0c6e4`;
- текущая рабочая ветка требований/архитектуры: `ng3-dm-refactor-20261202@37c0880086d19b4d85bb3c0fe22fedb680bbcd4b`.

## Зачем

Зафиксировать полезные архитектурные результаты реализации Device Manager отдельно от исторической декомпозиции требований и от устаревшей WireGuard group-модели, чтобы последующая пересборка архитектуры не свелась ни к механическому копированию реализованной ветки, ни к потере проверенных границ ответственности.

## Общая картина

`architecture-ng.md` реализованной DM-ветки содержит 3503 строки против 2787 в рабочей версии. В нем появились новые компоненты `A.012`, `A.013`, `D.001`–`D.003`, а также сквозные изменения ряда существовавших component specs. Следовательно, Device Manager был встроен как архитектурная подсистема и изменил lifecycle/configuration/status/payload взаимодействия, а не добавлен отдельным изолированным модулем.

Различия полезно разделять на три слоя:

1. собственно Device Manager: `A.012 ManagedDeviceManager`, `A.013 ManagedDeviceDemandCalculator`, `D.001 ManagedVPNAdapter`;
2. WireGuard-specific реализация поверх DM: `D.002 WireGuardPeerManager`, `D.003 WireGuardPeerOwnershipEnforcer` и связанный `AllowedIPs` ownership;
3. сквозные изменения существующей архитектуры: product lifecycle, configuration normalization, payload state, availability currentness, status и граница `VPN external ends`.

## 1. Managed lifecycle как отдельная ownership boundary

В рабочей архитектуре VPN runtime в основном остается внешней средой: `PayloadTrafficManager` работает с уже появившимися путями, а `ProductLifecycleControl` оркестрирует общий lifecycle продукта.

В реализованной DM-ветке появляется `A.012 ManagedDeviceManager`, который владеет lifecycle только явно переданных VPN-GATE Devices. Он принимает вычисленную потребность присутствия, подтвержденное фактическое состояние и reclaim policy, а затем через `D.001` приводит базовую VPN-реализацию к требуемому состоянию.

`A.001 ProductLifecycleControl` при этом остается процедурным координатором общего product lifecycle и не становится вторым владельцем состояния managed Devices. При shutdown он требует от `A.012` подтвержденного отсутствия managed Devices до разрушения зависимой сетевой среды.

**Промежуточная оценка:** граница выглядит архитектурно правильной и пригодной для сохранения при новой декомпозиции требований.

## 2. Расчет потребности отделен от lifecycle actuation

`A.013 ManagedDeviceDemandCalculator` — чистый Calculator. Его предмет:
- `warm_paths`;
- ordinary/reserve membership;
- свежая фактическая presence-проекция;
- вычисление per-Profile target/presence/deficit;
- deterministic ordinary/reserve managed-Device demand.

Он не запускает VPN, не наблюдает Linux самостоятельно и не владеет lifecycle.

Это разделяет:
- configured capacity;
- фактически присутствующие пути;
- deficit;
- решение о необходимости managed Device;
- фактическое lifecycle действие.

**Промежуточная оценка:** разделение полезно сохранить. Конкретную старую трассировку `R3.R7.*` необходимо заменить новым requirement tree.

## 3. VPN external ends получил managed ownership mode

В рабочей архитектуре `VPN external ends` в основном описывает administrator-provisioned VPN channels.

В DM-ветке этот Space содержит два разных режима:
- внешне подготовленный VPN;
- VPN-реализация, управление которой явно передано VPN-GATE.

Для второго режима появляется `D.001 ManagedVPNAdapter`.

Его существенные контракты:
- `converge_present` / `converge_absent`;
- desired generation отдельно от confirmed actual generation;
- read-only `confirm_present`;
- exact generation/identity-bound retirement;
- отсутствие автоматического «усыновления» внешнего VPN;
- success только после fresh confirmation фактического результата;
- VPN-specific реализация остается ниже общей DM boundary.

**Промежуточная оценка:** D.001 как общая нижняя граница managed VPN выглядит пригодной для сохранения.

## 4. ConfigurationAdapter: полезные и исторические изменения

В DM-ветке `A.002 ConfigurationAdapter` получил:
- явное намерение управления через `managed_vpn`;
- вывод expected interface из managed VPN configuration вместо второго пользовательского источника истины;
- secret references вместо хранения значения секрета;
- `warm_paths`;
- `managed_reclaim`;
- WireGuard-specific group normalization.

Из этого первые четыре группы решений в целом согласуются с текущим направлением.

WireGuard-specific часть — `Profile-derived recoverable group`, `device_membership.<device>.peer_order`, group-local peer `reserve` — относится к реализованной исторической WG-модели и не должна автоматически переноситься как нормативная архитектура после более поздних решений по `peer_balancing` и точным совпадениям `allowed_ips`.

## 5. Currentness и поколения реализации

DM-ветка усиливает важное различие:
- `PathBinding` идентифицирует текущий логический VPN-путь и endpoint generation;
- базовая managed VPN realization имеет собственное подтвержденное поколение;
- VPN-specific mutable realization может иметь дополнительное поколение.

Поэтому зависимые payload/availability facts нельзя считать current только потому, что `LogicalPathId`, имя интерфейса и ifindex не изменились.

`A.004` и `A.007` используют generation context для инвалидации зависимого evidence.

**Промежуточная оценка:** общий принцип generation-scoped currentness полезен. Конкретная зависимость от исторической `WireGuardPeerRealization` должна быть пересобрана вместе с новой WG-моделью.

## 6. Reclaim отделен от structural demand

Реализованная ветка не сводит отсутствие demand к немедленному shutdown. `A.012` отдельно обрабатывает:
- structural demand;
- reclaim policy;
- confirmed current use;
- coverage floors;
- exact pre-retirement revalidation;
- dependency drain;
- bounded fresh reconvergence после изменения lower state.

Это соответствует полезному принципу: **необходимость присутствия и разрешение освободить уже присутствующий Device — разные решения**.

При этом реализованная ветка содержит тяжелую конкретную selection/set-cover механику `careful/strict`, выросшую из F1 implementation work.

**Промежуточная оценка:** границы ответственности следует сохранить; конкретную selection-механику нельзя автоматически канонизировать только потому, что она реализована.

## 7. WireGuard-specific слой

`D.002 WireGuardPeerManager` реализован вокруг recoverable groups:
- group identity = `(Profile, managed WireGuard Device)`;
- group payload bundle = `Profile.destinations`;
- peer policy может задаваться `peer_order`;
- разные groups могут иметь разных peer owners.

Эта semantic model расходится с более поздними принятыми решениями:
- пользователь не описывает группы;
- Profile не должен администрировать peer-level детали;
- балансируемая единица выводится из точного совпадения подсети в `allowed_ips` нескольких пиров;
- разные точные подсети одного WireGuard Device выбирают пир независимо.

Поэтому `D.002` как semantic architecture требует пересборки.

`D.003 WireGuardPeerOwnershipEnforcer` значительно чище: он не выбирает владельца и не знает Profile/group preference policy; принимает полный требуемый `peer -> AllowedIPs` state, применяет его и fresh-confirm exact postcondition.

**Промежуточная оценка:** D.003 полезно рассматривать как повторно используемый lower mechanism; D.002 — пересобрать по новой peer-balancing semantics.

## 8. Устойчивое ядро для дальнейшей архитектуры

Предварительно наиболее устойчивой выглядит цепочка:

```text
A.013  считает необходимость присутствия
  -> A.012  принимает lifecycle/reclaim решение для managed Device
      -> D.001  реализует конкретный VPN instance
          -> C.004  свежо подтверждает фактически появившийся VPN-путь
```

VPN-specific возможности должны располагаться ниже или рядом с D.001, но не менять общую пользовательскую модель Device/Profile и не создавать второй источник описания удаленных сетей.

## 9. Что нельзя переносить механически

Не следует автоматически переносить из реализованной DM-ветки:
- старые requirement IDs и статусы closure;
- Profile-derived WireGuard group semantics;
- `peer_order` как пользовательскую peer-level policy Profile;
- group-local peer `reserve`, если это противоречит более позднему принятому решению;
- конкретную reclaim selection механику как продуктовую семантику без сверки с текущими требованиями;
- любые implementation-specific поколения/контексты как user-facing сущности.

Реализация является evidence принятого поведения и проверенных technical boundaries, но не имеет права отменять более позднее принятое требование или становиться самостоятельным источником новой продуктовой семантики.
