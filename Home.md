[赛事主页](http://tianchi.aliyun.com)

[赛题思路](https://github.com/BUPT-768/tianchi_project/wiki/%E8%B5%9B%E9%A2%98%E6%80%9D%E8%B7%AF)

**预测结果：大概买了500个物品**

### 数据说明

- 用户(distinct user_id): 10000

- 物品(distinct item_id): 2914411

- 用户浏览行为(count(*)): 12312543`

- 物品种类(distinct item_category): 8898

- train_item物品(distinct item_id): 445623

### 数据预处理结果

- 平均每个用户产生浏览行为1231条

- 根据用户的浏览物品数所得分析结果

    `count    10000.000000`

    `mean       471.900200`

    `std        607.096113`

    `median     287.000000`

    `min          1.000000`

    `25%        124.000000`

    `50%        287.000000`

    `75%        592.000000`

    `max      14368.000000`

- 有购买行为的用户: 8867

- 行为丰富的用户：2377 (有购买行为，浏览物品数大于600)

- 12月19日之前所有用户的购买行为数：120236

- 12月19日之前所有被购买过的商品数（distinct item_id）：93397

***

train代表训练集(前20天)，test代表测试集(后10天）

- train_user_category: 用户i对品类j的操作矩阵，元素是操作(1,2,3,4)的加权平均值

- train_good_category: 商品i和品类j的对应关系矩阵，元素是1（属于）或0（不属于）

- train_R: 用户i对品类j的关系矩阵，元素是1（有操作）或0（无操作）

- test_user_category: 用户i对品类j的操作矩阵，元素是操作(1,2,3,4)的加权平均值

- test_good_category: 商品i和品类j的对应关系矩阵，元素是1（属于）或0（不属于）

- test_R: 用户i对品类j的关系矩阵，元素是1（有操作）或0（无操作）