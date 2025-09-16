## trans_commit函数

```c++
trans_check_state: 检查一些关键变量的状态是否符合预期，比如xid的状态等
    ha_commit_trans: commit流程的核心逻辑
        commit_owned_gtids: 持久化本次事务涉及的gtid到gtid_executed表中，主机不会执行该操作，备机才有可能需要执行（具体是否需要还得看一些条件）
        ha_check_and_coalesce_trx_read_only: 检查是否能够跳过二阶段提交，必须进行两阶段提交的条件: 本次事务的rw sql涉及到了2+的存储引擎
        mdl_context.acquire_lock: 申请commit需要的mdl锁（系统表内部操作会将ignore_global_read_lock设置为true，因此不会申请mdl锁）
        rw_trans && stmt_has_updated_trans_table(ha_info)&& check_readonly(thd, true): 系统readonly检查， 如果当前事务确实做了rw操作（stmt_has_updated_trans_table会除去binlog本身做rw检测），需要检查当前系统是否设置了read_only/super_read_only，如果设置了，则需要直接回滚事务
        (!trn_ctx->no_2pc(trx_scope) && (trn_ctx->rw_ha_count(trx_scope) > 1))：如果确实需要做2pc，那么执行prepare操作
            MYSQL_BIN_LOG::prepare: 调用存储引擎进行2pc的prepare阶段
                ha_prepare_low: 挨个调用存储引擎进行2pc的prepare，比如InnoDB需要往redo中写入xid等，这里有个优化细节，如果对应存储引擎没有进行rw，则不调用prepare操作，这样子会方便存储引擎优化read-only事务（注意，binlog组件也算做存储引擎）
                    binlog_prepare: binlog组件的prepare操作（该函数对每一条sql都会更新get_max_committed_timestamp）
                    innobase_xa_prepare: innoDB的层的prepare操作（本文章暂不介绍）
            tc_log->commit: 如果1pc，则直接设置xid_state为committed状态，否则，进行2pc的commit阶段
                MYSQL_BIN_LOG::commit: 对binlog进行组提交，对存储引擎进行commit
                    is_loggable_xa_prepare: xa事务的状态检查
                    binlog_cache_data::finalize: 写入本次事务所有必须的binlog event到binlog cache中，注意，该函数并不会刷盘，binlog刷盘函数为flush
                        flush_pending_event: 写入STMT_END_F binlog事件
                        binlog_cache_data::write_event: 如果是2pc commit，则写入xid event的binlog，相关的类为Xid_log_event， 注意，都是写入到了cache中，没有进行刷盘
                    ordered_commit: 进行group commit操作
                        change_stage: 尝试进入FLUSH_STAGE阶段
                            enroll_for: 将自身加入对应的stage队列中，该函数返回true表示当前thd为leader，否则返回false，如果返回false，则会直接进入到finish_commit函数中，本流程介绍leader的处理方式
                        process_flush_stage_queue: 处理flush队列
	                        stage_manager.fetch_queue_for：从队列中获取本次需要进行flush的thd链表，本函数会清空队列，保证下一批一定有个leader，与此同时，其他thd扔可将自身加入到该队列中
                            ha_flush_logs: 调用存储引擎的flush_logs接口将redo写盘
                            assign_automatic_gtids_to_flush_group： 为本组FLUSH_STAGE中的所有thd挨个生成合法的gtid（假设gtid_next为AUTOMATIC_GROUP，该gtid_next也可以进行指定）
                                generate_automatic_gtid： 自动生成一个可用的gtid，并将其加入到gtid_state的owned_gtids中，注意，获取sid里面的gno时，需要使用lock_sidno将sid加锁，获取完成后需要使用unlock_sidno再释放锁
                            flush_thread_caches: 获取当前thd的binlog_cache_manager对binlog进行刷盘
                                cache_mngr->flush: binlog_cache_manager的刷盘操作，注意，该函数里面会调用mysql_bin_log.m_dependency_tracker来设置事务的sequence_number和last_committed，方便slave进行并行回放
                        
                    
    
```

