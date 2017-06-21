# Thêm cấu hình responsive media

```sql
INSERT INTO `nv4_vi_blog_config` (`config_name`, `config_value`) VALUES ('initMediaWidth', '960');
INSERT INTO `nv4_vi_blog_config` (`config_name`, `config_value`) VALUES ('initMediaResponsive', '1');
```

```sql
ALTER TABLE `nv4_vi_blog_rows` ADD `mediawidth` SMALLINT(4) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Chiều rộng media' AFTER `mediaheight`;
ALTER TABLE `nv4_vi_blog_rows` ADD `mediaresponsive` TINYINT(1) UNSIGNED NOT NULL DEFAULT '0' COMMENT 'Responsive hay không' AFTER `mediawidth`;
```