# Соціальні класи України / Ukraine Class Explorer

**Онлайн: https://velgaks.github.io/class-explorer-ukraine/**

Інтерактивний застосунок про класову структуру України за даними Європейського
соціального дослідження (ESS), хвиля 11 (польові роботи КМІС, квітень–липень
2024). Класи побудовано за схемою Еріксона–Голдторпа–Портокареро (EGP, строга
версія) з професії (ISCO-08), самозайнятості та керівництва підлеглими. Кожен
графік будується просто у браузері з анонімізованих відповідей 2 661 людини.

An interactive explorer of Ukraine's social class structure from the European
Social Survey Round 11 (2024). Classes follow the Erikson–Goldthorpe–Portocarero
(EGP) schema, strict version. Every chart is computed client-side from an
anonymised respondent-level extract (n = 2,661); nothing is precomputed except
the Europe comparison block.

## Використання / Usage

- **Показник** — оберіть, що саме порівнювати між класами (демографія, освіта,
  поселення, зайнятість, робоче місце, доходи, вплив ШІ).
- **Схема класів** — EGP-5 або EGP-7.
- **Напрям** — «Що всередині класів» (як показник розподілений у кожному класі)
  або «З кого складаються групи» (класовий склад кожної групи, наприклад тих,
  кому «дуже важко» жити на свій дохід).
- **Без відповіді** — рахувати відсотки серед тих, хто відповів, або від усіх
  людей у класі, показуючи тих, хто не відповів, окремою категорією.
- Стан закодовано в URL (`?v=&scheme=&dir=&na=`) — посилання можна ділитися,
  наприклад: [сектор зайнятості в класах](https://velgaks.github.io/class-explorer-ukraine/?v=sect&scheme=5&dir=within&na=hide).

## Дані / Data

- Джерело: European Social Survey European Research Infrastructure (ESS ERIC)
  (2025). *ESS11 — integrated file, edition 4.2* [Data set]. Sikt.
  https://doi.org/10.21338/ess11e04_2. Ліцензія даних: **CC BY-NC-SA 4.0**.
- `data.js` — анонімізований витяг: 16 перекодованих змінних, без
  ідентифікаторів, порядок рядків перемішано; вік доступний і в групах.
  Зважено `pspwght`; клас за поточною або останньою роботою; постійна
  територіальна рамка (без Криму та Донецької і Луганської областей).
- Витяг генерується скриптом `code/17_dashboard_data.R` у репозиторії
  [KSE-Sociological-Center/Publications](https://github.com/KSE-Sociological-Center/Publications)
  (тека `papers/ess/social-classes-ukraine/`), де задокументовано весь конвеєр
  побудови класів EGP.

## Технічно / Tech

Один статичний `index.html` (vanilla JS + SVG, без зовнішніх залежностей і
запитів) + `data.js`. Світла і темна теми за системними налаштуваннями.

Аналітика: Соціологічний центр KSE. Прототип; зауваження вітаються в Issues.
