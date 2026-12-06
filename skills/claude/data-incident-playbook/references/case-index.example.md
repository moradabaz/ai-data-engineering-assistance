# Example case index

Every case below is fictional and exists only to show the format. Replace or remove examples when adapting this skill.

| Area | Symptom | Confirmed cause | Reusable check |
|---|---|---|---|
| Subscription metric | A recently renewed item appears inactive | Renewal status arrived before its confirming payment event | Compare the authoritative payment period with the reported period |
| Event aggregate | A count doubles after a refresh | The repeated load appended rows at a different ingestion date | Compare total rows with distinct business keys across runs |
| Daily model | Latest date lags by one day | The upstream file arrives after the scheduled transform | Compare landing time with the dependency schedule |
| Categorical field | A new source value appears as unknown | The accepted-value map was not updated | Compare source values with the documented mapping and test |
