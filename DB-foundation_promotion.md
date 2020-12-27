# promotion_basic
|column name|definition|
|---|---|
|promotion_id|BIGINT UNSIGNED NOT NULL|
|user_id|BIGINT UNSIGNED NOT NULL|
|name|VARCHAR (45) NOT NULL COMMENT '活动名称'|
|type|MEDIUMINT NOT NULL COMMENT '活动类型。\n1比如：groupon\n1比如： money-off'|
|state|TINYINT NOT NULL COMMENT '活动状态'|
|start_time|DATETIME NOT NULL COMMENT '活动开始时间'|
|end_time|DATETIME NOT NULL COMMENT '活动结束时间'|
|create_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP|
|create_user_id|BIGINT UNSIGNED NOT NULL|
|last_modify_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP|
|last_modify_user_id|BIGINT UNSIGNED NOT NULL|
|is_deleted|BIGINT UNSIGNED NOT NULL DEFAULT 0|

# groupon
|column name|definition|
|---|---|
|promotion_id|BIGINT UNSIGNED NOT NULL COMMENT 'promotion id'|
|user_id|BIGINT UNSIGNED NOT NULL COMMENT '用户ID'|
|create_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP|
|create_user_id|BIGINT UNSIGNED NOT NULL|
|last_modify_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP|
|last_modify_user_id|BIGINT UNSIGNED NOT NULL|
|is_deleted|BIGINT UNSIGNED NOT NULL DEFAULT 0|

# money_off
|column name|definition|
|---|---|
|promotion_id|BIGINT UNSIGNED NOT NULL COMMENT 'fk promotion id'|
|user_id|BIGINT UNSIGNED NOT NULL COMMENT 'fk user id'|
|create_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP|
|create_user_id|BIGINT UNSIGNED NOT NULL|
|last_modify_time|DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP|
|last_modify_user_id|BIGINT UNSIGNED NOT NULL|
|is_deleted|BIGINT UNSIGNED NOT NULL DEFAULT 0|

