# BDA 2026/27 – Projeto Grupo 20

Luxia Liu (61834), Gonçalo Wang (61828), Nuno Martins (49853), João Nunes (59806)

## Requisitos
- Python 3.12 com `pandas`, `numpy`, `mysql-connector-python` e `pymongo`
- MySQL a correr em `localhost:3306` (utilizador `root`; a password é pedida ao correr os notebooks)
- MongoDB a correr em `localhost:27017`, configurado como replica set (necessário para as transações do Goal 3)

Para configurar o replica set no macOS (Homebrew):

```
echo -e "replication:\n  replSetName: rs0" >> /opt/homebrew/etc/mongod.conf
brew services restart mongodb-community
mongosh --eval 'rs.initiate()'
```

No Windows, acrescentar `replication:` / `replSetName: rs0` ao ficheiro `mongod.cfg`, reiniciar o serviço MongoDB e correr `rs.initiate()` no `mongosh`.

## Estrutura
- `data/raw/` – ficheiros originais do MovieLens (ml-latest-small)
- `data/processed/` – dados limpos usados pelos notebooks
- `data/sample/` – amostra com 1000 avaliações
- `preparacao_dados.ipynb` – limpeza dos dados e criação da amostra
- `Goal1/` – modelo ER e modelo documental
- `Goal2/` – criação e carregamento das bases de dados
- `Goal3/` – consultas, transações e concorrência
- `Goal4/` – índices e desempenho
- `Report.pdf` – relatório

## Como executar
1. `preparacao_dados.ipynb` (gera `data/processed/` e `data/sample/`)
2. `Goal2/mysql_goals2.ipynb` e `Goal2/mongo_goal2.ipynb`
3. `Goal3/mysql_goal3.ipynb` e `Goal3/mongo_goal3.ipynb`
4. `Goal4/mysql_goal4.ipynb` e `Goal4/mongo_goal4.ipynb`

## Usar a amostra
Copiar o conteúdo de `data/sample/` para `data/processed/` e executar a partir do passo 2. Com a amostra, algumas consultas devolvem poucos ou nenhuns resultados. Os valores apresentados no relatório foram obtidos com os dados completos.