https://neo4j.com


<h2 style="margin-top: 0px; color: rgb(97, 97, 97); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(238, 232, 213); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Neo4j 简介</h2><p style="margin-top: 0.1em; margin-bottom: 0.2em; white-space: pre-wrap; color: rgb(97, 97, 97); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(238, 232, 213); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Neo4j</strong> 是最流行的<strong>原生图数据库</strong>，专门用于存储和查询图结构数据。</p><h3 style="color: rgb(97, 97, 97); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(238, 232, 213); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">核心概念</h3><div class="Z" style="position: relative; margin: 8px 0px; color: rgb(97, 97, 97); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(238, 232, 213); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><button class="Q Go" title="Copy code" aria-label="Copy code to clipboard" style="color: rgb(97, 97, 97); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; padding: 4px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(253, 246, 227); border-color: rgb(200, 200, 200); border-style: solid; border-width: 1px; border-image: none 100% / 1 / 0 stretch; border-radius: 4px; cursor: pointer; opacity: 0; transition: opacity 0.15s, background 0.15s; display: flex; align-items: center; justify-content: center; position: absolute; top: 4px; right: 4px;"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true" data-slot="icon" class="ki"><path fill-rule="evenodd" d="M15.988 3.012A2.25 2.25 0 0 1 18 5.25v6.5A2.25 2.25 0 0 1 15.75 14H13.5v-3.379a3 3 0 0 0-.879-2.121l-3.12-3.121a3 3 0 0 0-1.402-.791 2.252 2.252 0 0 1 1.913-1.576A2.25 2.25 0 0 1 12.25 1h1.5a2.25 2.25 0 0 1 2.238 2.012ZM11.5 3.25a.75.75 0 0 1 .75-.75h1.5a.75.75 0 0 1 .75.75v.25h-3v-.25Z" clip-rule="evenodd"></path><path d="M3.5 6A1.5 1.5 0 0 0 2 7.5v9A1.5 1.5 0 0 0 3.5 18h7a1.5 1.5 0 0 0 1.5-1.5v-5.879a1.5 1.5 0 0 0-.44-1.06L8.44 6.439A1.5 1.5 0 0 0 7.378 6H3.5Z"></path></svg></button><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 0px; box-sizing: border-box;"><code style="font-family: monospace; color: rgb(163, 21, 21); background-color: rgba(0, 0, 0, 0.1); padding: 0px; border-radius: 3px; font-size: 0.9em; word-break: break-word;">

```
┌─────────────────────────────────────────────────────────┐
│                     Neo4j 图模型                         │
│                                                         │
│     (Node)                    (Node)                    │
│   ┌────────┐  -[RELATIONSHIP]-&gt;  ┌────────┐            │
│   │ Person │                     │ Company│            │
│   │--------│                     │--------|            │
│   │name:   │                     │name:   │            │
│   │"Alice" │                     │"Zozo"  │            │
│   └────────┘                     └────────┘            │
│                                                         │
│   节点(Node) + 关系(Relationship) + 属性(Properties)    │
└─────────────────────────────────────────────────────────┘
```


</code></pre></div><h3 style="color: rgb(97, 97, 97); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(238, 232, 213); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">与关系型数据库对比</h3>
特性 | 关系型数据库 (MySQL) | 图数据库 (Neo4j)
-- | -- | --
数据模型 | 表格 + 外键 | 节点 + 边
多跳查询 | 多次 JOIN，性能差 | 原生遍历，性能好
查询语言 | SQL | Cypher
适用场景 | 结构化业务数据 | 关系密集型数据

