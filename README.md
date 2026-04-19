# 学术搜索 Hub

一站式搜索所有 .gov/.edu/.org 学术资源

## 功能特点

- **综合搜索**：同时查询50+学术数据库
- **实时结果**：从多个数据源即时聚合结果
- **灵活筛选**：选择特定数据库或全部搜索
- **丰富元数据**：显示作者、摘要、DOI、引用次数等详细信息
- **开放获取检测**：识别开放获取材料和受限内容
- **响应式设计**：支持桌面、平板和手机
- **无需注册**：免费使用，无需账号
- **隐私保护**：所有搜索在客户端执行，不收集数据

## 快速开始

### 对于研究人员和 学生（非技术）

1. 访问在线站点：https://genmnz.github.io/search.org.edu.gov/
2. 输入搜索：输入研究主题、关键词或特定论文标题
3. 自定义来源（可选）：点击"筛选器"按钮选择特定数据库
4. 浏览结果：浏览带有详细元数据的聚合结果
5. 访问内容：点击"查看来源"访问原始资料

### 对于开发人员（技术设置）

```bash
# 克隆仓库
git clone https://github.com/genmnz/search.org.edu.gov.git
cd search.org.edu.gov

# 在浏览器中打开（无需构建）
# 直接在浏览器中打开 index.html
```

## 支持的数据源

学术搜索 Hub 聚合了以下50+权威学术来源：

### 政府和教育数据库

- ERIC - 教育资源信息中心
- PubMed - 国家医学图书馆生物医学文献
- Europe PMC - 欧洲生命科学文献
- NASA OSDR - NASA 开放科学数据仓库
- NASA Image Search - NASA 图像和媒体数据库
- ADS (NASA Astrophysics) - NASA 天体物理学数据系统
- ClinicalTrials.gov - 临床研究数据库
- World Bank Documents - 世界银行研究和出版物

### 学术仓库

- arXiv - 物理学、数学、计算机科学预印本服务器
- Semantic Scholar - AI 驱动的学术搜索引擎
- OpenAlex - 综合学术作品数据库
- CORE - 开放获取研究论文聚合器
- Zenodo - 研究数据仓库
- Figshare - 研究成果仓库
- Dryad - 研究数据共享平台
- Mendeley Data - 研究数据共享平台

### 图书馆收藏

- OpenLibrary - 互联网档案馆图书数据库
- Project Gutenberg - 免费电子书收藏
- Internet Archive - 数字文物图书馆
- HathiTrust - 数字图书馆合作
- Library of Congress - 国家图书馆收藏
- LibraryCloud - 哈佛图书馆收藏
- Google Books - 图书搜索和预览服务
- Chronicling America - 历史报纸

### 国际和专业数据库

- OpenAIRE - 欧洲开放科学基础设施
- Europeana - 欧洲文化遗产收藏
- Europeana Newspapers - 历史欧洲报纸
- HAL - 法国开放档案
- Trove (NLA) - 澳大利亚国家图书馆
- eScholarship (UC) - 加州大学出版物
- ESA Open Science Data - 欧洲航天局数据

### 出版商和期刊平台

- PLOS - 公共科学图书馆期刊
- DOAJ - 开放获取期刊目录
- Crossref - DOI 注册机构
- Unpaywall - 开放获取定位器
- DataCite - 研究数据引用
- SHARE - 开放研究分享网络
- INSPIRE HEP - 高能物理文献
- ORCID - 研究人员标识符注册

### 其他来源

- JSTOR Open Content - 学术期刊存档（开放内容）
- BASE - 比勒费尔德学术搜索引擎
- OSF - 开放科学框架
- PubChem - 化学化合物数据库
- WHO ICTRP - 世界卫生组织试验注册

## 技术架构

### 前端技术栈

- HTML5 - 语义标记和可访问性
- CSS3 - 现代响应式设计
- Alpine.js - 轻量级响应式框架
- Vanilla JavaScript - ES6+ 异步/等待模式

### 关键组件

- 搜索引擎：500ms 延迟的去抖动搜索
- API 聚合器：并发请求多个端点
- 结果规范化器：来自不同 API 的统一数据结构
- 错误处理：优雅降级和重试机制
- 本地存储：持久化用户偏好设置

### API 集成功能

- 速率限制：内置 API 限制重试逻辑
- CORS 处理：客户端代理处理跨域请求
- XML 解析：支持基于 XML 的 API
- 认证：支持需要 API 密钥的认证
- 数据规范化：跨所有来源的一致结果格式

## 使用统计

- 查询的数据源：50+
- 主要学术数据库覆盖：是
- 开源：是
- 免费使用：是

## 许可证

MIT 许可证

## 贡献

欢迎提交 Issue 和 Pull Request！

## 联系方式

- 微信公众号：未来论文实验室
- Discord：加入讨论
- 微信群：扫码加入交流群