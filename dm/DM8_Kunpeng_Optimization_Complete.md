# 达梦数据库 (DM8) 极致性能优化指南
## —— 基于华为鲲鹏 920 (ARM64) + 512GB 内存环境

**文档版本：** 2.0 (Final)
**适用场景：** OLTP 高并发插入、Java 多线程批量处理
**关键约束：** 无法修改表结构（需带索引插入）、业务低峰窗口期
**硬件环境：** 华为鲲鹏 920 (64 Core), 512GB RAM

---

## 一、 核心优化策略综述

针对当前硬件配置和业务痛点（36秒 vs Oracle 18秒），本方案采用以下核心策略：

1.  **内存换 I/O (Memory Over Disk):** 利用 512GB 物理内存优势，配置 256GB+ 的数据缓冲区，强制数据页驻留内存，最大限度减少物理刷盘。
2.  **并行化写入 (Parallelism):** 开启 Redo Log 并行写入机制，打破鲲鹏单核处理日志的瓶颈。
3.  **ARM 架构适配 (Arch Tuning):** 调整自旋锁 (`SPIN_TIME`) 和线程模型，适应 ARM 指令集特性，减少昂贵的上下文切换。
4.  **懒惰检查点 (Lazy Checkpoint):** 拉长检查点间隔，实施平滑刷盘，消除高并发下的 I/O 抖动。
5.  **驱动层加速 (Driver Optimization):** 优化 JDBC 通信协议，减少网络交互次数。

---

## 二、 详细参数配置表 (Parameters)

### 1. 数据库服务端参数 (`dm.ini`)

请使用 `SYSDBA` 执行以下 SQL 修改参数（大部分需重启生效）：

```sql
-- ==========================================
-- 1. 内存管理 (利用 512GB 大内存)
-- ==========================================
-- 数据缓冲区：设为 256GB (假设页大小8KB: 33554432 * 8KB = 256GB)
ALTER SYSTEM SET 'BUFFER' = 33554432 SPFILE;

-- 最大缓冲区：设为约 350GB，防止 OOM
ALTER SYSTEM SET 'MAX_BUFFER' = 45875200 SPFILE;

-- 排序缓冲区：设为 64MB (关键！解决带索引插入时的排序瓶颈)
ALTER SYSTEM SET 'SORT_BUF_SIZE' = 64 SPFILE;

-- 共享内存池：20GB
ALTER SYSTEM SET 'MEMORY_POOL' = 20480 SPFILE;

-- 开启大页内存支持 (需 OS 层面配合)
ALTER SYSTEM SET 'HUGE_BUFFER' = 1 SPFILE;

-- ==========================================
-- 2. 重做日志优化 (解决写入瓶颈)
-- ==========================================
-- 开启日志并行 (鲲鹏 64核必开，否则单核写日志是瓶颈)
ALTER SYSTEM SET 'RLOG_PARALLEL_ENABLE' = 1 SPFILE;

-- 并行日志内存池：2GB
ALTER SYSTEM SET 'RLOG_POOL_SIZE' = 2048 SPFILE;

-- 日志缓冲区：1GB (吸纳写入峰值)
ALTER SYSTEM SET 'RLOG_BUF_SIZE' = 131072 SPFILE;

-- ==========================================
-- 3. 架构适配 (针对 ARM 鲲鹏 920)
-- ==========================================
-- 自旋锁时间：调大至 40000 (减少 ARM 下的线程挂起开销)
ALTER SYSTEM SET 'SPIN_TIME' = 40000 SPFILE;

-- 工作线程数：与物理核心数 1:1 对齐
ALTER SYSTEM SET 'WORKER_THREADS' = 64 SPFILE;
ALTER SYSTEM SET 'TASK_THREADS' = 16 SPFILE;

-- ==========================================
-- 4. 检查点策略 (平滑 I/O)
-- ==========================================
-- 脏页阈值：50% (内存脏页达 128GB 才开始紧张刷盘)
ALTER SYSTEM SET 'CKPT_DIRTY_PAGES' = 50 SPFILE;

-- 检查点间隔：每 2GB 日志触发一次
ALTER SYSTEM SET 'CKPT_RLOG_SIZE' = 2048 SPFILE;

-- 每次仅刷 5% 脏页，平滑写入
ALTER SYSTEM SET 'CKPT_FLUSH_RATE' = 5 SPFILE;

-- ==========================================
-- 5. 连接与会话
-- ==========================================
ALTER SYSTEM SET 'MAX_SESSIONS' = 5000 SPFILE;
```