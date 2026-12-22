本文件采用 ADR（Architecture Decision Record）方法论，记录本仓库所有结构性决策的背景、取舍与代价。

**原则**：
- 只追加，不改写（决策被取代时以新编号标注）
- 记录过程与结论同等重要
- 包含错误决策——错误及其纠正本身是方法论的一部分

### Decision 000 - repo定位变更
该repo由原Digital Trust Compliance Update升级而来。原repo做Digital Trust合规月报首发及后续存档，现升级为数字信任方向的法规知识库。月报文件归入`reports`文件夹。原LICENSE文件沿用，原法规更新库README.md归入`reports`.
**Date**: 2026-12-09
### Decision 001 - repo库设计
选用两层结构（laws/数据卡片+themes/合规主题），目的是方便后续扩展和筛选。
**Date**: 2026-12-11
### Decision 002 - 法域地理归属标识
**背景**：不同地区的立法和法域结构不同，在文件夹层级设计上可能会出现层级不一致。
**Trade-off**: 文件夹的层级是刚性的，但是现实法域是异构的——欧盟是超国家、美国是联邦+州、阿联酋是联邦+酋长国。考虑到现实立法情况在不同法域甚至同一法域不同立法文件（比如欧盟Regulation和Directive）间的差异，为了保证该repo后续的可扩展性以应对现实变化（英国脱欧、新州立法、新联盟），决定将层级信息放进法规属性表的jurisdiction字段，不在`laws`文件夹下建立多层地理层级。
**Date**: 2026-12-11
### Decision 003 - 非地域分类规范的记录
从地域属性做法规划分会忽略两种~~法规~~规范—— HIPAA那种适用于具体行业领域的，以及PCI DSS那种行业强制标准（总的来说属于行业强制标准，但是被个别法域比如美国华盛顿州强制要求），所以决定在属性表内加`领域`和`类型`字段。

目前法规分类维度如下：
**维度一：jurisdiction**——EU GDPR、US-Maryland PIPA、China-PIPL: 用`laws/`每个~~法规~~规范一个单独文件+`jurisdiction`字段。
**维度二：领域/行业**——HIPAA这类针对具体行业的规范，以及类似AI Act内对高风险用例的具体规定：归属合规主题，用`themes`管理，属性表内加`scope`主题字段
**维度三：规范的“性质”**——在加PCI DSS的时候发现之前的文件夹命名含义过窄，把所有规定性文件都当成“法律”处理了，但其实这模糊了不同规定的强制属性：PCI DSS不是法律，它是信用卡卡组织定的行业强制标准，主要效力来源于合同商业约束。所以解决方案是添加`type`字段以反映不同“规范”的效力来源——HIPAA是联邦法律，GDPR是欧盟法规，NIS2是欧盟指令（成员国要国内转化立法），PCI DSS是私营标准——同时补充自愿性框架和指导原则属性字段，以应对将来大规模出现的AI行业规范。

**解决方案**：
* 维度一：维持原状
* 维度二：领域/行业 - 加`scope`属性，如果后续有针对性分析，在`themes`下做合规主题解读
	* 举例：
		* HIPAA：`jurisdiction: us-federal`, `scope:[data-privacy, healthcare]`
		* PCI DSS：`type: standard`, `jurisdiction: global` (无地域属性，随交易组织变动)
* 维度三：加`type`字段：
	* `statute`: 议会通过的法律 (e.g: US-Federal-HIPPA)
	* `regulation`: 监管机构或超国家直接生效 (e.g.: EU-GDPR)
	* `directive`: 需成员国/州转化落地 (e.g.: EU-NIS2)
	* `standard`: 私营/行业标准，效力来自市场而非政府 (e.g.: PCI DSS)
	* `framework`: 自愿类 (e.g.: ISO 27701)

**Open-question**: 作者对法域认知有待加强，暂时维持现行分类，后续有修改再行补充细化。

**Date**：2026-12-11

### Decision 004 - 法规卡片上级文件夹从laws/ 更名为 norms/
**背景**：`Decision 003`引入type字段区分规范性质后，laws/与statute/regulation/standard/framework等type语义冲突，导致目录名失真。  
**决定**：从`laws/`改名为`norms/`，在学术上属于“广义规范”，可囊括法律、标准、框架等具体语义。`norms`看起来语义偏宽，中文语境不够直觉，有可能还涵盖"道德规范"等社会语义，但是不算缺点，因为后续该repo有可能扩展到“AI Ethics”语境。
**关联**：Decision 003
**Date**: 2026-12-14

### Decision 005 - 法规卡片文档格式更换
法规卡片从独立.yaml改为.md+frontmatter 
**背景**：本地进行笔记修订的时候，发现Obsidian不索引独立yaml文件，无法检索。  
**决定**：以md为载体，frontmatter承载数据，正文留笔记区，配Dataview聚合。  
**Trade-off**：将来若要生成纯数据层，可能需要转换脚本，属于可接受工程量。
**Date**: 2026-12-14





