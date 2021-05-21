1. Open [GCP BigQuery](https://console.cloud.google.com/bigquery) 
2. Execute the following query.

```sql
SELECT license, COUNT(*) AS count
FROM `bigquery-public-data.github_repos.licenses`
GROUP BY license
```

3. Save the result as [a json file](https://github.com/m1kit/license-matcher-resources/blob/main/static/bigquery-license-count.json).
