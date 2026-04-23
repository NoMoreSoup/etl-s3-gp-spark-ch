# ETL Pipeline: S3 → Greenplum → Spark → ClickHouse

ETL-пайплайн на основе датасета Olist (Kaggle Brazilian E-Commerce).

## Архитектура
S3 (CSV) → PXF → Greenplum → Airflow DAG → Spark → ClickHouse

## Стек
- Apache Airflow
- Greenplum + PXF
- Apache Spark (PySpark)
- ClickHouse

## Структура репозитория
- `airflow/dags/` — DAG файлы
- `spark/` — Spark ETL job
- `sql/greenplum/` — DDL для Greenplum
- `sql/clickhouse/` — DDL для ClickHouse
- `config/` — конфигурационные файлы (PXF, S3)

## Prerequisites
- Greenplum с установленным PXF
- Apache Airflow
- Apache Spark
- ClickHouse
- Доступ к S3-бакету

## Статус
- [x] Шаг 0: Структура репозитория
- [ ] Шаг 1: PXF → Greenplum
- [ ] Шаг 2: Airflow DAG
- [ ] Шаг 3: Spark ETL
- [ ] Шаг 4: ClickHouse витрина
