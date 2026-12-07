# Basic Linux Drive Partition Schemes

![License](https://img.shields.io/github/license/svetlyobg/Basic-Linux-Drive-Partition-Schemes)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/Basic-Linux-Drive-Partition-Schemes)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/Basic-Linux-Drive-Partition-Schemes)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/Basic-Linux-Drive-Partition-Schemes)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2)](https://www.linkedin.com/in/svetlozar-kosev-m-sc-it-278058144/)

[Български](#български) · [English](#english)

---

## Български

Кратко ръководство с примерни схеми за разделяне на дискове (partitioning) под Linux за **SSD** и **HDD** дискове.

Източник (YouTube видео): [AJ Reissig — Basic Linux Drive Partition Schemes](https://www.youtube.com/watch?v=71msHISl9kQ)

> **Бележка:** Диаграмите са от видеото източник и показват примерни размери за 120 GB SSD / 320 GB HDD с 4 GB RAM, докато таблиците по-долу използват по-големи размери в MiB (60 GiB за `/` и 16 GiB за swap).

### Схема за разделяне на SSD

| Размер (MiB) | Точка на монтиране | Дял | Начална точка | Файлова система | Разширен дял |
| --- | --- | --- | --- | --- | --- |
| 4096 | Неразпределено (Unallocated) | Unallocated | Unallocated | Unallocated | Unallocated |
| 61440 | `/` | Primary | Beginning | Ext4 | N/A |
| 16384 | `swap` | Primary | Beginning | N/A | Logical |
| Остатъкът | `/home` | Primary | Beginning | Ext4 | N/A |

![Схема за SSD](ssd.png)

### Схема за разделяне на HDD

| Размер (MiB) | Точка на монтиране | Дял | Начална точка | Файлова система | Разширен дял |
| --- | --- | --- | --- | --- | --- |
| 512 | `/boot` | Primary | Beginning | Ext2 | N/A |
| 61440 | `/` | Primary | Beginning | Ext4 | N/A |
| 16384 | `swap` | Primary | Beginning | N/A | Logical |
| Остатъкът | `/home` | Primary | Beginning | Ext4 | N/A |

![Схема за HDD](hdd.png)

### Лиценз

Този проект се разпространява под лиценза **MIT** — вижте файла [LICENSE](LICENSE) за подробности.

---

## English

A concise reference guide with example Linux drive partitioning schemes for **SSD** and **HDD** drives.

YouTube video source: [AJ Reissig — Basic Linux Drive Partition Schemes](https://www.youtube.com/watch?v=71msHISl9kQ)

> **Note:** The diagrams are from the source video and illustrate example sizes for a 120 GB SSD / 320 GB HDD with 4 GB RAM, while the tables below use larger MiB allocations (60 GiB for `/` and 16 GiB for swap).

### Partition Scheme for SSD

| Capacity in MiB | Mount Point | Partition | Starting Point | Filesystem | Extended Partition |
| --- | --- | --- | --- | --- | --- |
| 4096 | Unallocated | Unallocated | Unallocated | Unallocated | Unallocated |
| 61440 | `/` | Primary | Beginning | Ext4 | N/A |
| 16384 | `swap` | Primary | Beginning | N/A | Logical |
| What's left | `/home` | Primary | Beginning | Ext4 | N/A |

![SSD Scheme](ssd.png)

### Partition Scheme for HDD

| Capacity in MiB | Mount Point | Partition | Starting Point | Filesystem | Extended Partition |
| --- | --- | --- | --- | --- | --- |
| 512 | `/boot` | Primary | Beginning | Ext2 | N/A |
| 61440 | `/` | Primary | Beginning | Ext4 | N/A |
| 16384 | `swap` | Primary | Beginning | N/A | Logical |
| What's left | `/home` | Primary | Beginning | Ext4 | N/A |

![HDD Scheme](hdd.png)

### License

This repository is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.
