### COSMO 开源 · COSMO Open Source

工业数据与制造现场的开源工具。Open-source tools for industrial data and the factory floor.

#### [COSMO DataMind](https://github.com/cosmoplat-opensource/cosmo-datamind)

以本体为依据的工业数据问数与治理工作台：指标的计算规则登记在本体里，问题说不清口径时先追问再出数；表关联只走经数据核验的关系，SQL 执行前检查扇出重复计数。

Ontology-grounded data Q&A for industrial databases: metric definitions live in the ontology, ambiguous questions get a clarifying question before any SQL runs, and joins only follow relationships verified against the data.

```bash
docker run --rm -p 127.0.0.1:8092:8092 ghcr.io/cosmoplat-opensource/cosmo-datamind:latest   # 试用 / try it
claude mcp add datamind -- uvx cosmo-datamind-mcp                                          # 接入智能体 / MCP
```

#### [KU易记](https://github.com/cosmoplat-opensource/kuYiJi)

面向工业制造现场的微应用：报工、质检、库存、结算一站式，多租户、小程序/H5 多端。

Shop-floor micro-apps for work reporting, quality checks, inventory and settlement; multi-tenant, mini-program and H5.

---

欢迎提 issue 和 PR，带 `good first issue` 标签的任务适合第一次参与。
Issues and PRs are welcome; tasks labelled `good first issue` are a good place to start.
