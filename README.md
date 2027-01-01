# proteus

[![doi](https://zenodo.org/badge/DOI/10.5281/zenodo.25855220.svg)](https://doi.org/10.5281/zenodo.25855220)

[![ci](https://github.com/esnond/proteus/actions/workflows/ci.yml/badge.svg)](https://github.com/esnond/proteus/actions/workflows/ci.yml)
![язык](https://img.shields.io/badge/язык-c99-blue)
![лицензия](https://img.shields.io/badge/лицензия-isc-green)

**детерминированное headless расписание tcp портов, метку которого задаёт
сокращённый readout модели коннектома *C. elegans*. научная работа и каталог
опровержений. замкнутый контур не заявляется.**

english version: [README_EN.md](README_EN.md)

![порт расписания под управлением коннектома](docs/demo.svg)

## аннотация

proteus это детерминированный headless планировщик tcp портов. тик задают
рефлекс скорости тела и детектор, а метку в режиме bio задаёт написанный
вручную readout из шести скаляров модели коннектома червя (279 нейронов,
graded potentials, модуляция серотонином, октопамином и дофамином).
движок petri написан с нуля и вендорится в `src/petri/`. весь измерительный
путь headless: сокетов он не открывает, живой путь от журнала расходится, и
это заявлено явно. четыре из шести членов readout не являются независимыми
нейронными наблюдаемыми. полный текст исследования с методами, статистикой и
перечнем отозванных утверждений: [paper/FINAL.md](paper/FINAL.md).

научный результат отрицательный и в этом ценность: все защитные свойства
опровергнуты измерениями, каждое число трассируется до команды.

## ключевые измерения

| величина | значение | n | примечание |
|---|---|---|---|
| частота ходов в тишине | mean 97.5 за 600 s, t-CI [79.7, 115.3] | 10 сидов | полоса [100, 300] промахнута, записано |
| ложные тревоги детектора | 8 за 6000 s | 10 x 600 s | интервал не заявляется: события не независимы |
| детекция вспышки | 8/10 отозвано; 3/10 относится к t0 = 1000 ms до стимула | 10 журналов | firmware det_fired 0/10 после 2010 ms; raw 2/10 |
| порог детектора | 50.0 | заморожен | shipped grid: 45:12, 50:8 |
| обучаемость L, пассивный атакующий | cycle 88/100 при L=65, bio 0/100, random 0/100 | 100 партий | длины партий 44..155, sentinel 500 для 212/300 |
| маргинальная энтропия H, n=20 | bio 4.014 [3.885, 4.136] против random 5.468 [5.402, 5.539] | 20 журналов | H конфаундирована алфавитом, диагностика |
| held out accuracy, n=20 | bio 0.0712 [0.0540, 0.0901] против random 0.0100 [0.0047, 0.0158] | 20 журналов | uniform 0.0156; exploratory, smoothing confound |
| order 1 log-loss, n=20 | bio 5.851 против random 6.025, paired [-0.221, -0.129] | 20 журналов | effect 0.174 bits; order 0 5.058 против 6.364 |
| восстановление seed | 3 наблюдённых порта, under one second, 200001 candidates | 1 сид с знанием кода | четыре структурных теста 0/20; blind seed recovery не реализована |
| no-op ходы | 15.1% из 10048 | 100 журналов | ход без смены порта |

каждое число пересчитывается `tools/paper_stats.py`, вывод в
`results/paper_stats.txt`. массовые журналы (1.3 GB) вынесены из git в
zenodo архив, см. [results/BULK_DATA.md](results/BULK_DATA.md).

## схемы и графики

| рисунок | что показывает |
|---|---|
| ![архитектура](docs/figures/architecture.svg) | поток данных: события → движок → журнал → мотор → сеть |
| ![энтропия](docs/figures/entropy.svg) | H_mm меток порта по режимам, диагностика, не доказательство |
| ![точность](docs/figures/accuracy.svg) | held out accuracy против равномерного уровня 0.0156 |
| ![детекция](docs/figures/detection.svg) | срабатывание детектора до стимула, основание отзыва 8/10 |
| ![частота ходов](docs/figures/moves.svg) | CI частоты ходов против зарегистрированной полосы |

## опровержения, которые держит проект

- биология не случайнее ГПСЧ: при алфавите 64 символа потолок 6 бит на
  ход, а метрика L насыщается для почти равномерных источников;
- random-армия сломана на уровне политики seed: xorshift64* зная код
  восстанавливается по 3 портам за under one second в диапазоне 200001
  кандидатов, `tools/seed_recovery_attack.py`;
- bio readout ранга 1: среднее шести скаляров, даёт 16 различимых портов
  из 64; readout есть достаточное узкое место, вклад коннектома не проверен;
- детектор не устанавливает вспышку: 8/10 отозвано, 3/10 относится к
  t0 = 1000 ms до стимула; firmware det_fired 0/10 после 2010 ms;
- тайминг режимонезависим: момент хода задаёт рефлекс скорости тела и
  фильтр avb, режим выбирает только метку.

четыре ещё выигрываемых утверждения и эксперименты к ним:
[docs/PLAN_V11.md](docs/PLAN_V11.md).

## сборка и запуск

```bash
make                       # cc -std=c99 -pedantic -Wall -Wextra -Werror -O2
make test                  # unit + детерминизм реплея

# headless партия, журнал в файл
./proteusd -s 1 -d 60 -e tests/fixtures/burst.csv -o /tmp/party.csv

# режим назначения: cycle (счётчик) | bio (коннектом) | random
./proteusd -s 1 -d 60 -e tests/fixtures/burst.csv --dest-mode bio

# живой слушатель с ipc управляющим сокетом
./proteusd -s 1 -d 600 --listen --socket /tmp/p.sock -o /tmp/party.csv
./proteusctl status --socket /tmp/p.sock
```

## архитектура

| компонент | роль |
|---|---|
| `src/petri/` | вендоренный движок коннектома v1.2: 279 нейронов, graded potentials, stsp, модуляторы, физика тела |
| bridge | владение движком, мембранный шум, инъекция модуляторов, readout состояния |
| detector | согласованный фильтр по avb, окно 1 s, замороженный порог |
| reflex | определение реверса движком: скорость < 0.02 mm/s 500 ms |
| motor | окно портов 40000..40063, неблокирующий слушатель |
| sensor | неблокирующий accept, классификация payload, ban список |
| nft | netlink (libmnl) вручную, таблица `proteus`, множество `banned` |
| seccomp | bpf фильтр на 31 syscall из статического strace |
| ipc | SOCK_SEQPACKET, SO_PEERCRED, групповая авторизация |
| journal | csv из 11 колонок, версионируемый, строка на 10 ms модельного времени |

## воспроизводимость

каждый прогон фиксирует sha256 бинарника, коммит, компилятор, флаги,
диапазон сидов и хэш файла событий. реплей бит в бит:

```bash
./proteusd -s 42 -d 600 -e tests/fixtures/burst.csv -o a.csv
./proteusd -s 42 -d 600 -e tests/fixtures/burst.csv -o b.csv
cmp a.csv b.csv && echo "bitwise identical"
```

манифест релиза: `results/manifest.txt` (коммит, компилятор, флаги,
sha256 всех артефактов). честные границы: реплей верифицирован на одной
связке компилятор и libm; кроссплатформенная побитовая идентичность не
заявляется до замены libm собственным слоем.

## документы

| файл | содержимое |
|---|---|
| [paper/FINAL.md](paper/FINAL.md) | полный текст научной работы, revision 5, draft |
| [paper/FINAL_RU.md](paper/FINAL_RU.md) | полный русский вариант работы |
| [docs/RESEARCH_V3.md](docs/RESEARCH_V3.md) | ресёрч v3: 19 источников по расписаниям и поведению |
| [docs/HISTORY.md](docs/HISTORY.md) | история проекта в коммитах |
| [docs/theory.md](docs/theory.md) | метрика L, зарегистрированные гипотезы г1..г7 |
| [docs/hypotheses.md](docs/hypotheses.md) | h1..h15 с критериями успеха и опровержения |
| [docs/hypotheses_results.md](docs/hypotheses_results.md) | вердикты, включая провалы |
| [docs/RESEARCH_V2.md](docs/RESEARCH_V2.md) | ресёрч: атака восстановления, отзывы, правки |
| [docs/PLAN_V11.md](docs/PLAN_V11.md) | программа v1.1: четыре доказуемых утверждения |
| [docs/BENCH_PENDING.md](docs/BENCH_PENDING.md) | привилегированный бенч: процедура и критерии |
| [docs/STATE.md](docs/STATE.md) | провenance релиза и известные пробелы |
| [docs/HISTORY.md](docs/HISTORY.md) | история проекта в коммитах: прототип, гипотезы, закрытие |

## использование ИИ

заявление по практике icmje/elsevier: инструменты на базе больших
языковых моделей использовались как вспомогательные для редактирования
текста документации, генерации вспомогательных скриптов и визуализации.
весь научный замысел, код движка petri, все измерения, интерпретации и
решения выполнены автором. ИИ не является автором, ответственность за
содержание несёт человек. детали: [paper/AI_ASSISTANCE.md](paper/AI_ASSISTANCE.md).

## статус и цитирование

закрыт на v1.0.3 (2026-10-30), репозиторий заморожен; научная работа доведена до revision 5 и помечена draft. итоговый отчёт:
[docs/CLOSE.md](docs/CLOSE.md). лицензия ISC, `LICENSE`. цитируйте
репозиторий (doi 10.5281/zenodo.25855220 (prerelease), метаданные в `CITATION.cff` и
`.zenodo.json`) и первичные источники движка: Yemini et al. 2013,
pierce-shimomura et al. 1999, Kato et al. 2015, Tsodyks and Markram 1997,
проводка: Varshney et al. 2011.

## note on history

this repository carries a single commit, "proteus prerelease". the
development history was collapsed before the public prerelease: internal
working notes and personal paths were removed from the tree, and the
project is presented as one current state instead of a development log.
commit hashes that appear in the documents refer to the pre-collapse
history and are not resolvable in a fresh clone. the collapse did not
change the tree itself.
