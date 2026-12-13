# lakehouse-sismico-aovivo
Pipeline medalhão de terremotos no Databricks

## Estrutura

```
databricks.yml                      # configuração do bundle (targets dev/prod, variáveis)
resources/lakehouse_sismico.job.yml # Job pipeline_terremotos: bronze -> silver -> gold
src/
  bronze_ingestao.py                # API -> landing -> sismos.bronze.<fonte>_raw
  03_silver.py                      # bronze -> sismos.silver.eventos (MERGE)
  04_gold.py                        # silver -> sismos.gold.*
```

## Databricks Asset Bundle

Pré-requisitos: [Databricks CLI](https://docs.databricks.com/dev-tools/cli/install.html) >= 0.218
e o host do workspace preenchido em `databricks.yml`.

```bash
databricks auth login --host https://adb-7405606917543050.10.azuredatabricks.net

databricks bundle validate            # confere a configuração
databricks bundle deploy              # publica no target dev (padrão)
databricks bundle run pipeline_terremotos

# com outros parâmetros
databricks bundle run pipeline_terremotos --params ano=2024,extrair=nao

# produção
databricks bundle deploy -t prod
```

O catálogo `sismos` precisa existir antes da primeira execução.
