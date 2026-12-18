# Riory-Fox-work-and-study-plan

*** plan for myself what to do ***

Окей, весм привет, это мой личный тир лист задач для реализаций что бы быть сконцентрированным на задачах, а не ходить из задачи в задачу, осознавая что дальше еще больше задач. 

Основне задачи:
1. Освоить mikrotik по основному терминальному управлению - для работы и сетевых настроек у себя в лабе (routerOS обновил, уже не плохо)
2. Изучить сетевую основную теорию на отлично что бы от зубов отлетало
3. Довести до v1 backuper - заново пройтись по написанию .sh скриптов
4. Заново с 0 пройти весь python потому что я не верно изучал язык + надо восстановить навыки после срочки
5. Применить python в pipe open-webui для Azure Fox проекта как размику для быстрого потсроения архитектур небольших приложений - другого смысла на 4GB VRAM нет 
6. Восстановить навыки работы с C/C++ - важно длоя нормальной работы
7. Восстановить навки работы с ASM MASM32 - хотя бы чтение
8. Воcстановить базовые навыки реверс инжинеринга
9. Восстановить навыки сканирования network
10. Восстановить навыки поиска информации в информации с особой эффективность (рег выражения там или как он оназывалось когда +"слово" | && и т.п.)
11. Вернуться к изучению работы базовых протоколов сетей на архиктектуном уровне 
12. Вернуть навык и память про esp-32, esp-32 3c и прочие модели в том числе и распиновки и особенности архитектуры микроконтроллеров вроде совместимости и что-то там еще было с программаторами но я не помню...
13. Написание proxy кастомного протокола на C++
14. Понять что я восстановил свои старые навыки и решить куда я хочу дальше двигаться :/

TODO: вычеркивать или помечать что уже выполнено

Выполненые второстепенные задачи:
-Вернуться к полностью ручной работе с nixos конфигурацие потому что ИИ это не круто во времена сплитнета
-Организовать врменное хранилище данных, возвращать схему 3-2-1
-Проверить рабоу mirror Cr01MS-32 - подозрения что диск помер.

Ближайшие задачи не по восстановлению навыков:

-Написать и залить проверочные скетчи на LXB723ZG-P1 

-Завершить заочное обучение

-Закупить железо и собрать его для ИИ центра, хранилища данных и сетевого анализатора с MITM функцией и кучей 

-Наконец закрыть гештальт и использовать хоть где-то docker (хотя я на nixos, но гештальт есть гештальт)

Выполнено:

-27.09.2026 Поработать с мастером от поставщика интернет услуг для гигабитной связности - итог: 800Mbps трафик Wan, всем стало хвататьь интернета. 

-27.09.2026 Встретиться с товарищем и обсудить архитектурное взаимодействие и распределение ролей; согласовать стандарты железа и причины выбора - итог: согласовали дальнейшее взаимодействие, подцепил для себя практические идеи, увидел реализацию удаленного доступа по Yggdrasil, пришли к выводу: за мной GPU в первую очередь, за товарищем DISKS, административное взаимодействие продолжаем

-02.10.2026 Предлдожить хотя бы начальное решение для LXB723ZG-P1 и АЦП - итог: привели до конца идею, я ее осмыслил, получил преобразрватель аналогово сигнала в цифровой, спаял ножки, надо теперь интегрировать к плате и следовать дальнейшим этапам

-03.10.2026 Выписал себе некоторые команды по ssh и git для того что бы не забыть, довел до конца настройку GF01WS-16 -git push-> Cr0MS-32 (Gitea) -> Mirors (Github & Code berg)

-10.10.2026 Обновил микрот, закрыл smb, подключил флэшку для бэкапов на нее, обнаружил поломку winbox на GF01WS-16, позднее займусь, причина - старый хэш пути; добавил правило nix.settings и nix.gcc что бы диски чистились автоматически от старых /nix/store данных и поколений; рассмотрел biscuit pro и аналоги, вновьб вспомнил про прошивку bruce и добавил в мониторинг доступности сайта в grafana

-15.10.2026 Добавил и настроил yggdrsil, записал только сейчас

-18.10.2026 Поднастроил knSP01 для блокировки подключения по  ssh, http, telnet не от управляющего узла сети и применения люых обращений тех же задач по ipv6 из любой подсети и т.д.

-??.10.2026 Поработал над backuper и смог выявлять диски с метками

-30.10.2026 побывал в ЦОДе, нереальный опыт

-31.10.2026 Разгреб зависмимости кэша FBl-2core

## 18.12.2026 — MAGOS: self-extending modular hardware platform (research idea)

- A common discovery and onboarding protocol lets new devices announce their identity, version and management endpoint; authenticated encrypted communication retrieves a signed, machine-readable descriptor, README, API schema, capabilities, permissions and test vectors.
- An integration agent selects native support, a host-side adapter, an authorized module firmware update, a host extension, or custom firmware for explicitly supported programmable hardware. Legacy compatibility is preserved where feasible.
- Generated adapters and firmware are staged, reproducibly built, tested in a sandbox or on a bench, versioned and deployed only through a trusted authorization policy with health checks and recovery/rollback. Device-supplied descriptions and code are untrusted inputs; private keys remain local.
- Independent safety controls remain outside AI authority; safety-critical controllers and medical devices are excluded from autonomous modification. Initial experiments use isolated, non-worn, non-critical electronic modules.
- Candidate building blocks: Linux/NixOS, ESP32, versioned manifests, authenticated management channels, systemd services and firmware recovery. The platform may later support modular robotics and wearable systems.

Status: concept / research backlog. First milestone to be selected; existing roadmap priorities unchanged. No implementation or tests claimed.


### 18.12.2026 — MAGOS — first milestone: Cyberdeck

First target selected: a portable modular computer (cyberdeck) as the initial MAGOS host and development/test platform. Proposed scope: a Linux host, independent programmable peripheral modules, authenticated discovery, machine-readable descriptors, adapter generation and controlled firmware updates with recovery. Start with non-critical bench peripherals; exact hardware, form factor, budget, schedule and MVP acceptance criteria remain open. No implementation or tests claimed; existing project-wide priorities unchanged.


### 18.12.2026 — MAGOS Cyberdeck — dual-node architecture candidate

Candidate architecture: a standalone touchscreen computer with detachable controls and two independent computing nodes. The primary Linux node hosts the UI, ordinary applications, module registry, telemetry and essential services; a separate AI worker has its own CPU, RAM, storage and optional accelerator. Support local inference and optional external AI services. The primary node must remain functional if the worker is overloaded, out of memory, offline, restarting or deliberately powered down. Proposed internal Ethernet and authenticated asynchronous API with bounded queues, deadlines and health checks; external AI access is optional and subject to data policy. Prefer independent protected power branches and cooling capacity; shared battery, cooling and interconnect remain potential common-mode failures. This is resource/failure isolation, not full system redundancy. Candidate acceptance tests: saturate worker resources, stop/restart/disconnect it, verify primary UI and essential services remain responsive; no automatic fallback to unrestricted local inference on the primary node. Hardware, interface details, performance targets, budget and schedule remain open. No implementation or tests yet; overall priorities unchanged.


### 18.12.2026 — MAGOS Cyberdeck — replaceable controller cartridges (architecture candidate)

Proposed modular I/O backplane exposes supported USB and low-level peripheral buses through protected interfaces, with replaceable socketed MCU daughterboards (e.g. ESP32-class development boards on a prototype carrier). Each slot is a field-replaceable unit (FRU): fixed keyed connector/pinout, known voltage and power limits, independently controlled protected power and disconnectable data paths. Raw GPIO does not provide generic discovery or safe hot-plug; use presence detection, trusted hardware identity/descriptor, electrical compatibility checks and explicit slot power sequencing. An independent I/O supervisor, not AI-generated firmware, owns reset, recovery/programming access, watchdogs, fault isolation and authorization. Primary display/input and essential host services remain independent of the AI node and experimental MCU slots. AI may prepare versioned firmware for authorized non-critical peripherals; staged builds and bench tests, trusted recovery image, controlled deployment and rollback/reflash before hardware replacement. Store slot role and firmware/config centrally, provision compatible replacement boards with fresh device identity, validate before enabling outputs. A software crash or electrical fault should be contained to its slot; this is a design target, not a tested guarantee. Replacement is initially a powered-off slot service operation, not arbitrary hot-swap. Proposed acceptance tests: failed firmware, MCU reset/absence, stuck bus, current-limit fault, compatible replacement and recovery while other modules and Core remain operational. Connector, MCU families, supervisor, buses, protection and recovery design remain open. No implementation or tests yet; overall priorities unchanged.
