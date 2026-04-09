# 风控异常用户检测系统 - 模拟数据集

## 项目简介

本项目为电商平台风控异常用户检测系统提供模拟测试数据，包含正常用户行为和多种异常模式（批量注册、卖家欺诈、机器下单），可用于风控算法开发、异常检测模型训练和数据分析练习。

---

## 数据表结构

### 1. 用户账号注册表 (`user_registration.csv`)

| 字段名 | 类型 | 说明 |
|--------|------|------|
| user_id | string | 用户唯一ID |
| register_time | datetime | 注册时间 |
| register_ip | string | 注册IP地址 |
| device_id | string | 设备指纹 |
| phone | string | 手机号 |
| email | string | 邮箱 |
| real_name_status | string | 实名状态（已实名/未实名） |
| region | string | 地区 |
| channel | string | 注册渠道（APP/小程序/PC/H5） |
| user_type | string | 用户类型（新客/老客/沉默唤醒/VIP） |
| account_status | string | 账号状态（正常/受限/封禁） |

### 2. 用户交易表 (`user_transaction.csv`)

| 字段名 | 类型 | 说明 |
|--------|------|------|
| order_id | string | 订单唯一ID |
| user_id | string | 用户ID（关联注册表） |
| order_time | datetime | 下单时间 |
| product_id | string | 商品ID |
| category | string | 商品品类 |
| amount | float | 订单金额 |
| payment_method | string | 支付方式 |
| order_status | string | 订单状态 |
| quantity | int | 购买数量 |
| region | string | 收货地区 |
| is_refund | int | 是否退款（0/1） |
| refund_amount | float | 退款金额 |

### 3. 用户前端行为日志表 (`user_behavior_log.csv`)

| 字段名 | 类型 | 说明 |
|--------|------|------|
| log_id | string | 日志唯一ID |
| user_id | string | 用户ID（关联注册表） |
| behavior_type | string | 行为类型（浏览/搜索/加购/收藏/下单/支付/评价/分享） |
| page_url | string | 页面URL |
| action_time | datetime | 操作时间 |
| stay_duration_seconds | int | 停留时长（秒） |
| device_type | string | 设备类型（iOS/Android/Web） |
| ip_address | string | IP地址 |
| is_success | int | 操作是否成功（0/1） |

### 4. 用户举报投诉表 (`user_complaint.csv`)

| 字段名 | 类型 | 说明 |
|--------|------|------|
| complaint_id | string | 举报唯一ID |
| complainant_user_id | string | 举报人用户ID |
| reported_user_id | string | 被举报用户ID |
| reported_order_id | string | 举报关联订单ID |
| complaint_type | string | 举报类型 |
| complaint_time | datetime | 举报时间 |
| complaint_content | string | 举报内容描述 |
| is_established | int | 举报是否成立（0/1） |
| status | string | 处理状态（已处理/处理中/待审核） |

---

## 异常模式设计

### 1. 批量注册（~8%）

### 2. 卖家欺诈（~5%）

### 3. 机器下单（~7%）

---

## 数据量统计

| 数据表 | 记录数 |
|--------|--------|
| 用户账号注册表 | 1,000 |
| 用户交易表 | 3,352 |
| 用户前端行为日志表 | 24,957 |
| 用户举报投诉表 | 218 |

**时间范围**：2024-02-15 至 2024-03-15（30天）

---

## 使用方法

### 环境要求
- Python 3.9+
- pandas
- faker
- numpy

### 安装依赖
```bash
python3 -m venv venv
source venv/bin/activate
pip install pandas faker numpy
```

### 生成数据
```bash
python generate_data.py
```

生成的CSV文件将保存在 `data/` 目录下。

### 读取数据示例
```python
import pandas as pd

# 读取数据
user_df = pd.read_csv("data/user_registration.csv")
transaction_df = pd.read_csv("data/user_transaction.csv")
behavior_df = pd.read_csv("data/user_behavior_log.csv")
complaint_df = pd.read_csv("data/user_complaint.csv")

```

---

## 项目结构

```
ai-coding/
├── data/                          # 数据文件目录
│   ├── user_registration.csv      # 用户账号注册表
│   ├── user_transaction.csv       # 用户交易表
│   ├── user_behavior_log.csv      # 用户前端行为日志表
│   └── user_complaint.csv         # 用户举报投诉表
├── generate_data.py               # 数据生成脚本
├── requirements.txt               # 依赖清单
└── README.md                      # 项目说明文档
```

---

## 注意事项

1. 本数据集为**模拟生成**，仅供学习、开发和测试使用
2. 数据中的手机号、邮箱等个人信息均为**虚构**，不对应真实用户
4. 数据生成具有随机性，可通过设置随机种子确保结果可复现

---

## 许可证

MIT License

---

## 作者

shaw-xx513
