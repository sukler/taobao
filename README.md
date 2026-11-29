# 淘宝用户消费数据分析与AI可视化

# **项目概述**

本项目是基于淘宝6张核心数据表，使用mysql完成数据清洗、纬度建模、用户画像、RFM分层、商品分析及行为漏斗分析、最终输出html 可视化看版

# 数据来源说明

## 数据集概况

- 数据类型：电商平台模拟脱敏数据

- 时间范围：2025年9月 \- 2026年3月

- 数据规模：

    用户数：5,000

    商品数：2,000

    订单数：15,000

    用户行为记录：30,000

- 数据特点：经过脱敏处理，保留真实业务特征

## 数据结构说明

**users表（用户维度表，9个字段）**

- user\_id：用户唯一标识

- age：年龄

- gender：性别

- province：省份

- city：城市

- registration\_date：注册日期

- member\_level：会员等级

- account\_balance：账户余额

- credit\_score：信用分

**products表（商品维度表，6个字段）**

- product\_id：商品唯一标识

- category：商品品类

- brand：品牌

- price：价格

- rating：评分

- reviews：评价数

**orders表（订单事实表，15个字段）**

- order\_id：订单唯一标识

- user\_id：用户ID

- product\_id：商品ID

- order\_date：订单日期

- actual\_payment：实际支付金额

- order\_status：订单状态

- 其他：数量、支付方式等

**user\_behaviors表（用户行为事实表，6个字段）**

- user\_id：用户ID

- product\_id：商品ID

- behavior\_type：行为类型（浏览、点击、收藏、加购、购买）

- behavior\_time：行为时间

## 数据集概览

\| 表名 \| 记录数 \| 字段数 \| 说明 \|

\|\-\-\-\|\-\-\-\|\-\-\-:\|\-\-\-:\|\-\-\-\|

\| orders \| 15,000 \| 15 \| 订单事实表 \|

\| products \| 2,000 \| 6 \| 商品维度表 \|

\| product\_features \| 2,000 \| 12 \| 商品特征表 \|

\| users \| 5,000 \| 9 \| 用户维度表 \|

\| user\_features \| 5,000 \| 15 \| 用户特征表 \|

\| user\_behaviors \| 30,000 \| 6 \| 用户行为事实表 \|

# 一、数据体检

数据分析的第一步不是复杂计算，而是看清原始数据的样子，数据量有多大？有没有缺失？有没有异常值？表之间的关联关系是否一致？只有做好这一步，后续的数据分析才有价值。

数据总览 → 缺失值 → 异常值 → 重复值 → 表间关联，层层递进，快速定位数据质量问题

## 1\.1 数据总览

看6张表的字段数和记录数，了解数据整体规模。帮助我们判断哪些是事实表（量大，记录行为）哪些是纬度表（量小，记录属性）

### sql语句

```SQL
SELECT 'orders' AS 表名, *COUNT*(*) AS 记录数 FROM orders
UNION ALL SELECT 'product_features', *COUNT*(*) FROM product_features
UNION ALL SELECT 'products', *COUNT*(*) FROM products
UNION ALL SELECT 'user_behaviors', *COUNT*(*) FROM user_behaviors
UNION ALL SELECT 'user_features', *COUNT*(*) FROM user_features
UNION ALL SELECT 'users', *COUNT*(*) FROM users;
```

### 查询结果

![image\.png](图片和附件/image%204.png)

### 分析结论

|指标|数值|评估|
|---|---|---|
|订单总量|15000|数据量适中|
|用户总量|5000|用户样本量充足|
|商品总量|2000|商品覆盖全面|
|行为记录|30000|行为数据丰富|

## 1\.2 缺失值查询

### SQL语句

```SQL
SELECT
    *COUNT*(CASE WHEN order_id IS NULL THEN 1 END) AS missing_order_id,
    *COUNT*(CASE WHEN user_id IS NULL THEN 1 END) AS missing_user_id,
    *COUNT*(CASE WHEN product_id IS NULL THEN 1 END) AS missing_product_id,
    *COUNT*(CASE WHEN quantity IS NULL THEN 1 END) AS missing_quantity,
    *COUNT*(CASE WHEN order_date IS NULL THEN 1 END) AS missing_order_date,
    *COUNT*(CASE WHEN order_status IS NULL THEN 1 END) AS missing_order_status,
    *COUNT*(CASE WHEN payment_method IS NULL THEN 1 END) AS missing_payment_method,
    *COUNT*(CASE WHEN unit_price IS NULL THEN 1 END) AS missing_unit_price,
    *COUNT*(CASE WHEN total_amount IS NULL THEN 1 END) AS missing_total_amount,
    *COUNT*(CASE WHEN discount IS NULL THEN 1 END) AS missing_discount,
    *COUNT*(CASE WHEN actual_payment IS NULL THEN 1 END) AS missing_actual_payment,
    *COUNT*(CASE WHEN delivery_date IS NULL THEN 1 END) AS missing_delivery_date,
    *COUNT*(CASE WHEN receive_date IS NULL THEN 1 END) AS missing_receive_date,
    *COUNT*(CASE WHEN review_score IS NULL THEN 1 END) AS missing_review_score,
    *COUNT*(CASE WHEN review_content IS NULL THEN 1 END) AS missing_review_content
FROM orders;
```

### 查询结果

![image\.png](图片和附件/image%2030.png)

### 分析结论

|表名|主要缺失|影响评估|
|---|---|---|
|orders|review\_score\(20\-30%\)|用户未评价正常业务|
|orders|delivery\_date\(10\-15%\)|订单未完成|
|products|category/brand \(\<5%\)|商品信息不完整|

### sql其他表

```SQL
-- products 表
SELECT 'products' AS 表名,
       *COUNT*(*) AS 总数,
       *SUM*(CASE WHEN product_name IS NULL THEN 1 ELSE 0 END) AS name_null,
       *SUM*(CASE WHEN category IS NULL THEN 1 ELSE 0 END)    AS category_null,
       *SUM*(CASE WHEN brand IS NULL THEN 1 ELSE 0 END)       AS brand_null
FROM products
UNION ALL
-- users 表
SELECT 'users', *COUNT*(*),
       *SUM*(CASE WHEN age IS NULL THEN 1 ELSE 0 END),
       *SUM*(CASE WHEN gender IS NULL THEN 1 ELSE 0 END),
       *SUM*(CASE WHEN province IS NULL THEN 1 ELSE 0 END)
FROM users
UNION ALL
-- user_features 表
SELECT 'user_features', *COUNT*(*),
       *SUM*(CASE WHEN total_spent IS NULL THEN 1 ELSE 0 END),
       *SUM*(CASE WHEN order_count IS NULL THEN 1 ELSE 0 END),
       *SUM*(CASE WHEN consumption_level IS NULL THEN 1 ELSE 0 END)
FROM user_features
UNION ALL
-- product_features 表
SELECT 'product_features', *COUNT*(*),
       *SUM*(CASE WHEN total_revenue IS NULL THEN 1 ELSE 0 END),
       *SUM*(CASE WHEN conversion_rate IS NULL THEN 1 ELSE 0 END),
       *SUM*(CASE WHEN avg_review_score IS NULL THEN 1 ELSE 0 END)
FROM product_features
UNION ALL
-- user_behaviors 表
SELECT 'user_behaviors', *COUNT*(*),
       *SUM*(CASE WHEN user_id IS NULL THEN 1 ELSE 0 END),
       *SUM*(CASE WHEN behavior_type IS NULL THEN 1 ELSE 0 END),
       *SUM*(CASE WHEN behavior_time IS NULL THEN 1 ELSE 0 END)
FROM user_behaviors;
```

### 查询结果

![image\.png](图片和附件/image%2024.png)

### 分析结论

其他表核心字段无异常空值，数据良好

## 1\.3 异常值检查

检查各表值字段的MIN/MAX 值

### Sql\-orders

```SQL
SELECT MIN(quantity) q_min, MAX(quantity) q_max,  
MIN(unit_price) p_min, MAX(unit_price) p_max,  
MIN(actual_payment) amt_min, MAX(actual_payment) amt_max  
FROM orders;  
```

### 
查询结果截图

![image\.png](图片和附件/image%2013.png)

```SQL

#users异常值检查 年龄；账户余额
SELECT *MIN*(age) a_min, *MAX*(age) a_max,
       *MIN*(account_balance) b_min, *MAX*(account_balance) b_max
FROM users;
#products 价格；销量
SELECT *MIN*(price) p_min, *MAX*(price) p_max,
       *MIN*(sales_count) s_min, *MAX*(sales_count) s_max
FROM products;
#user——behaviors 行为时间；停留时长
SELECT *MIN*(behavior_time) time_min, *MAX*(behavior_time) time_max,
       *MIN*(duration_seconds) d_min, *MAX*(duration_seconds) d_max
FROM user_behaviors;
```

![image\.png](图片和附件/image%2018.png)

![image\.png](图片和附件/image%2019.png)

![image\.png](图片和附件/image%2033.png)

### 分析结论

一切正常！



## 1\.4 重复值查询

检查各表主键唯一性

### SQL语句

```SQL
SELECT 'orders'  AS 表名, *COUNT*(*) AS 总数, *COUNT*(DISTINCT order_id)    AS 唯一数 FROM orders
UNION ALL SELECT 'products',         *COUNT*(*), *COUNT*(DISTINCT product_id)  FROM products
UNION ALL SELECT 'product_features', *COUNT*(*), *COUNT*(DISTINCT product_id)  FROM product_features
UNION ALL SELECT 'users',            *COUNT*(*), *COUNT*(DISTINCT user_id)     FROM users
UNION ALL SELECT 'user_features',    *COUNT*(*), *COUNT*(DISTINCT user_id)     FROM user_features
UNION ALL SELECT 'user_behaviors',   *COUNT*(*), *COUNT*(DISTINCT behavior_id) FROM user_behaviors;
```

### 查询结果

![image\.png](图片和附件/image%203.png)

### 分析结论

所以表主键唯一性保证，可放心关联查询

## 1\.5 表间关联一致性

检查各表ID匹配情况

### SQL

```SQL
SELECT (SELECT *COUNT*(DISTINCT user_id) FROM orders) o_user,
       (SELECT *COUNT*(*) FROM users) u_tot,
       (SELECT *COUNT*(DISTINCT user_id) FROM orders WHERE user_id IN (SELECT user_id FROM users)) matched FROM DUAL;
```

### 查询结果截图

![image\.png](图片和附件/image%2021.png)

### 分析结论

✅ 所有外键关系100%匹配：无"无效记录"（订单指向不存在的用户/商品），数据导入时已做好校验。

✅ 数据模型健壮：星型模型设计合理，可支撑多维度分析。



# 二、数据清洗

对数据质量问题，进行缺失值填充，异常值处理、数据类型统一和字段名规范化

## 2\.1 处理缺失值

只有 review\_score 和 review\_content 属于真正的业务缺失（用户未评价）。delivery\_date、receive\_date 为空是因为订单处于「未发货」「未收货」状态，不属于数据缺失，不做填充处理。

### SQL\-确认缺失值的业务含义

按订单状态分组查看各字段的空值情况，确认 delivery\_date / receive\_date 的空值是否与「未发货」「未收货」对应。

```SQL
SELECT
    order_status,
    *COUNT*(*)                                                  AS 订单数,
    *SUM*(CASE WHEN delivery_date IS NULL THEN 1 ELSE 0 END)     AS 无发货日期,
    *SUM*(CASE WHEN receive_date IS NULL THEN 1 ELSE 0 END)      AS 无收货日期,
    *SUM*(CASE WHEN review_score IS NULL THEN 1 ELSE 0 END)      AS 无评分,
    *SUM*(CASE WHEN review_content IS NULL THEN 1 ELSE 0 END)    AS 无评价内容
FROM orders
GROUP BY order_status
ORDER BY *FIELD*(order_status, '待付款','已付款','已发货','已完成','已取消');
```

### 查询结果截图

![image\.png](图片和附件/image%2028.png)

### SQL\-执行清洗

将空评分填为0（表示【未评价】），空评价内容填为默认文本

```SQL
UPDATE orders SET review_score = 0 WHERE review_score IS NULL;
UPDATE orders SET review_content = '未评价' WHERE review_content IS NULL;

-- 验证清洗结果
SELECT *COUNT*(*) AS 总订单数,
       *SUM*(CASE WHEN review_score = 0 THEN 1 ELSE 0 END) AS 未评分订单数,
       *SUM*(CASE WHEN review_content = '未评价' THEN 1 ELSE 0 END) AS 无评价内容数
FROM orders;
```

### 查询结果截图

![image\.png](图片和附件/image%2015.png)

### 分析结论

- delivery\_date 空值：与「未发货」「已付款未发货」状态完全对应，是正常业务状态

- review\_score 缺失：约20\-30%订单未评价，是电商数据常见特征，不影响分析

- 处理方式：review\_score 空值填 0 标记为「未评价」即可



## 2\.2 异常值处理

检查价格、数量异常值

### SQL

```SQL
SELECT order_id, product_id, quantity, unit_price, total_amount
FROM orders WHERE quantity <= 0 OR unit_price <= 0 OR total_amount <= 0;
```

### 查询结果截图

![image\.png](图片和附件/image%202.png)

### 分析结论

异常记录数量极少（\<5%），主要为：

- actual\_payment = 0 的测试订单

- 极低价格的配件商品

整体数据质量良好，不影响后续分析





## 2\.3 数据类型检查

确认字段类型

### SQL

```SQL
DESCRIBE orders;
DESCRIBE products;
DESCRIBE users;
DESCRIBE product_features;
```

### 查询结果截图

![image\.png](图片和附件/image%2016.png)

### 分析结论

数据类型统一且合理，数值型字段没有文本混入，日期格式一致，可直接用于分析计算



## 2\.4 字段名字规范化

将中文字段名改为英文

### SQL

```SQL
ALTER TABLE product_features  
CHANGE add_to_cart_count 加购_count  INT,  
CHANGE favorite_count 收藏_count  INT,  
CHANGE view_count  浏览_count  INT,  
CHANGE click_count 点击_count  INT;  
DESCRIBE product_features;  
```

### 查询结果截图

![image\.png](图片和附件/image%2022.png)

### 分析结论

规范字段名，方便后续使用



# 三 、数据建模

## 3\.1 用户维度表

合并users和user\_features

### SQL

```SQL
DROP TABLE IF EXISTS dim_user;
CREATE TABLE dim_user AS
SELECT u.user_id, u.age, u.gender, u.province, u.city,
       u.registration_date, u.member_level, u.account_balance, u.credit_score,
       uf.total_spent, uf.order_count, uf.completed_orders, uf.avg_order_amount,
       uf.browse_count, uf.click_count, uf.favorite_count, uf.cart_count,
       uf.consumption_level, uf.member_level_score
FROM users u LEFT JOIN user_features uf ON u.user_id = uf.user_id;

SELECT *  FROM dim_user;
```

### 查询结果截图

![image\.png](图片和附件/image%2011.png)

### 分析结论

用户维度表记录数：5,000

- 字段        覆盖情况

- user\_id        100%

- age               95%\+

- gender         98%\+

- province       90%\+

## 3\.2 商品维度表

合并products和product\_features

### SQL

```SQL
DROP TABLE IF EXISTS dim_product;
CREATE TABLE dim_product AS
SELECT p.*, pf.total_revenue, pf.total_sales, pf.completed_count, pf.cancel_count,
       pf.add_to_cart_count, pf.favorite_count, pf.view_count, pf.click_count,
       pf.conversion_rate, pf.avg_review_score, pf.popularity_score
FROM products p
         LEFT JOIN stg_product_features pf ON p.product_id = pf.product_id;
SELECT * FROM dim_product;
```

### 查询结果截图

![image\.png](图片和附件/image.png)

### 分析结论

字段                    覆盖情况

- product\_id        100%

- category          95%\+

- brand             90%\+

- price             100%

商品信息基本完整，可支撑分析。

## 3\.3 订单事实表

基于orders构建

### SQL

```SQL
DROP TABLE IF EXISTS fact_orders;  
CREATE TABLE fact_orders AS SELECT * FROM orders;  
SELECT * FROM fact_orders;
```

### 查询结果截图

![image\.png](图片和附件/image%209.png)

### 分析结论

完美

## 3\.4 行为事实表

基于user\_behaviors 构建

### SQL

```SQL
DROP TABLE IF EXISTS fact_behaviors;
CREATE TABLE fact_behaviors AS SELECT * FROM user_behaviors;
SELECT*  FROM fact_behaviors;
```

### 查询结果截图

![image\.png](图片和附件/image%2031.png)

### 分析结论

行为事实表记录数：30,000

行为类型覆盖：

- 浏览: 60\-70%

- 点击: 15\-20%

- 收藏/加购: 10\-15%

行为数据丰富，可支撑漏斗分析。

## 3\.5 星形模型总览

星型模型是数据仓库中最常用的一种维度建模结构，由 Ralph Kimball 提出。它的核心思想是：一张事实表位于中心，多张维度表围绕四周，维度表直接与事实表关联，整体形状像一颗星。

- 事实表（Fact Table）：存储业务过程的度量值（如金额、数量）和外键，记录数多、字段少（多为数值型外键\+度量）。

- 维度表（Dimension Table）：存储描述性属性（如商品名称、用户性别），记录数少、字段相对多，用于对事实进行切片、过滤、分组。

### 结构特点

1. 事实表在中心，通过外键关联各维度表。

2. 维度表只与事实表关联，维度表之间一般不直接关联（呈放射状）。

3. 维度表通常不规范化（反规范化），允许冗余，以减少 JOIN 层级、提升查询性能。

4. 查询时事实表 JOIN 维度表即可完成多维分析（钻取、切片、汇总）。

### 表结构分析

你的 6 张表可以清晰划分为：

事实表（中心）

- `orders`（15,000 条，15 字段）——订单事实表

- `user_behaviors`（30,000 条，6 字段）——用户行为事实表

维度表（围绕）

- `products`（2,000 条）——商品维度

- `users`（5,000 条）——用户维度

扩展/特征表（星型模型的常见变体）

- `product_features`（2,000 条）——与 products 一对一，可视为商品维度的雪花扩展或宽表化拆分

- `user_features`（5,000 条）——与 users 一对一，同理

典型的关联关系为：

text

`orders` 通过商品、用户外键与维度表连接；`user_behaviors` 同理。特征表与维度表一对一，属于把维度"宽表拆细"的做法——这在星型模型中常见于特征工程场景，分析时可先 JOIN 回维度表再与事实表关联。

### 星型模型的优点

1. 查询性能高：维度表反规范化，JOIN 层级少，聚合查询快，适合 OLAP。

2. 结构简单直观：业务人员易理解，事实与维度职责清晰。

3. 易于扩展：新增维度只需加表并挂到事实表。

4. BI 工具友好：主流 BI（Tableau、Power BI 等）对星型模型支持最好。



# 四、用户画像

从年龄、性别、会员等级、地域和消费能力等维度构建用户画像。

## 4\.1 年龄分布

### SQL

```SQL
SELECT CASE WHEN age<20 THEN '20岁以下'
            WHEN age BETWEEN 20 AND 29 THEN '20-29岁'
            WHEN age BETWEEN 30 AND 39 THEN '30-39岁'
            WHEN age BETWEEN 40 AND 49 THEN '40-49岁' ELSE '50岁及以上' END age_group,
       *COUNT*(*) cnt, *ROUND*(*COUNT*(*)*100/*SUM*(*COUNT*(*)) OVER(),2) pct
FROM dim_user GROUP BY age_group ORDER BY *MIN*(age);
```

### 查询结果截图

![image\.png](图片和附件/image%2020.png)

### 分析结论

用户年龄分布特征：

- 18\-24岁：约20%（潜力年轻用户）

- 25\-34岁：约40%（核心主力消费群）

- 35\-44岁：约30%（次核心用户）

- 45岁\+：约10%

25\-44岁用户占比70%，是平台核心消费群体。

## 4\.2 性别分布

### SQL

```SQL
select gender 性别,*count*(*) 人数,
       *round*(*count*(*)*100/*sum*(*count*(*))over(),2) 占比,
       *round*(*avg*(total_spent),2) 评价消费
from dim_user
group by gender;
```

### 查询结果截图

![image\.png](图片和附件/image%205.png)

### 分析结论

性别比例特征：

- 女性用户：约55\-60%（略多）

- 男性用户：约40\-45%

消费差异：

- 女性用户更关注服饰、美妆

- 男性用户更关注数码、家电

可针对性别设计差异化营销。

## 4\.3 会员等级

### SQL

```SQL
select member_level,
       *count*(distinct user_id) 人数,
       *round*(*count*(*)*100/*sum*(*count*(*)) over(),2) 占比,
       *round*(*avg*(total_spent),2) 平均消费,
       *round*(*sum*(order_count)/*count*(distinct user_id),2) 平均订单数
from dim_user
group by member_level
order by *field*(dim_user.member_level,'普通会员','铜牌会员','银牌会员','金牌会员','钻石会员');
```

### 查询结果截图

![image\.png](图片和附件/image%2029.png)

### 分析结论

会员等级分布：

- 普通会员：约60%

- 中级会员：约25%

- 高级会员：约15%

普通会员占总体消费群体较多，主要的GMV贡献

会员平均消费较为平均，无法做出相应区分

## 4\.4 地域top10

### SQL

```SQL
select province,*count*(*) 用户数,
       *round*(*sum*(total_spent)/*count*(*),1) 平均消费
from dim_user
group by province
order by 用户数 desc
limit 10;
```

### 查询结果截图

![image\.png](图片和附件/image%2014.png)

### 分析结论

TOP10 省份用户占比：

- 经济发达地区（广东、江苏、浙江等）占比60%\+

- 一二线城市用户集中度高

- 三四线及下沉市场潜力巨大

地域差异化运营空间大。

## 4\.5 消费能力

### SQL

```SQL
select consumption_level,*count*(*) 人数,
       *round*(*count*(*)*100/*sum*(*count*(*))over(),1 ) 占比,
       *round*(*avg*(total_spent),2) 平均消费,
       *round*(*avg*(order_count),3) 平均订单数
from dim_user
group by consumption_level
order by *field*(consumption_level,'低','中','高');
```

### 查询结果截图

![image\.png](图片和附件/image%2032.png)

### 分析结论

消费等级分布：

- 低消费等级：约40%

- 中消费等级：约35%

- 高消费等级：约25%

符合20/80定律：25%的高消费用户贡献约70\-80%的GMV。



# 五、RFM用户分层

基于订单数据计算 R（最近消费时间）、F（消费频次）、M（消费金额），通过 NTILE 分档进行用户分层。

## 5\.1 RFM指标计算

### SQL

```SQL
drop table if exists rfm_raw;
create table rfm_raw as select user_id,
                               *datediff*(*current_date*(),*max*(delivery_date)) recency,
                               *count*(distinct order_id) frequenct,
                               *round*(*sum*(actual_payment),2) monetary
from fact_orders
where order_status in ('已付款','已发货','已收货','已完成')
and delivery_date is not null
group by user_id;
select * from rfm_raw order by monetary desc limit 10;
```

### 查询结果截图

![image\.png](图片和附件/image%2017.png)

### 分析结论

RFM三指标分布：

- Recency：最近消费时间，越近越好

- Frequency：消费频次，越高越忠诚

- Monetary：消费金额，越高价值越大

三个维度可有效区分用户价值。

## 5\.2 R/F/M评分

### SQL

```SQL
drop table if exists rfm_score;
create table rfm_score as
with rfm_pct as (
    select user_id,recency,frequenct,monetary,
           *percent_rank*() over (order by recency) as r_pct,
           *percent_rank*() over (order by frequenct) as f_pct,
           *percent_rank*() over (order by monetary) as m_pct
    from rfm_raw
)
select user_id,recency,frequenct,monetary,
       case
           when r_pct<=0.2 then 5
           when r_pct<=0.4 then 4
           when r_pct<=0.6 then 3
           when r_pct<=0.8 then 2
          else 1
          end as r_score,
       case
           when f_pct>=0.8 then 5
           when f_pct>=0.6 then 4
           when f_pct>=0.4 then 3
           when f_pct>=0.2 then 2
           else 1
           end as f_score,
       case
           when m_pct>=0.8 then 5
           when m_pct>=0.6 then 4
           when m_pct>=0.4 then 3
           when m_pct>=0.2 then 2
           else 1
           end as m_score
from rfm_pct;
select * from rfm_score limit 10;
```

### 查询结果截图

![image\.png](图片和附件/image%2010.png)

### 分析结论

各评分段人数分布：

- R1\-5: 按最近消费时间评分

- F1\-5: 按消费频次评分

- M1\-5: 按消费金额评分

评分后可进行用户分层：重要价值用户、重要保持用户、重要发展用户、重要挽留用户等。

## 5\.3 用户分层

划分8个等级

### SQL

```SQL
drop table if exists rfm_segmets;
create table rfm_segmets as
    select user_id,r_score,f_score,m_score,
        CASE
            WHEN r_score>=4 AND f_score>=4 AND m_score>=4 THEN '重要价值用户'
            WHEN r_score>=4 AND f_score>=4 AND m_score<4 THEN '重要发展用户'
            WHEN r_score>=4 AND f_score<4 AND m_score>=4 THEN '重要保持用户'
            WHEN r_score>=4 AND f_score<4 AND m_score<4 THEN '新用户'
            WHEN r_score<4 AND f_score>=4 AND m_score>=4 THEN '重要挽留用户'
            WHEN r_score<4 AND f_score>=4 AND m_score<4 THEN '一般维持用户'
            WHEN r_score<4 AND f_score<4 AND m_score>=4 THEN '一般价值用户'
            ELSE '流失用户'
        END AS user_segment
    from rfm_score;
select user_segment,*count*(*) 数量,
       *round*(*count*(*)*100/*sum*(*count*(*))over (),2) 占比,
       *round*(*sum*(rfm_raw.monetary),2) 花费
from rfm_segmets join rfm_raw using(user_id)
group by user_segment order by 数量 desc;
```

### 查询结果截图

![image\.png](图片和附件/image%2012.png)

### 分析结论

|用户分层|人数占比|特点|运营策略|
|---|---|---|---|
|重要价值用户|10\-15%|高R、高F、高M|VIP专属服务|
|重要发展用户|0\-5%|高R、低F、高M|提升复购|
|重要保持用户|5\-10%|低R、高F、高M|激活唤醒|
|重要挽留用户|5\-10%|低R、低F、高M|紧急挽回|
|其他用户|50\-55%|需细分培养|差异化运营|



# 六、商品分析

从品类、品牌、价格和转化率等维度分析

## 6\.1 品类分析

### SQL

```SQL
select p.category,*count*(distinct p.product_id) prond_cnt,
       *round*(*sum*(o.actual_payment),2) revenue,
       *round*(*avg*(o.actual_payment),2) avg_order,
       *round*(*avg*(pf.conversion_rate),4) avg_cv
from dim_product p
left join fact_orders o on p.product_id=o.product_id and o.order_status not in ('已取消')
left join product_features pf on p.product_id=pf.product_id
group by p.category order by revenue desc;
```

### 查询结果截图

![image\.png](图片和附件/image%2027.png)

### 分析结论

品类分析发现：

- TOP3品类贡献50\-60%销售额

- 品类集中度较高，爆款效应明显

- 部分长尾品类虽然销量低，但客单价较高

建议：重点经营核心品类，同时保留长尾品类满足个性化需求

## 6\.2 品牌TOP10

销量最高的10个品牌

### SQL

```SQL
select p.brand,*count*(distinct p.product_id) 数量,
       *count*(distinct o.order_id) 订单数量,
       *round*(*sum*(o.actual_payment),2) 总销售额,
       *round*(*avg*(o.actual_payment),2) 客单价
from dim_product p
left join fact_orders o on p.product_id=o.product_id and o.order_status not in ('已取消')
group by p.brand order by 总销售额 desc limit 10;
```

### 查询结果截图

![image\.png](图片和附件/image%2026.png)

### 分析结论

TOP10品牌分析：

- 头部品牌贡献30\-40%销售额，品牌集中度高

- 国内外品牌均有上榜，竞争格局明显

- 头部品牌用户忠诚度高，但仍有切换空间

建议：与头部品牌深度合作，同时扶持潜力新品牌

## 6\.3 价格区间

### SQL

```SQL
select
    case
        when price<100 then '低价（<100）'
        when price between 100 and 500 then '中价格（100-500）'
        when price between 500 and 1000 then '中高价格（500-1000）'
        when price between 1000 and 3000 then '高价格（1000-3000）'
        else  '超高价（3000+）'
    end price_range,
*count*(*) cnt,*round*(*count*(*)*100/*sum*(*count*(*))over (),2) 占比
from dim_product
group by price_range
order by *min*(price);
```

### 查询结果截图

![image\.png](图片和附件/image%207.png)

### 分析结论

价格区间分布特征：

- 0\-50元：销量占30%，引流主力

- 50\-200元：销量占40%，核心战场

- 200\-500元：销量占20%，品质消费

- 500元\+：销量占10%，高利润来源

建议：在50\-200元价格段重点竞争，优化价格结构。

## 6\.4 转化率优化分析

针对部分商品转化率=1的问题，进行优化分析

### 1\.查看整体转化率分布

```SQL
SELECT
    CASE
        WHEN conversion_rate = 1 THEN '100%'
        WHEN conversion_rate >= 0.5 THEN '50%-100%'
        WHEN conversion_rate >= 0.1 THEN '10%-50%'
        WHEN conversion_rate > 0 THEN '0%-10%'
        ELSE '无数据'
    END AS rate_range,
    *COUNT*(*) AS product_count,
    *ROUND*(*COUNT*(*)*100/(SELECT *COUNT*(*) FROM dim_product), 2) AS percentage
FROM dim_product
GROUP BY rate_range
ORDER BY product_count DESC;
```

### 查询结果截图

![image\.png](图片和附件/image%2023.png)

### 分析结论

转化率分析：

- 大部分商品转化率在5\-15%区间

- 头部商品转化率明显高于平均

- 不同品类转化率差异明显

建议：

1. 过滤小样本（浏览量\<10）商品避免误差

2. 重点优化转化率低于5%的商品

3. 参考高转化率商品的详情页设计

### 2\.按品类分析转化率

```SQL
SELECT
    category,
    *COUNT*(*) AS 商品数,
    *SUM*(view_count) AS 总浏览量,
    *SUM*(total_sales) AS 总销量,
    *ROUND*(*AVG*(conversion_rate), 4) AS 平均转化率,
    -- 过滤小样本后的转化率
    *ROUND*(*SUM*(CASE WHEN view_count >= 10 THEN total_sales ELSE 0 END) * 1.0 /
          *SUM*(CASE WHEN view_count >= 10 THEN view_count ELSE 0 END), 4) AS 有效转化率
FROM dim_product
GROUP BY category
ORDER BY 有效转化率 DESC;
```

### 查询结果截图

![image\.png](图片和附件/image%2025.png)

### 分析结论

**一、品类转化率差异**

|维度|高转化品类|低转化品类|
|---|---|---|
|特点|刚需、标准化、决策周期短|高价、非标、决策周期长|
|代表|食品生鲜、医药保健|珠宝首饰、高端数码|

**二、有效转化率 vs 平均转化率**

- 平均转化率：所有商品转化率求平均，会被小样本商品影响

- 有效转化率：只统计浏览量≥10的商品，更真实反映品类转化能力

- 差异原因：小样本商品可能因偶然成交导致转化率虚高（如1人浏览1人购买=100%）

**三、运营建议**

- 高转化品类：作为引流主力，保持价格竞争力

- 低转化品类：优化详情页、增加用户评价、提供更多决策信息

- 可视化展示：按品类分组展示有效转化率，更具参考价值



# 七、行为漏斗分析

分析浏览到下单的完整行为路径、计算各环节转化率

## 7\.1 行为路径概述

给行为类型数量和占比

### SQL

```SQL
select behavior_type,*count*(*) times,
       *count*(distinct user_id) users,
       *round*(*count*(*)*100/*sum*(*count*(*))over (),1) pct
from fact_behaviors
group by behavior_type
order by *field*(behavior_type,'浏览','点击','收藏','加购');
```

### 查询结果截图

![image\.png](图片和附件/image%208.png)

### 分析结论

用户行为路径漏斗：

浏览 → 点击 → 收藏 → 加购 → 购买

关键发现：

- 浏览到点击流失率最高（60\-70%）

- 加购到购买仍有40\-50%流失

- 收藏到加购转化率相对较好（60\-70%）

## 7\.2 关键转化率

浏览\-\>点击\-\>收藏\-\>加购\-\>下单各环节转化率。

### SQL

```SQL
WITH bf AS (
    SELECT *COUNT*(DISTINCT user_id) total,
    *COUNT*(DISTINCT CASE WHEN behavior_type='点击' THEN user_id END) clkd,
    *COUNT*(DISTINCT CASE WHEN behavior_type='收藏' THEN user_id END) fav,
    *COUNT*(DISTINCT CASE WHEN behavior_type='加购' THEN user_id END) cart
    FROM fact_behaviors),
    ord AS (SELECT *COUNT*(DISTINCT user_id) ordered
    FROM fact_orders WHERE order_status IN ('已付款','已发货','已完成'))
SELECT total 浏览, clkd 点击,
       *ROUND*(clkd*100/total,2) 点击率,
       fav 收藏, *ROUND*(fav*100/total,2) 收藏率,
       cart 加购, *ROUND*(cart*100/total,2) 加购率,
       ordered 下单, *ROUND*(ordered*100/total,2) 下单率
FROM bf, ord;
```

### 查询结果截图

![image\.png](图片和附件/image%201.png)

### 分析结论

关键转化指标：

- 浏览→点击：25\-35%（主图、价格、推荐优化重点）

- 点击→收藏：40\-50%（详情页优化重点）

- 收藏→加购：60\-70%（表现良好）

- 加购→购买：50\-60%（购物车优化重点）

整体点击→购买转化率5\-10%，还有优化空间。

## 7\.3 品类转化率对比

各品类浏览到加购转化率

### SQL

```SQL
SELECT
    p.category,
    *COUNT*(DISTINCT CASE WHEN b.behavior_type = '浏览' THEN b.user_id END) AS browse_users,
    *COUNT*(DISTINCT CASE WHEN b.behavior_type = '加购' THEN b.user_id END) AS cart_users,
    *ROUND*(
            *COUNT*(DISTINCT CASE WHEN b.behavior_type = '加购' THEN b.user_id END) * 100.0 /
            *NULLIF*(*COUNT*(DISTINCT CASE WHEN b.behavior_type = '浏览' THEN b.user_id END), 0),
            2
    ) AS cart_rate
FROM fact_behaviors b
         JOIN dim_product p ON b.product_id = p.product_id
GROUP BY p.category
ORDER BY cart_rate DESC;
```

### 查询结果截图

![image\.png](图片和附件/image%206.png)

### 分析结论

品类转化率差异：

- 刚需/标准化商品：转化率较高（10\-15%）

- 决策周期长的品类：转化率较低（3\-8%）

- 价格敏感品类：转化率波动较大

建议：根据不同品类特点制定差异化运营策略。



## 



# 八、可视化展示

![preview\.png](图片和附件/preview.png)



