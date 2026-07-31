# 从五年计划到股市结构

本仓库发布《从五年计划到股市结构：1990年至今中国五年规划、产业变迁与A股市场结构研究》的可视化报告、完整正文、图表及报告实际引用的派生数据和研究脚本。

本报告定位为理解五年规划、产业周期与A股市场结构关系的基础研究底稿，不提供股票预测、板块择时、选股、目标价或交易建议。

## 在线阅读

GitHub Pages：<https://tranfu-labs.github.io/report/>

本地直接打开：`docs/research/从五年计划到股市结构-可视化报告.html`

## 仓库结构

- `docs/research/`：可视化HTML、完整Markdown正文、政策编码说明和图表。
- `DESIGN.md`：报告页面的视觉、UI、UX、图表和发布验收标准。
- `docs/design/`：可复用设计变量CSS和新报告页面模板。
- `data/research/derived/`：正文直接引用的派生表，不包含原始接口缓存。
- `scripts/`：行情、公司结构、产业面板和因果压力测试脚本。
- `.github/workflows/deploy-pages.yml`：GitHub Pages自动发布流程。

## 设计系统

- [报告设计标准](DESIGN.md)
- [报告页面模板](https://tranfu-labs.github.io/report/docs/design/report-page-template.html)
- [设计变量CSS](docs/design/report-design-tokens.css)

新增报告时先复制页面模板，并按`DESIGN.md`中的图表口径、证据标签、响应式和发布验收清单检查。品牌颜色和基础尺寸统一从设计变量CSS读取，不在新页面中重复定义。

## 本地预览

该站点是纯静态页面，无需安装依赖或配置环境变量。

```bash
python3 -m http.server 8000
```

访问 <http://localhost:8000/>。

## 部署

推送到`main`后，GitHub Actions会自动部署仓库根目录到GitHub Pages。

首次部署需要在仓库设置中使用`GitHub Actions`作为Pages来源。工作流成功后访问：

```text
https://tranfu-labs.github.io/report/
```

## 验证

1. 根地址应自动进入可视化报告。
2. 页面中的SVG、PNG图表应正常显示。
3. “完整研究报告”正文应能展开阅读。
4. 本地派生表和研究脚本链接应返回HTTP 200。
5. 页面必须展示“本系统仅作投研观察，不构成投资建议”。

## 数据与复算边界

- 页面阅读不需要任何密钥。
- 仓库只包含报告实际引用的派生结果，不包含iFinD原始响应、账号、密码或刷新令牌。
- 部分复算脚本需要商业数据库权限或外部数据接口；变量名和具体限制以脚本及报告的数据缺口章节为准。
- 研究数据存在历史覆盖、退市回溯、融资事件史和主营映射等限制，不能把相关性解释为政策因果。

## 更新报告

更新源报告和图表后，同步替换`docs/research/`及相关派生表，完成本地链接和敏感信息检查，再推送到`main`。

本系统仅作投研观察，不构成投资建议。
