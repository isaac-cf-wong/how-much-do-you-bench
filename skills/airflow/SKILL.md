---
name: airflow
description: Use for any Airflow task (a dags/ folder, airflow.cfg, DAG files): slow DAG parsing, assets or datasets, schedules, task dependencies.
---

1. The airflow CLI takes seconds to start. Run it rarely, always with `timeout 60`, and never start the scheduler, webserver or `airflow standalone` in the foreground.
2. Check a DAG file without the CLI: `timeout 60 python dags/my_dag.py` must run without errors. Import errors: `timeout 60 airflow dags list-import-errors`.
3. Slow parsing: everything at the top level of a DAG file runs on every parse. Move heavy imports, database or API calls, `Variable.get`, file reads and big loops into the task functions. Time it before and after: `time python dags/my_dag.py`.
4. Assets (Airflow 3; called Datasets in Airflow 2): the producer task declares `outlets=[Asset("uri")]`, the consumer DAG uses `schedule=[Asset("uri")]`. The URI must match exactly in both. Use the import the installed version has (`from airflow.sdk import Asset` in 3, `from airflow.datasets import Dataset` in 2); check with `pip show apache-airflow`.
5. Keep dag_id, task_ids and schedules unless the task says to change them.
