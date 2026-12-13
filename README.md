# DS-Bootcamp-2027_1
Решение тестового задания DS Bootcamp от Avito
# Ранжирование объявлений

Весь код в `solution.ipynb`. CatBoost и LightGBM оценивают объявления. Второй уровень объединяет прогнозы и уточняет порядок внутри топ-20. Качество сравнивается по NDCG@10 на дне 4.

## Запуск

1. В Python 3.13 выполните `python -m pip install -r requirements.txt`.
2. Скопируйте `train.csv.gz`, `test.csv.gz` и `sample_submission.csv` в папку `data` рядом с ноутбуком. Распаковывать CSV не нужно.
3. Откройте `solution.ipynb` в Jupyter и выполните все ячейки сверху вниз.

Обучение идёт на CPU. Для промежуточных файлов в папке `cache` потребуется около 4 ГБ свободного места.

В `output/full-blend-submission.csv` сохраняются скоры для всех объявлений. В `output/full-blend-top10.txt` сохраняется ответ для Stepik.
