# 双子 Customer 360 批量看板 API

- 方法：POST
- 地址：`https://duo.paigod.work/api/crm/customer-statistics/dashboards/query`
- 用途：分页查询当前用户可见客户的 Customer 360 看板数据。
- 鉴权方式（二选一）：
  - Permission JWT：`Authorization: Bearer <token>`
  - Access Key：`X-Duo-Access-Key: <AK>`
- 权限点：`crm.api.customer_statistics_dashboards_query`
- 请求类型：`application/json`
- AK 与所属用户绑定，数据范围与该用户登录后的 CRM 角色和数据权限一致。使用 AK 调用时无需再传 Authorization，请求参数、响应结构和分页规则与 JWT 调用完全一致。

> ⚠️ 本文件不包含任何人的 AK / token。使用者请在自己浏览器里填写本人的 Access Key（见 README-使用前必读.md）。

## 请求参数

| 参数 | 必填 | 类型 | 说明 |
|---|---|---|---|
| keyword | 否 | string | 按客户名称、TID、UUID 模糊查询，最长 128 字符。不传表示全部可见客户。 |
| window_days | 否 | integer | 时间窗口，只能是 1、7、30，默认 1。 |
| cursor | 否 | string | 上一页返回的 `data.next_cursor`，用于获取下一页。 |

时间口径：
- window_days=1：昨天 00:00–24:00，返回昨天的小时级消费明细。
- window_days=7：截止昨天的近 7 天，返回逐日数据。
- window_days=30：截止昨天的近 30 天，返回逐日数据。

## 调用示例

```bash
# Access Key（AK 由使用者本人提供）
curl -X POST 'https://duo.paigod.work/api/crm/customer-statistics/dashboards/query' \
  -H 'X-Duo-Access-Key: <你的 AK>' \
  -H 'Content-Type: application/json' \
  -d '{"keyword":"快手","window_days":7}'

# Permission JWT
curl -X POST 'https://duo.paigod.work/api/crm/customer-statistics/dashboards/query' \
  -H 'Authorization: Bearer <token>' \
  -H 'Content-Type: application/json' \
  -d '{}'

# 翻页：把上一页的 data.next_cursor 传回 cursor；续页时 keyword / window_days 需与第一页一致（游标有效期 30 分钟，绑定当前用户、keyword 和 window_days）
curl -X POST 'https://duo.paigod.work/api/crm/customer-statistics/dashboards/query' \
  -H 'X-Duo-Access-Key: <你的 AK>' \
  -H 'Content-Type: application/json' \
  -d '{"cursor":"<data.next_cursor>"}'
```

## 响应字段

外层：`code`（OK 表示成功）、`message`、`data`。

`data`：`generated_at`（RFC3339）、`timezone`（固定 Asia/Shanghai）、`business_date`（昨天，YYYY-MM-DD）、`window_days`、`total_customers`、`next_cursor`（为空表示没有更多）、`items`（每页最多 10 个客户）。

`items[]`：`customer`（客户基本信息）、`accounts`（关联平台账号）、`overview`、`profile`、`finance`、`vouchers`、`balance_alert`、`monthly_bills`、`consumption`、`sales_margin`、`modules`。

常用嵌套字段：

| 对象 | 字段 |
|---|---|
| customer | customer_id、customer_name、tid、owner_name、csm_name、owner_region、actual_level、predicted_level |
| accounts[] | uuid、platform、nickname、status、account_status、currency |
| finance | user_balance_yuan、credit_yuan、invoiceable_amount_yuan、voucher_balance_yuan、usd_converted_from_yuan |
| consumption | window_days、start_date、end_date、coverage_start、coverage_end、status、current_discounts、current_redline、models、daily_points、hourly_points |
| consumption.models[] | model_name、has_consumption、consumption_yuan、origin_yuan、redline_yuan、share、current_discount_rate、current_redline_rate、current_margin_rate |
| sales_margin | window_days、start_date、end_date、coverage_start、coverage_end、status、summary、days、models、breach_cause |
| sales_margin.summary | day_count、net_revenue_yuan、redline_revenue_yuan、gross_profit_yuan、margin_rate、breach_day_count、losing_model_count、losing_amount_yuan |

金额字段均为「元」的十进制字符串；比率字段为比例字符串，例如 `0.8000` 表示 80%。

## 与 PoC 平台的关系

- 本包**不带任何客户数据**：`index.html` / `index_online.html` 里的 `const DATA = []` 是空的，需要使用者本人用上面的接口拉取后写入（`keyword` 可用于按客户名筛，`window_days` 选 7 或 30）。
- 对外版 `index_online.html` 的「查询」会读取浏览器 localStorage 里的 `poc_duo_ak`（在「访问前设置」里填的双子 Access Key），调用上面的接口拉取该客户的实时数据；未配置 Key 或接口失败时不调用。
- 页面右上角「↻ 更新」复制的指令是给 AI 助手用的：让它用本人的 AK 调该接口，再把结果写回本目录的 `DATA` 数组。
