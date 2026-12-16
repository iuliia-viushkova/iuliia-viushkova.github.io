---
layout: ../../layouts/BlogPost.astro
title: "Environmental data are not neutral: who is responsible when models get it wrong?"
publishAt: "2027-03-25T19:00:00+01:00"
category: "AI & ENVIRONMENT"
description: "Why environmental AI needs traceable data, transparent uncertainty and clear responsibilities — from data collection to decisions based on model outputs."
readTime: "7 MIN READ"
---
# Environmental data are not neutral: who is responsible when models get it wrong?

An environmental model can influence decisions about air-quality warnings, land management, wildfire response or infrastructure planning. Its output may look objective: a probability, a risk map or a forecast displayed with precise numbers.

But a model does not operate independently of the choices made by people and institutions. Someone selected the input data, defined the target variable, chose the model, decided how to validate it and determined how its output would be used.

When a model gets something wrong, responsibility cannot be reduced to the algorithm alone.

## Data already contain decisions

Environmental datasets are shaped by where measurements are collected, which variables are monitored, how instruments are maintained and how missing values are treated.

A monitoring network concentrated in city centres may represent urban conditions better than rural areas. A satellite model trained on one region may perform differently in another. A dataset with gaps during extreme weather may be least reliable precisely when reliable information is most important.

These are not necessarily signs of misconduct. They are design and coverage limitations. But if they are hidden, users may interpret a model output as more representative than it really is.

Research on trustworthy AI in environmental science has highlighted the need to consider trust, communication, context and the people affected by environmental decisions — not only technical performance <span class="citation">(Bostrom et al., 2024)</span>.

## A chain of responsibility

Environmental AI often involves several actors:

- **Data providers** collect, process and distribute observations or derived products.
- **Model developers** select training data, define model objectives and evaluate performance.
- **Deployers** integrate a model into a service, monitoring system or decision workflow.
- **Public authorities and other users** decide how much weight to give the output and what action to take.

These roles can overlap, but they are not identical. A model developer may not control how a forecast is communicated to the public. A public authority may rely on a model without having access to every detail of its development.

Good governance makes these relationships visible. It records who is responsible for data quality, model updates, validation, monitoring and decisions based on the output.

## What should be documented?

A useful environmental AI system should make it possible to answer several practical questions.

**Where did the data come from?** The source, measurement method, spatial and temporal coverage, units and processing history should be documented.

**What was the model designed to do?** A model trained to estimate daily average PM₂.₅ should not be presented as a tool for predicting short-term roadside peaks unless it has been evaluated for that purpose.

**How was it tested?** Independent validation should reflect the intended deployment conditions. A random split of observations may overstate performance when nearby measurements are strongly correlated.

**What uncertainty remains?** Users should be able to distinguish measurements from estimates and forecasts, and understand where the model is less reliable.

**Who reviews the output?** There should be a process for identifying failures, reporting problems and updating the system when conditions or data sources change.

## What does European AI law require?

The EU Artificial Intelligence Act, Regulation (EU) 2024/1689, establishes a risk-based framework for AI systems. It includes requirements for certain high-risk systems, as well as transparency, governance and enforcement provisions. The Regulation's scope and obligations depend on the system's intended purpose and legal classification <span class="citation">(European Parliament & Council of the European Union, 2024)</span>.

It would be inaccurate to assume that every model used in environmental science is automatically a high-risk AI system. A pollution forecast, a satellite land-cover classifier and an AI system used to make decisions about individuals may fall into different legal contexts.

Where a system is classified as high-risk, the Act includes requirements concerning risk management, data governance, technical documentation, record-keeping, transparency, human oversight, accuracy and robustness. Other legal frameworks may also apply. For example, the GDPR becomes relevant when personal data are processed; not every environmental dataset is personal data.

The legal analysis therefore begins with the system's purpose, the actors involved, the data being processed and the way the output is used. A general label such as “environmental AI” is not enough to determine the applicable obligations.

## Accountability needs to continue after deployment

A model that performs well during development can deteriorate when emissions patterns, sensor networks, land cover or climate conditions change. This is sometimes described as data or concept drift.

Monitoring should therefore continue after deployment. Model versions, training data, validation results and updates need to be recorded. Users should have a way to report unexpected outputs, and organisations should have a procedure for investigating them.

The original measurements should also remain distinguishable from model-generated estimates. If a model fills gaps in an air-quality time series, the resulting values should not silently become indistinguishable from observations made by an instrument.

## The question is not only whether the model works

A technically accurate model can still be used in a misleading way. A well-documented model can still be unsuitable for a particular decision. And a model with known limitations can still be useful if those limitations are understood and communicated.

Environmental AI should therefore be evaluated as part of a wider evidence system: data collection, model development, validation, deployment, communication and decision-making.

The central question is not simply who wrote the algorithm. It is who made the choices around it, who relies on its output and who is accountable for the consequences.

## References

Bostrom, A., Demuth, J. L., Wirz, C. D., Cains, M. G., Schumacher, A., Madlambayan, D., Bansal, A. S., Bearth, A., Chase, R., Crosman, K., Ebert-Uphoff, I., Gagne, D. J., Guikema, S., Hoffman, R., Johnson, B. B., Kumler-Bonfanti, C., Lee, J. D., Lowe, A., McGovern, A., ... Williams, J. K. (2024). Trust and trustworthy artificial intelligence: A research agenda for AI in the environmental sciences. *Risk Analysis, 44*(6), 1498–1513. [https://doi.org/10.1111/risa.14245](https://doi.org/10.1111/risa.14245)

European Parliament & Council of the European Union. (2024). Regulation (EU) 2024/1689 of the European Parliament and of the Council of 13 June 2024 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744. *Official Journal of the European Union*. [Consolidated text](https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng). [https://eur-lex.europa.eu/eli/reg/2024/1689/oj](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
