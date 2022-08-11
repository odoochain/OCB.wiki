```
numexpr.utils: NumExpr defaulting to 4 threads.

2022-08-09 22:03:37,786 3460 INFO odoo-dev odoo.addons.base.models.ir_cron: Job `Accrual Time Off: Updates the number of time off` done.
2022-08-09 22:03:37,788 3460 INFO odoo-dev odoo.addons.base.models.ir_cron: Starting job `Mail: Email Queue Manager`.
2022-08-09 22:03:37,881 3460 INFO odoo-dev odoo.addons.base.models.ir_cron: Job `Mail: Email Queue Manager` done.
2022-08-09 22:03:37,882 3460 INFO odoo-dev odoo.addons.base.models.ir_cron: Starting job `WeCom: Pull the global error code of WeCom.`.
2022-08-09 22:03:38,042 3460 INFO odoo-dev odoo.addons.wecom_api.models.wecom_server_api_error: Start pulling the global error code of WeCom.
2022-08-09 22:03:38,084 3460 INFO odoo-dev odoo.addons.base.models.ir_cron: Starting job `HR Presence: cron`.
2022-08-09 22:03:38,794 3460 WARNING odoo-dev odoo.addons.wecom_api.models.wecom_server_api_error: Failed to pull WeCom global error code, reason:'bool' object is not iterable
2022-08-09 22:03:38,796 3460 INFO odoo-dev odoo.addons.base.models.ir_cron: Job `WeCom: Pull the global error code of WeCom.` done.
2022-08-09 22:03:38,803 3460 INFO odoo-dev odoo.addons.base.models.ir_cron: Starting job `Fleet: Generate contracts costs based on costs frequency`.
2022-08-09 22:03:38,917 3460 INFO odoo-dev odoo.modules.registry: At least one model cache has been invalidated, signaling through the database.
2022-08-09 22:03:38,931 3460 INFO odoo-dev odoo.addons.base.models.ir_cron: Job `Fleet: Generate contracts costs based on costs frequency` done.

2022-08-09 22:03:40,416 3460 INFO odoo-dev odoo.addons.wecom_base.models.wecom_apps: Start getting app [基础应用/Attendances] token for company [海南贞人]
2022-08-09 22:03:40,419 3460 WARNING odoo-dev odoo.addons.wecom_api.tools.action: Wecom API error: -2, error name: Python Code Error, error message: can only concatenate str (not "bool") to str

odoo-dev odoo.addons.base.models.ir_cron: Starting job `Calendar: Event Reminder`.
2022-08-09 22:03:40,871 3460 INFO odoo-dev odoo.addons.base.models.ir_cron: Job `Calendar: Event Reminder` done.
2022-08-09 22:04:00,393 3460 ERROR odoo-dev InAppNotification: HTTPConnectionPool(host='192.168.1.139', port=8080): Max retries exceeded with url: /app_notification/send (Caused by ConnectTimeoutError(<urllib3.connection.HTTPConnection object at 0x00000207128B9090>, 'Connection to 192.168.1.139 timed out. (connect timeout=180)'))
2022-08-09 22:04:00,400 3460 INFO odoo-dev odoo.addons.base.models.ir_cron: Job `Emipro: Request In App Notification` done.
2022-08-11 00:45:33,050 31636 INFO odoo-dev odoo.addons.base.models.ir_cron: Starting job `SMS: SMS Queue Manager`.
2022-08-11 00:45:33,101 31636 INFO odoo-dev odoo.addons.base.models.ir_cron: Job `SMS: SMS Queue Manager` done.
2022-08-11 00:45:38,500 31636 INFO odoo-dev werkzeug: 127.0.0.1 - - [11/Aug/2022 00:45:38] "POST /longpolling/poll HTTP/1.1" 200 - 38 0.316 50.150
2022-08-11 00:45:39,123 31636 INFO odoo-dev werkzeug: 127.0.0.1 - - [11/Aug/2022 00:45:39] "POST /longpolling/poll HTTP/1.1" 200 - 9 0.009 50.027
2022-08-11 00:45:39,500 31636 INFO odoo-dev werkzeug: 127.0.0.1 - - [11/Aug/2022 00:45:39] "POST /web/dataset/call_kw/queue.job.batch/search_read HTTP/1.1" 200 - 13 0.014 0.031
2022-08-11 00:45:39,532 31636 INFO odoo-dev werkzeug: 127.0.0.1 - - [11/Aug/2022 00:45:39] "POST /longpolling/im_status HTTP/1.1" 200 - 21 0.040 0.032
2022-08-11 00:45:51,179 31636 ERROR odoo-dev InAppNotification: HTTPConnectionPool(host='192.168.1.139', port=8080): Max retries exceeded with url: /app_notification/send (Caused by ConnectTimeoutError(<urllib3.connection.HTTPConnection object at 0x000001D11DB5B8B0>, 'Connection to 192.168.1.139 timed out. (connect timeout=180)'))

```
### 第三个 
```
2022-08-10 04:53:05,269 15072 INFO odoo-dev odoo.schema: Keep unexpected index res_users_log_create_uid_index on table res_users_log
2022-08-10 04:53:05,269 15072 INFO odoo-dev odoo.schema: Keep unexpected index res_users_login_index on table res_users
2022-08-10 07:16:50,434 1624 INFO odoo-dev odoo.schema: Keep unexpected index blog_tag_category_id_index on table blog_tag_category
2022-08-10 07:12:21,546 1624 INFO odoo-dev odoo.schema: Keep unexpected index mail_message_subtype_id_index on table mail_message_subtype
```

解决：重复安装了两个addons，一个是hr_ap*,一个是hr_holidays.另外app_common中将login设置为index，修改后既可以

### 第四个 

```
2022-08-11 09:37:11,653 35688 INFO odoo-dev odoo.modules.registry: module common_connector_library: creating or updating database tables
2022-08-11 09:37:12,157 35688 ERROR odoo-dev odoo.sql_db: bad query: ALTER TABLE "product_template" ADD FOREIGN KEY ("product_brand_id") REFERENCES "common_product_brand_ept"("id") ON DELETE set null
ERROR: insert or update on table "product_template" violates foreign key constraint "product_template_product_brand_id_fkey"
DETAIL:  Key (product_brand_id)=(2) is not present in table "common_product_brand_ept".

psycopg2.errors.ForeignKeyViolation: insert or update on table "product_template" violates foreign key constraint "product_template_product_brand_id_fkey"
DETAIL:  Key (product_brand_id)=(2) is not present in table "common_product_brand_ept".
```
这个问题一看就是数据库关系问题,原因是st_ecommerce_theme和common_connector_library都继承了product_template，更重要的是前者调用的是product.brand表，需要重构。

### 第五个

```
2022-08-11 22:47:51,912 15916 INFO odoo-dev odoo.modules.loading: Loading module queue_job (62/249)
2022-08-11 22:47:53,074 15916 INFO odoo-dev odoo.addons.server_environment.server_env: not using server_environment_files for configuration, no directory found
2022-08-11 22:47:53,075 15916 INFO odoo-dev odoo.addons.server_environment.server_env: `running_env` not found. Using default = `test`.
2022-08-11 22:47:53,075 15916 INFO odoo-dev odoo.addons.server_environment.server_env: We strongly recommend against using the rc file but instead use an explicit config file or env variable.
2022-08-11 22:47:53,603 15916 INFO odoo-dev odoo.modules.registry: module queue_job: creating or updating database tables
2022-08-11 22:47:55,179 15916 INFO odoo-dev odoo.schema: Keep unexpected index mail_message_subtype_id_index on table mail_message_subtype
2022-08-11 22:47:55,316 15916 INFO odoo-dev odoo.modules.loading: loading queue_job/security/security.xml
```
这个很有意思，看起来很严重呢。