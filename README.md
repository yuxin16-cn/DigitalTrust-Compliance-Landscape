### Digital Trust Compliance Landscape

一份结构化的数字信任领域规范知识库：从 GDPR 到 PCI DSS，从数据隐私到 AI 治理，
每一条规范是一张卡，每张卡既服务于个人检索，也面向公开分享。

#### Why I do this?

- **为自己**：数字信任领域规范繁杂（法域不同、层级不同、术语不对齐），
  我需要一个能自己检索、自己维护的知识库，而不是散落在收藏夹里的链接。
- **为作品集**：这个仓库的每张卡、每条决策，都是我对这个领域
  "如何理解、如何组织"的学习记录。如果有幸有人有同样整合法规要求的需求，或者有组织信息的经验，欢迎提issue提出建议。

#### About
- 本项目为**个人项目**，与本人任职（过）的任何机构无关，内容不代表任何机构的立场或业务。
- 项目内容基于公开来源整理，未使用任何前雇主或现任雇主、也不会使用未来雇主的任何非公开信息、内部资料或工作时间内的专有资源。
- 观点仅代表个人。
- Disclaimer
	- **不构成法律意见**：本仓库是个人学习笔记，不是法律咨询，不能作为合规决策的依据。具体合规问题请咨询专业人士。
	- **不保证时效与准确**：法规会修订，卡片可能过时。具体**以官方原文为准**。
	- **非官方翻译**：法规笔记为个人理解，非官方版本，与原文冲突时以原文为准。
- License
	- 内容以 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.zh) 提供：转载/衍生作品须署名并以相同协议共享。

#### Structure

```
digital-trust-compliance-landscape/  
├── README.md  
├── LICENSE.md 
├── docs/  
│ └── decisions.md # 设计决策日志（只追加不改写）  
│ └── Norm Card Template with Example.md # 规范卡片模板（附带示例） 
├── norms/ # 规范卡片库  
│ └── id.md # 每个norm一张卡，结构化数据在 frontmatter
└── reports/ # 合规更新月报以及年度盘点等相关时间节点专题
```

#### 卡片 Schema 
[Norm Card Template with Example](<docs/Norm Card Template with Example.md>)


#### 设计决策迭代记录 
见 [docs/decisions.md](docs/decisions.md)。每次结构调整都会记录。 


