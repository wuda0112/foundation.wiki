# item_core
|column name|definition|
|---|---|
|item_core_id|BIGINT UNSIGNED NOT NULL AUTO_INCREMENT|
|item_id|BIGINT UNSIGNED NOT NULL COMMENT 'item id'|
|type|TINYINT UNSIGNED NOT NULL COMMENT '商品类型 . 不同类型的商品, 保存到各自不同的表中. 参考 https://learnwoo.com/woocommerce-different-product-types/'|
|state|TINYINT UNSIGNED NOT NULL COMMENT '状态'|
|create_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP|
|create_user_id|BIGINT UNSIGNED NOT NULL|
|last_modify_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP|
|last_modify_user_id|BIGINT UNSIGNED NOT NULL|
|is_deleted|BIGINT UNSIGNED NOT NULL DEFAULT 0|

# item_category
|column name|definition|
|---|---|
|item_category_id|BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT 'identifier'|
|parent_item_category_id|BIGINT UNSIGNED NOT NULL COMMENT '父节点ID'|
|root_item_category_id|BIGINT UNSIGNED NOT NULL|
|store_id|BIGINT UNSIGNED NOT NULL COMMENT '所属店铺ID'|
|depth|TINYINT UNSIGNED NOT NULL COMMENT 'depth'|
|name|VARCHAR (45) NOT NULL COMMENT '分类名称'|
|description|VARCHAR (256) NULL COMMENT '描述'|
|create_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP|
|create_user_id|BIGINT UNSIGNED NOT NULL|
|last_modify_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP|
|last_modify_user_id|BIGINT UNSIGNED NOT NULL|
|is_deleted|BIGINT UNSIGNED NOT NULL DEFAULT 0|

# item_variation
|column name|definition|
|---|---|
|item_variation_id|BIGINT UNSIGNED NOT NULL AUTO_INCREMENT|
|item_id|BIGINT UNSIGNED NOT NULL|
|name|VARCHAR (45) NOT NULL DEFAULT '' COMMENT '规格名称。方便管理。'|
|state|TINYINT UNSIGNED NOT NULL COMMENT '状态'|
|create_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP|
|create_user_id|BIGINT UNSIGNED NOT NULL|
|last_modify_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP|
|last_modify_user_id|BIGINT UNSIGNED NOT NULL|
|is_deleted|BIGINT UNSIGNED NOT NULL DEFAULT 0|

# item_price
|column name|definition|
|---|---|
|item_price_id|BIGINT UNSIGNED NOT NULL COMMENT '主键'|
|item_id|BIGINT UNSIGNED NOT NULL|
|item_variation_id|BIGINT UNSIGNED NOT NULL DEFAULT 0|
|purchase_price|INT UNSIGNED NOT NULL COMMENT '购买价格。单位是分。定义很明确，就是用户购买商品时，实实在在支付的金额。\n价格种类可能很多，比如零售价，市场价等等，名词很多，但是这些价格不一定是用户最后\n实际支付的价格，而且在实际业务中很容易出现【如果是这个业务就拿Ａ价格作为购买价格，\n如果是那个业务又拿Ｂ价格作为购买价格】，是当我们认真思考会发现，不管怎么样，\n用户最终总是有一个支付的金额，这个字段就是保存这个价格。其他业务可能会有自身业务相关的购买价格，\n比如做活动时，通常叫活动价，但是换个思维，这个活动价也就是当前活动的购买价，\n因此在相关表中保存价格时名称必须和这个字段一样，避免名称太多，造成混乱。'|
|line_throuth_price|INT UNSIGNED NOT NULL COMMENT '划线价。单位是分。 定义很明确， 就是页面显示的那个划线后的价格， 价格种类可能很多，\n比如零售价，市场价等等，名词很多，但是这些价格哪一个是用于划线的呢？ 如果不明确定义， 就会出现\n【如果是这个业务就拿Ａ价格划线，如果是那个业务又拿Ｂ价格划线】，为了避免出现这些情况,在这里\n统一定义，其他业务可能会有自身业务相关的划线价格，比如做活动时，用于划线的价格可能叫做‘原价’，\n但是换个思维，这个\'原价\'也就是当前活动的划线价，因此在相关表中保存价格时名称必须和这个字段一样，\n避免名称太多，造成混乱。line through，来自于CSS中的划线样式。'|
|create_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP|
|create_user_id|BIGINT UNSIGNED NOT NULL|
|last_modify_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP|
|last_modify_user_id|BIGINT UNSIGNED NOT NULL|
|is_deleted|BIGINT UNSIGNED NOT NULL DEFAULT 0|

# item_description
|column name|definition|
|---|---|
|item_description_id|BIGINT UNSIGNED NOT NULL AUTO_INCREMENT|
|item_id|BIGINT UNSIGNED NOT NULL|
|item_variation_id|BIGINT UNSIGNED NOT NULL DEFAULT 0|
|content|MEDIUMTEXT NULL COMMENT '描述内容'|
|create_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP|
|create_user_id|BIGINT UNSIGNED NOT NULL|
|last_modify_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP|
|last_modify_user_id|BIGINT UNSIGNED NOT NULL|
|is_deleted|BIGINT UNSIGNED NOT NULL DEFAULT 0|

# item_general
|column name|definition|
|---|---|
|item_general_id|BIGINT UNSIGNED NOT NULL AUTO_INCREMENT|
|item_id|BIGINT UNSIGNED NOT NULL|
|name|VARCHAR (45) NOT NULL|
|create_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP|
|create_user_id|BIGINT UNSIGNED NOT NULL|
|last_modify_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP|
|last_modify_user_id|BIGINT UNSIGNED NOT NULL|
|is_deleted|BIGINT UNSIGNED NOT NULL DEFAULT 0|

# item_belongs_to_group
|column name|definition|
|---|---|
|id|BIGINT UNSIGNED NOT NULL AUTO_INCREMENT|
|item_id|BIGINT UNSIGNED NOT NULL|
|group_type|SMALLINT UNSIGNED NOT NULL COMMENT '组的类型，比如店铺是一种组'|
|group_identifier|BIGINT UNSIGNED NOT NULL COMMENT '组的identifier，比如当group_type为店铺时，则组的唯一标记就是店铺ID'|
|create_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP|
|create_user_id|BIGINT UNSIGNED NOT NULL|
|last_modify_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP|
|last_modify_user_id|BIGINT UNSIGNED NOT NULL|
|is_deleted|BIGINT UNSIGNED NOT NULL DEFAULT 0|

