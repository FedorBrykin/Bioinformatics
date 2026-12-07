# Домашнее задание № 5: Сравнение ESMFold и OpenFold

Для одной последовательности длиной 100 аминокислот построены две модели. Веб-сервер CLICK совместил 95 из 100 остатков. На изображении видно, что длинная спираль в центре у обеих моделей проходит почти одинаково. Небольшие различия заметнее на изгибах и концах цепи.

![Две модели в PyMOL. ESMFold показан лососевым цветом, OpenFold — бирюзовым](pymol/pymol_interface.png)

## Исходная последовательность

```text
MGLQPLEFSDCYLDSPWFRERIRAHEAELERTNKFIKELIKDGKNLIAATKSLSVAQRKFAHSLRDFKFEFIGDAVTDDERCIDASLREFSNFLKNLEEQ
```

В обоих файлах PDB все 100 аминокислот идут в том же порядке, что и в исходной последовательности. [Последовательность в формате FASTA](sequence.fasta) · [Структура ESMFold](predictions/esmfold/esmfold.pdb) · [Структура OpenFold](predictions/openfold/openfold.pdb)

## Как получены две модели

Оба расчёта выполнены на Tesla T4, в среде также использовались Python 3.13.16, PyTorch 2.14.1+cu130 и CUDA 13.0.

| Настройка | ESMFold | OpenFold |
|---|---|---|
| Модель | Версия 1, файл весов `esmfold.model` | Веса OpenFold, режим для одной цепи (`monomer`) |
| Вход | Одна копия последовательности (`copies = 1`) | Та же цепь и выравнивание похожих последовательностей |
| Уточнение структуры | 3 цикла (`num_recycles = 3`), размер блока 128 | 3 цикла (`max_recycling_iters = 3`), досрочная остановка отключена |
| Результат | Структура, которую выдала модель | Из моделей без оценки pTM блокнот выбрал ту, у которой выше средний pLDDT. Дополнительная обработка координат отключена (`relax_prediction = False`) |
| Выполненный блокнот | [ESMFold.ipynb](notebooks/ESMFold.ipynb) | [OpenFold.ipynb](notebooks/OpenFold.ipynb) |

В OpenFold поиск дал 756 последовательностей в smallBFD, 83 в MGnify и 1153 в UniRef90. После удаления повторов блокнот сообщил о 1299 последовательностях.

Показатель **pLDDT** отражает, насколько уверенно модель предсказывает положение отдельного участка белка.
| Модель | Средний pLDDT | От минимума до максимума |
|---|---:|---:|
| ESMFold | 83,94 | 60,41–94,95 |
| OpenFold | 92,12 | 64,80–98,48 |

У ESMFold оценка опустилась ниже 70 в шести позициях — у первой аминокислоты и на участке 71–75. Для всей структуры ESMFold также выдал оценку pTM = 0,579.

Карта PAE показывает, какую ошибку модель ожидает в положении одной аминокислоты относительно другой. [Графики ESMFold](predictions/esmfold/ptm0.579_r3_default.png) · [Карта PAE ESMFold](predictions/esmfold/ptm0.579_r3_default.pae.txt) · [Данные PAE OpenFold](predictions/openfold/predicted_aligned_error.json)

## Исправления в Colab

**ESMFold.** Для работы этому блокноту нужны некоторые компоненты OpenFold. При обычной установке не загружалось CUDA-расширение `attn_core_inplace_cuda`.

1. Отключил исходную команду установки OpenFold, установил `dm-tree` и добавил в путь поиска Python исходный код `sokrypton/openfold` версии `5b3e9b8`.
2. В файлах `attention_core.py`, `primitives.py` и `structure_module.py` добавил проверку доступности расширения.

В **OpenFold** возникли проблемы со скачиванием файла, сборкой программы и версиями пакетов.

1. Команда `wget` вернула ошибку 8 при загрузке файла `stereo_chemical_props.txt`. Я взял этот файл из пакета `colabfold==1.6.1` и скопировал его в папку ресурсов OpenFold.
2. Для сборки `aqlaboratory/openfold` версии  заменил в `setup.py` стандарт C++17 на C++20.
3. Часть пакетов установилась для Python 3.14, а блокнот работал на Python 3.13 - установил недостающие зависимости через Python блокнота.

## Совпадения

На веб-сервер переданы исходные PDB ESMFold и OpenFold. В таблице пар указана цепь A обеих моделей, представитель каждого остатка — атом Cα.

| Показатель CLICK | Результат |
|---|---:|
| Атомов Cα в каждой модели | 100 |
| Доля совмещённых остатков (Structure Overlap) | 95 % |
| Число пар (Match Size) | 95 |
| Отклонение координат в этих парах (RMSD) | 1,30 Å |
| Fragment Score | 1,00 |
| Topology Score | 1,00 |
| Пар с одинаковым типом аминокислоты (Identical Residues) | 89 |
| Таких же пар после применения правил CLICK (Identical Residues with Heuristics) | 89 |

В каждой исходной цепи 100 аминокислот. По их положению в пространстве CLICK подобрал 95 пар. В 89 парах совпали и номера, и типы аминокислот, а в остальных шести программа подобрала соседние позиции.

RMSD показывает, насколько расходятся координаты атомов после совмещения. [Список пар и метрики](click/17966388399114616A-17966388399114616B.1.txt) · [Выравнивание в формате PIR](click/17966388399114616A-17966388399114616B.1.pir) · [Снимок страницы CLICK](click/click_result.webp)

В PyMOL модель ESMFold окрашена в лососевый цвет (`salmon`), OpenFold — в бирюзовый (`teal`). [Сессия PyMOL](pymol/alignment.pse) · [Вид спереди](pymol/alignment_front.png) · [Вид сбоку](pymol/alignment_side.png)

**Оба метода предсказали похожую форму белка.** Лучше всего на двух ракурсах совпадает длинная центральная спираль.

## Состав репозитория

```text
README.md
sequence.fasta
notebooks/
  ESMFold.ipynb
  OpenFold.ipynb
predictions/
  esmfold/
    esmfold.pdb
    ptm0.579_r3_default.pae.txt
    ptm0.579_r3_default.png
  openfold/
    openfold.pdb
    predicted_aligned_error.json
click/
  17966388399114616A-17966388399114616B.1.pir
  17966388399114616A-17966388399114616B.1.txt
  esmfold-openfold.1.tar.gz
  server-page.zip
  click_result.webp
  superposed/
    esmfold_aligned.pdb
    openfold_aligned.pdb
pymol/
  alignment.pse
  alignment_front.png
  alignment_side.png
  pymol_interface.png
```

Исходные модели лежат в `predictions/`. Для удобства файлы `ptm0.579_r3_default.pdb` и `selected_prediction.pdb` названы `esmfold.pdb` и `openfold.pdb`. Модели после совмещения лежат в `click/superposed/`. [Исходный архив совмещения CLICK](click/esmfold-openfold.1.tar.gz)

В `click/server-page.zip` сохранена HTML-страница результата вместе с файлами для её отображения. [Скачать страницу результата](click/server-page.zip) · [Справка CLICK](https://mspc.bii.a-star.edu.sg/minhn/help.html)
