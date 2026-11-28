---
template: template-uet-thesis
title: "Smart Campus Energy Monitoring and Load Forecasting System"
subtitle: "Final Year Project Report"
document_type: "FYP Report"
session: "2023--2027"
project_type: "Development"
supervisor: "Dr. Supervisor Name (Assistant Professor)"
authors:
  - name: "Student One"
    reg: "2023-CS-001"
  - name: "Student Two"
    reg: "2023-CS-002"
department: "Department of Computer Science, New Campus"
university: "University of Engineering and Technology Lahore, Pakistan"
subject: "Final Year Project Report"
keywords: "final year project, thesis, UET Lahore"
show_logo: true
show_toc: true
show_lof: true
show_lot: true
---

# Introduction {#chap:intro}

## Background

Academic buildings experience substantial variations in electrical load across lecture hours, laboratory sessions, and seasonal weather shifts. Monitoring real-time consumption and forecasting short-term demand helps campus administrators reduce peak tariffs and identify faulty equipment early [1].

## Problem Statement

Existing utility meters provide only aggregate monthly totals without room-level visibility or automated anomaly alerts. A lightweight telemetry and forecasting pipeline is required to collect interval readings, visualize trends, and predict hourly power demand.

## Objectives

The primary objectives of the project are summarized in {{ref id="tab:objectives" kind="Table"}}.

:::table caption="Project objectives" label="tab:objectives" cols="0.16 X"
| ID | Objective |
| :--- | :--- |
| OBJ-01 | Collect interval power and temperature telemetry from distributed campus meters. |
| OBJ-02 | Train a short-term forecasting model to predict hourly electricity demand. |
| OBJ-03 | Provide a dashboard for real-time monitoring, alerts, and historical reports. |
:::

# System Design {#chap:design}

## Architecture Overview

The system follows a three-layer architecture consisting of edge telemetry collection, a centralized ingestion API, and a forecasting and reporting service. Core components are listed in {{ref id="tab:components" kind="Table"}}, and {{ref id="fig:emblem" kind="Figure"}} demonstrates a captioned figure scaled by width.

:::table caption="Core system components" label="tab:components" cols="0.24 X 0.24"
| Component | Responsibility | Interface |
| :--- | :--- | :--- |
| Telemetry Collector | Reads power metrics from smart meters at fixed intervals. | MQTT / TLS |
| Ingestion Service | Validates readings and writes time-series records to storage. | REST / JSON |
| Forecasting Engine | Generates rolling 24-hour demand predictions and alerts. | Scheduled batch |
:::

:::diagram src="assets/uet_logo.pdf" caption="University of Engineering and Technology Lahore emblem (sample figure)" width="25%" label="fig:emblem"
:::

:::appendix

# Definitions and Acronyms {#app:terms}

:::table caption="Definitions and acronyms" label="tab:terms" cols="0.24 X"
| Term | Definition |
| :--- | :--- |
| **API** | Application Programming Interface used for service-to-service communication. |
| **FYP** | Final Year Project completed in partial fulfillment of an undergraduate degree. |
| **MQTT** | Lightweight publish-subscribe messaging protocol for telemetry devices. |
:::

# Project Milestones {#app:milestones}

1. **Phase 1:** Requirements gathering, literature review, and system design.
2. **Phase 2:** Telemetry collector, ingestion pipeline, and forecasting prototype.
3. **Phase 3:** End-to-end validation, field evaluation, and final thesis submission.

:::

:::references
1. Leslie Lamport. *LaTeX: A Document Preparation System*. Addison-Wesley, 2nd edition, 1994.
2. CommonMark. CommonMark Specification (0.31), 2024. URL [https://commonmark.org/](https://commonmark.org/).
3. IEEE. *IEEE Standard for Information Technology---Systems Design---Software Design Descriptions*, IEEE Std 1016-2009.
:::
