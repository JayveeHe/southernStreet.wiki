[赛事主页](http://tianchi.aliyun.com)

### 数据说明

`用户(distinct user_id): 10000`

`物品(distinct item_id): 2914411`

`物品种类(distinct item_category): 8898`

`train_item物品(distinct item_id): 445623`

### 数据预处理结果

train代表训练集(前20天)，test代表测试集(后10天）

`train_user_category: 用户i对品类j的操作矩阵，元素是操作(1,2,3,4)的加权平均值`

`train_good_category: 商品i和品类j的对应关系矩阵，元素是1（属于）或0（不属于）`

`train_R: 用户i对品类j的关系矩阵，元素是1（有操作）或0（无操作）`

`test_user_category: 用户i对品类j的操作矩阵，元素是操作(1,2,3,4)的加权平均值`

`test_good_category: 商品i和品类j的对应关系矩阵，元素是1（属于）或0（不属于）`

`test_R: 用户i对品类j的关系矩阵，元素是1（有操作）或0（无操作）`