# AI Invoice Processing MVP

上传一份可选中文字的供应商 PDF。n8n 提取文本，DeepSeek 把票面字段转换成 JSON，JavaScript 校验采购价格和金额，结果显示在表单结束页。本版本处理 SGD 发票的商品行和发票总额。

## 导入和配置

1. 打开 [本地 n8n](http://localhost:5678/)，在工作流编辑器右上角选择 **Import from File**，导入 `invoice-workflow.json`。
2. 打开 **Extract Invoice with DeepSeek**，在 **Authentication → Generic Credential Type → Header Auth** 下创建或选择 Credential。新建时把 **Name** 填为 `Authorization`，把 **Value** 填为 `Bearer <你的 DeepSeek API Key>`，然后在节点里选中该 Credential。Key 只保存在 n8n Credentials。
3. 保存并点击画布上的 **Execute workflow**（部分版本显示为 **Test workflow**）。在测试表单上传一份 PDF，等待结果。每提交一份后，重新执行工作流以测试下一份。长期使用时，发布工作流并使用 **Upload Invoice** 节点里的 **Production URL**。

## 节点、数据和参数

| 节点 | Input | Output | Parameters 与设计原因 |
| --- | --- | --- | --- |
| Upload Invoice · Form Trigger | 浏览器提交的一份 PDF | `binary.invoice_pdf` | 文件字段必填，限制单文件和 `.pdf`。**Respond When = Workflow Finishes** 让浏览器等待审核页。 |
| Extract PDF Text · Extract from File | `binary.invoice_pdf` | `$json.text`，或错误数据 | **Extract From PDF**，二进制输入字段为 `invoice_pdf`。读取 PDF 的文字层。 |
| Has PDF Text · IF | 文本提取结果 | 有文本时进入 HTTP Request，其他情况直接进入 Audit Invoice | 表达式检查文本是否非空及节点是否报错，避免空白文档触发 API。 |
| Extract Invoice with DeepSeek · HTTP Request | `$json.text` | `choices[0].message.content` 内的 JSON 字符串，或错误数据 | 向 `https://api.deepseek.com/chat/completions` 发 POST，模型为 `deepseek-flash`，关闭思考模式并指定 JSON 输出。整个正文用表达式序列化，PDF 中的引号和换行能正确传给 API。 |
| Audit Invoice · Code | DeepSeek 响应或未通过文本检查的输入 | `status`、`invoice`、`anomalies`、`result_html` | JavaScript 解析 JSON、匹配商品、做数值校验并生成可显示的结果。PDF、API 和 JSON 错误也会进入人工审核。 |
| Needs Review · IF | `$json.status` | True 进入审核页，False 进入通过页 | 比较状态是否为 `NEEDS_REVIEW`。一次执行只进入一个结束页。 |
| Show Review Result · Form Ending | `$json.result_html` | 标题为 `NEEDS_REVIEW` 的网页 | **Show Completion Screen**。展示发票摘要和具体原因。 |
| Show Passed Result · Form Ending | `$json.result_html` | 标题为 `PASSED` 的网页 | **Show Completion Screen**。展示发票摘要和通过状态。 |

DeepSeek 提取 `invoice_id`、`supplier`、`invoice_date`、`currency`、`items` 和 `total_amount`。每个商品有 `name`、`quantity`、`unit_price` 和 `amount`。提示词要求照录票面金额，缺失或不能确定的字段为 `null`。模型生成的结构和字段由 Code 节点继续检查。

### 业务规则

- 在 **Audit Invoice** 的 `standardPrices` 中维护 SGD 标准单价。Flour 2.50、Cooking Oil 4.50、Sugar 1.80、Salt 1.20、Yeast 8.50。按忽略大小写和多余空格的商品名匹配，未匹配时人工审核。
- 实际单价严格大于标准单价 × 1.05 才标记涨价。金额四舍五入到分后比较，极小浮点误差由 JavaScript 消除。
- 分别比较「数量 × 单价」与票面行金额、票面行金额之和与票面总额。这样能独立定位行金额错误和发票总额错误。
- 必填字段缺失、字段格式错误、非 SGD、PDF 无文本或 DeepSeek 调用失败都会给出审核原因。票面行金额不全时，结果会报告缺失字段并跳过总额比较。

## 用三份 PDF 验收

每次从画布启动整条工作流，逐个提交 `invoices/` 中的 PDF。比较浏览器结果和 **Audit Invoice → Output → JSON** 中的 `anomalies`。

| 文件 | 预期状态 | 应看到的结果 |
| --- | --- | --- |
| `01-passed.pdf` | `PASSED` | HPS-1001，SGD 36.34。Sugar 单价 1.89，恰好高出 5%，通过。 |
| `02-price-anomaly.pdf` | `NEEDS_REVIEW` | HPS-1002。Cooking Oil 单价 4.80，高于上限 4.725。只有 `UNIT_PRICE_TOO_HIGH`。 |
| `03-amount-anomaly.pdf` | `NEEDS_REVIEW` | HPS-1003。Yeast 应为 17.00，票面为 18.00。票面商品行合计 25.50，票面总额 26.00。应有 `LINE_AMOUNT_MISMATCH` 和 `TOTAL_AMOUNT_MISMATCH`。 |

排查时从左到右查看执行记录。先确认有 `binary.invoice_pdf`，再查看 `$json.text`，接着确认 HTTP 节点返回 `choices[0].message.content`，最后检查 **Needs Review** 的输出分支。如果本地地址返回 `ERR_CONNECTION_REFUSED`，在 Docker Desktop 的 **Containers** 中启动已有的 n8n 容器，并确认端口映射包含主机端口 `5678`。如果 HTTP 节点出现 401，重新检查选中的 Header Auth Credential 和 `Bearer ` 前缀。

[Form Trigger 文档](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.formtrigger/) · [Form Ending 文档](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.form/) · [DeepSeek API 调用](https://api-docs.deepseek.com/) · [DeepSeek JSON 输出](https://api-docs.deepseek.com/guides/json_mode)

