# Energy Pricing Lab

**Electricity Market Intelligence & Product Analytics**

[Open Energy Pricing Lab / Отворете Energy Pricing Lab](https://delon-cell.github.io/energy-pricing-lab/)

Energy Pricing Lab is an interactive professional portfolio for exploring electricity procurement, product pricing, consumption, supplier profitability and financial risk. The public edition uses an independently generated 2025 market scenario with 8,760 hourly intervals in Europe/Sofia. Visitors can use it without registration, software installation or data uploads.

Version 1.0.1 adds locally rendered formulas, bilingual symbol tables and worked examples in Methodology & About. Версия 1.0.1 добавя локално изобразени формули, двуезични таблици с означения и числови примери.

## What you can explore

- **Overview** introduces the active dataset and its coverage.
- **Market & Consumption** explores year, month and custom periods for the Office, Retail and Industrial profiles.
- **Pricing Lab** compares Fixed, Indexed and Hybrid energy-only bills.
- **Profitability & Risk** analyses cost, revenue, modelled profit, stress scenarios and sensitivity.
- **Methodology & About** explains the inputs, formulas and independent validation examples.

The scenario inputs are illustrative commercial assumptions. Bills cover only the electricity energy component. Calculated prices, profits and risk indicators are model outputs and do not represent actual invoices or financial advice.

Built with React, TypeScript, Vite and Recharts, using a static JSON dataset. The deployment repository contains the compiled website and public notices.

## За проекта

Energy Pricing Lab е независимо професионално портфолио за анализ на електроенергийния пазар, ценообразуване, потребление, рентабилност и финансов риск. Годишният синтетичен сценарий за 2025 г. включва 8 760 почасови интервала в часовата зона Europe/Sofia.

- **Обзор** представя активните данни и техния обхват.
- **Пазар и потребление** сравнява годишни, месечни и избрани периоди за офис, търговски и индустриален профил.
- **Лаборатория за ценообразуване** сравнява фиксиран, индексиран и хибриден продукт.
- **Рентабилност и риск** показва разходи, приходи, моделирана печалба, сценарии и анализ на чувствителността.
- **Методология и за проекта** обяснява входните данни, формулите и контролните примери.

Сметките включват само енергийния компонент. Търговските параметри са примерни допускания, а изчислените резултати са моделирани. Технологиите са React, TypeScript, Vite и Recharts със статични данни във формат JSON.

## Research Foundation and Data Provenance

Energy Pricing Lab was developed through research into the Bulgarian electricity market and analysis of historical hourly electricity prices for 2025, provided by Ember and originally sourced from the ENTSO-E Transparency Platform.

The project involved analysing 8,760 hourly observations, including seasonal trends, intraday price patterns, market volatility, negative electricity prices, and the impact of consumption profiles on volume-weighted procurement costs.

To respect applicable data licensing restrictions, the public edition uses an independently generated synthetic dataset informed by the general characteristics and economic principles of electricity markets.

The synthetic dataset does not reproduce the original historical observations or represent actual exchange prices. Historical data is retained exclusively within the local research environment.

This approach enables the demonstration of market analytics, pricing mechanisms, financial modelling, and risk management without publicly redistributing the original historical dataset.

## Изследователска основа и произход на данните

Energy Pricing Lab е разработен въз основа на проучване на българския електроенергиен пазар и анализ на исторически почасови цени за 2025 г., предоставени от Ember, с първичен източник ENTSO-E Transparency Platform.

В рамките на проекта са анализирани 8 760 почасови наблюдения, включително сезонни тенденции, вътрешнодневна динамика, ценова волатилност, отрицателни цени и влиянието на потребителските профили върху среднопретеглената цена на закупуване на електроенергия.

С цел спазване на приложимите лицензионни ограничения публичната версия използва независимо генериран синтетичен набор от данни, разработен с оглед на общите характеристики и икономическата логика на електроенергийния пазар.

Синтетичните данни не възпроизвеждат оригиналните исторически наблюдения и не представляват действителни борсови цени. Историческите данни се използват единствено в локалната изследователска среда.

Този подход позволява да се демонстрират аналитичните методи, механизмите за ценообразуване, финансовото моделиране и управлението на риска, без публично разпространение на оригиналния исторически набор от данни.

## Author and licensing / Автор и лицензи

**Denis Lontkovskiy.** An independent professional portfolio. ENERGO-PRO, Ember and ENTSO-E are not affiliated with this project and have not endorsed it.

**Denis Lontkovskiy.** Независимо професионално портфолио. Проектът не е свързан с ENERGO-PRO, Ember или ENTSO-E и не е одобрен от тях.

- Original app code, design and documentation / Оригинален код, дизайн и документация — [all rights reserved / всички права запазени](./LICENSE.txt).
- Public synthetic dataset / Публичен синтетичен набор — [bg-synth-2025-v1.json](./bg-synth-2025-v1.json), [CC BY 4.0, attribution and checksum / авторство и контролна сума](./DATA_LICENSE.txt).
- Third-party software / Софтуер от трети страни — [original licences and notices / лицензи и уведомления](./THIRD_PARTY_NOTICES.txt).
