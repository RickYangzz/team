# 数据库问题应急手册

## 🚨 快速响应检查清单

### 立即行动 (前5分钟)
- [ ] **确认问题严重性** - 数据库完全不可用 vs 性能问题
- [ ] **检查监控面板** - 查看关键指标和告警
- [ ] **通知相关团队** - 根据影响范围通知团队
- [ ] **启用只读模式** - 如可能，保护数据完整性
- [ ] **检查备份状态** - 确认最新备份可用

### 初步诊断 (5-15分钟)
- [ ] **数据库连接测试** - 验证连接是否正常
- [ ] **查看错误日志** - 检查最近的错误信息
- [ ] **系统资源检查** - CPU、内存、磁盘使用情况
- [ ] **网络连接检查** - 网络是否正常
- [ ] **备份验证** - 最新备份的完整性检查

## 🔍 故障分类和处理

### 1. 数据库无法连接

#### 症状表现
- 应用程序无法连接到数据库
- 连接超时或拒绝连接错误
- 数据库端口无响应

#### 可能原因
- 数据库服务进程停止
- 网络连接问题
- 防火墙配置变更
- 连接池配置问题
- 认证凭据问题

#### 处理步骤
```bash
# 1. 检查数据库服务状态
sudo systemctl status mysql  # 或 postgresql, mongodb 等
sudo systemctl status mysqld

# 2. 检查进程运行状态
ps aux | grep mysql
ps aux | grep postgres

# 3. 检查端口监听
netstat -tlnp | grep 3306  # MySQL
netstat -tlnp | grep 5432  # PostgreSQL

# 4. 检查日志文件
tail -f /var/log/mysql/error.log
tail -f /var/log/postgresql/postgresql.log

# 5. 尝试重启服务
sudo systemctl restart mysql
sudo systemctl restart postgresql
```

#### 快速恢复
```bash
# 如果服务停止，尝试启动
sudo systemctl start mysql

# 如果启动失败，检查配置文件
sudo mysql --help | grep "Default options"
sudo mysqld --help --verbose

# 检查磁盘空间
df -h
du -sh /var/lib/mysql/

# 清理日志文件（谨慎操作）
sudo mysqladmin flush-logs
```

### 2. 数据库性能严重下降

#### 症状表现
- 查询响应时间显著增加
- 连接池耗尽
- 慢查询数量激增
- CPU 使用率异常高

#### 可能原因
- 慢查询占用资源
- 锁等待或死锁
- 索引缺失或失效
- 数据量激增
- 内存不足导致频繁 swap

#### 处理步骤
```sql
-- MySQL 诊断查询
SHOW PROCESSLIST;
SHOW ENGINE INNODB STATUS;
SELECT * FROM information_schema.INNODB_TRX;
SELECT * FROM performance_schema.events_waits_summary_by_thread_by_event_name;

-- 查找慢查询
SELECT * FROM mysql.slow_log ORDER BY start_time DESC LIMIT 10;

-- 检查锁等待
SELECT 
    r.trx_id waiting_trx_id,
    r.trx_mysql_thread_id waiting_thread,
    r.trx_query waiting_query,
    b.trx_id blocking_trx_id,
    b.trx_mysql_thread_id blocking_thread,
    b.trx_query blocking_query
FROM information_schema.innodb_lock_waits w
INNER JOIN information_schema.innodb_trx b ON b.trx_id = w.blocking_trx_id
INNER JOIN information_schema.innodb_trx r ON r.trx_id = w.requesting_trx_id;
```

#### 快速缓解措施
```sql
-- 杀死长时间运行的查询
KILL <process_id>;

-- 分析表和重建索引
ANALYZE TABLE table_name;
OPTIMIZE TABLE table_name;

-- 清理查询缓存
RESET QUERY CACHE;
FLUSH QUERY CACHE;
```

### 3. 数据库磁盘空间不足

#### 症状表现
- 写操作失败
- 临时表创建失败
- 日志文件无法写入
- 应用程序报存储错误

#### 处理步骤
```bash
# 1. 检查磁盘使用情况
df -h
du -sh /var/lib/mysql/*
du -sh /var/log/mysql/*

# 2. 查找大文件
find /var/lib/mysql -type f -size +100M -exec ls -lh {} \;

# 3. 检查二进制日志
ls -la /var/lib/mysql/mysql-bin.*
mysql -e "SHOW BINARY LOGS;"

# 4. 清理措施
# 清理二进制日志（保留最近3天）
mysql -e "PURGE BINARY LOGS BEFORE DATE_SUB(NOW(), INTERVAL 3 DAY);"

# 清理慢查询日志
> /var/log/mysql/slow.log

# 清理错误日志
> /var/log/mysql/error.log

# 清理临时文件
rm -f /tmp/mysql-*
rm -f /tmp/MLT*
```

### 4. 数据损坏或丢失

#### 症状表现
- 表无法访问
- 数据读取错误
- 索引损坏警告
- 数据不一致

#### 紧急处理
```bash
# 1. 立即停止数据库写操作
# 启用只读模式或停止应用

# 2. 创建紧急备份
mysqldump --single-transaction --routines --triggers database_name > emergency_backup.sql

# 3. 检查表完整性
mysql -e "CHECK TABLE table_name;"
mysql -e "CHECK TABLE table_name EXTENDED;"

# 4. 修复损坏的表
mysql -e "REPAIR TABLE table_name;"
mysql -e "REPAIR TABLE table_name USE_FRM;"

# 5. 如果修复失败，从备份恢复
mysql database_name < latest_backup.sql
```

### 5. 主从复制问题

#### 症状表现
- 从库延迟异常
- 复制错误
- 数据不一致
- 从库停止复制

#### 处理步骤
```sql
-- 检查复制状态
SHOW SLAVE STATUS\G

-- 检查主库状态
SHOW MASTER STATUS;

-- 检查复制延迟
SELECT TIMESTAMPDIFF(SECOND, ts, NOW()) as delay_seconds 
FROM (
    SELECT FROM_UNIXTIME(MAX(UNIX_TIMESTAMP(ts))) as ts 
    FROM mysql.heartbeat
) t;

-- 跳过错误继续复制（谨慎使用）
SET GLOBAL sql_slave_skip_counter = 1;
START SLAVE;

-- 重新建立复制
STOP SLAVE;
RESET SLAVE;
CHANGE MASTER TO 
    MASTER_HOST='master_ip',
    MASTER_USER='repl_user',
    MASTER_PASSWORD='password',
    MASTER_LOG_FILE='mysql-bin.000001',
    MASTER_LOG_POS=4;
START SLAVE;
```

## 🛠️ 常用诊断命令

### MySQL 诊断工具箱
```bash
# 连接测试
mysql -h host -u user -p -e "SELECT 1"

# 性能监控
mysqladmin -u root -p processlist
mysqladmin -u root -p extended-status
mysqladmin -u root -p variables

# 日志查看
tail -f /var/log/mysql/error.log
tail -f /var/log/mysql/slow.log

# 配置检查
mysql --help | grep "Default options"
my_print_defaults mysqld
```

### PostgreSQL 诊断工具箱
```bash
# 连接测试
psql -h host -U user -d database -c "SELECT 1"

# 活动查询
psql -c "SELECT pid, usename, application_name, client_addr, state, query 
         FROM pg_stat_activity WHERE state != 'idle';"

# 锁等待查询
psql -c "SELECT blocked_locks.pid AS blocked_pid,
         blocked_activity.usename AS blocked_user,
         blocking_locks.pid AS blocking_pid,
         blocking_activity.usename AS blocking_user,
         blocked_activity.query AS blocked_statement,
         blocking_activity.query AS current_statement_in_blocking_process
         FROM pg_catalog.pg_locks blocked_locks
         JOIN pg_catalog.pg_stat_activity blocked_activity 
              ON blocked_activity.pid = blocked_locks.pid
         JOIN pg_catalog.pg_locks blocking_locks 
              ON blocking_locks.locktype = blocked_locks.locktype
         JOIN pg_catalog.pg_stat_activity blocking_activity 
              ON blocking_activity.pid = blocking_locks.pid
         WHERE NOT blocked_locks.GRANTED;"
```

## 📊 监控指标和告警阈值

### 关键监控指标
```yaml
# 连接数监控
max_connections_used_percentage: > 80%
aborted_connects: > 10/min

# 性能监控  
slow_queries_rate: > 5/min
query_response_time_95p: > 1s
cpu_usage: > 80%
memory_usage: > 85%

# 复制监控
replication_lag: > 30s
slave_sql_running: != Yes
slave_io_running: != Yes

# 磁盘监控
disk_usage: > 85%
disk_free_space: < 5GB
innodb_log_file_size_usage: > 80%
```

### 告警升级矩阵
| 指标 | 警告阈值 | 严重阈值 | 紧急阈值 |
|------|---------|---------|---------|
| 连接使用率 | 70% | 85% | 95% |
| 慢查询率 | 10/min | 50/min | 100/min |
| 复制延迟 | 30s | 300s | 1800s |
| 磁盘使用率 | 80% | 90% | 95% |
| CPU 使用率 | 70% | 85% | 95% |

## 🚑 应急联系信息

### 内部联系人
- **数据库管理员**: [姓名] - [电话] - [微信]
- **系统架构师**: [姓名] - [电话] - [微信]  
- **运维负责人**: [姓名] - [电话] - [微信]
- **技术总监**: [姓名] - [电话] - [微信]

### 外部支持
- **云服务商技术支持**: [电话] - [工单系统]
- **数据库厂商支持**: [电话] - [支持邮箱]
- **第三方运维公司**: [电话] - [联系人]

### 重要系统信息
```
生产数据库信息:
- 主库地址: xxx.xxx.xxx.xxx:3306
- 从库地址: xxx.xxx.xxx.xxx:3306
- 监控面板: https://monitoring.example.com/mysql
- 备份存储: s3://backups/mysql/
- 配置文件: /etc/mysql/my.cnf

紧急访问凭据:
- 存储位置: [密码管理系统]
- 访问权限: [相关人员]
- 更新频率: [更新周期]
```

## 📋 事故后检查清单

### 短期验证 (事故后1小时内)
- [ ] 数据库服务完全恢复
- [ ] 应用程序连接正常
- [ ] 关键业务功能验证
- [ ] 数据一致性检查
- [ ] 性能指标恢复正常
- [ ] 监控告警清除

### 中期跟踪 (事故后24小时内)
- [ ] 持续性能监控
- [ ] 用户反馈收集
- [ ] 数据完整性验证
- [ ] 备份流程验证
- [ ] 日志分析总结

### 长期改进 (事故后1周内)
- [ ] 根本原因分析报告
- [ ] 预防措施实施
- [ ] 监控告警优化
- [ ] 应急流程改进
- [ ] 团队培训计划