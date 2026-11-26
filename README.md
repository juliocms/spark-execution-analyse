# spark-execution-analyse

Analisador local e somente leitura para metricas e planos registrados pelo Spark History Server.

```bash
./spark-execution-analyse local-1795702888398
```

Requer Python 3.10+ e acesso a `http://127.0.0.1:18080`. Para outra URL, defina `SPARK_HISTORY_URL`. Se o Docker CLI estiver disponivel, o agente tambem le os limites configurados no container Spark. Cada execucao gera um relatorio em `output-analyse/<AppID>/`: o primeiro e `<AppID>.md`; novas analises viram `<AppID>_1.md`, `<AppID>_2.md` etc. Os relatorios incluem tabelas, graficos ASCII e diagrama Mermaid. A analise logica so e apresentada quando consta no event log; o Spark History normalmente expoe o plano fisico/adaptativo, nao o logico.
