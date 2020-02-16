### Gửi email khi có bình luận mới

```sql
INSERT INTO `nv4_vi_blog_config` (`config_name`, `config_value`) VALUES ('emailWhenComment', '0');
INSERT INTO `nv4_vi_blog_config` (`config_name`, `config_value`) VALUES ('emailWhenCommentList', '');
```

### Phát triển chức năng bài viết tức thời

**Các cấu hình**

```sql
INSERT INTO `nv4_vi_blog_config` (`config_name`, `config_value`) VALUES ('instantArticlesActive', '0');
INSERT INTO `nv4_vi_blog_config` (`config_name`, `config_value`) VALUES ('instantArticlesTemplate', 'default');
INSERT INTO `nv4_vi_blog_config` (`config_name`, `config_value`) VALUES ('instantArticlesHttpauth', '0');
INSERT INTO `nv4_vi_blog_config` (`config_name`, `config_value`) VALUES ('instantArticlesUsername', '');
INSERT INTO `nv4_vi_blog_config` (`config_name`, `config_value`) VALUES ('instantArticlesPassword', '');
INSERT INTO `nv4_vi_blog_config` (`config_name`, `config_value`) VALUES ('instantArticlesLivetime', '60');
INSERT INTO `nv4_vi_blog_config` (`config_name`, `config_value`) VALUES ('instantArticlesGettime', '120');
```

### Cấu hình hiển thị quảng cáo khi xem bài viết

```sql
INSERT INTO `nv4_vi_blog_config` (`config_name`, `config_value`) VALUES ('showAdsInDetailPage', '0');
```