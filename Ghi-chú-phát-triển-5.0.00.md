### Thêm cấu hình ảnh mặc định

```sql
INSERT INTO `nv5_vi_blog_config` (`config_name`, `config_value`) VALUES ('defaultPostImage', '');
```


### Hỗ trợ IP 6

```
ALTER TABLE `nv5_vi_blog_newsletters` CHANGE `regip` `regip` VARCHAR(45) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '' COMMENT 'IP đã đăng ký';
```

### Thay đổi quản lý chuyên mục

```sql
ALTER TABLE `nv5_vi_blog_categories` ADD `image` VARCHAR(250) NOT NULL DEFAULT '' COMMENT 'Ảnh chuyên mục' AFTER `alias`;
ALTER TABLE `nv5_vi_blog_categories` CHANGE `weight` `weight_level` MEDIUMINT(8) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Thứ tự trong một cấp';
ALTER TABLE `nv5_vi_blog_categories` ADD weight_all mediumint(8) unsigned NOT NULL DEFAULT '0' COMMENT 'Thứ tự toàn bộ' AFTER `weight_level`;
ALTER TABLE `nv5_vi_blog_categories` ADD cat_level tinyint(1) unsigned NOT NULL DEFAULT '1' COMMENT 'Cấp, bắt đầu từ 1' AFTER `numposts`;
ALTER TABLE `nv5_vi_blog_categories`
ADD subcat_num tinyint(1) unsigned NOT NULL DEFAULT '0' COMMENT 'Số chuyên mục con' AFTER `weight_all`,
ADD subcat_ids varchar(250) NOT NULL DEFAULT '' COMMENT 'ID các chuyên mục con, cách nhau dấu phảy' AFTER `subcat_num`;
ALTER TABLE `nv5_vi_blog_categories` DROP `numsubs`;
ALTER TABLE `nv5_vi_blog_categories` ADD show_block tinyint(1) unsigned NOT NULL DEFAULT '1' COMMENT '1: Hiển thị trên block, 0: Không hiển thị trên block' AFTER `status`;
```

### Chế độ viết bài

```sql
ALTER TABLE `nv5_vi_blog_rows` ADD `post_mode` VARCHAR(10) NOT NULL DEFAULT 'editor' COMMENT 'Chế độ viết bài' AFTER `status`, ADD INDEX `post_mode` (`post_mode`);
INSERT INTO `nv5_vi_blog_config` (`config_name`, `config_value`) VALUES ('postingMode', 'editor');
ALTER TABLE `nv5_vi_blog_rows_detail` ADD `markdown_text` LONGTEXT NOT NULL COMMENT 'Nội dung dạng Markdown' AFTER `bodyhtml`;
```

### Thay đổi bảng dữ liệu

- Đổi bảng `_data_1` thành `_rows_detail` nếu có _data_2, _data_3 ... thì merge nó vào thành 1 bảng
- Chuyển nó sang InnoDB
- Đánh PARTITION 

```sql
ALTER TABLE `nv5_vi_blog_rows_detail` PARTITION BY RANGE (id) PARTITIONS 10 ( 
    PARTITION p0 VALUES LESS THAN (100000) ENGINE = InnoDB, 
    PARTITION p1 VALUES LESS THAN (200000) ENGINE = InnoDB, 
    PARTITION p2 VALUES LESS THAN (300000) ENGINE = InnoDB, 
    PARTITION p3 VALUES LESS THAN (400000) ENGINE = InnoDB, 
    PARTITION p4 VALUES LESS THAN (500000) ENGINE = InnoDB, 
    PARTITION p5 VALUES LESS THAN (600000) ENGINE = InnoDB, 
    PARTITION p6 VALUES LESS THAN (700000) ENGINE = InnoDB, 
    PARTITION p7 VALUES LESS THAN (800000) ENGINE = InnoDB, 
    PARTITION p8 VALUES LESS THAN (900000) ENGINE = InnoDB, 
    PARTITION p9 VALUES LESS THAN (1000000) ENGINE = InnoDB
);
```
