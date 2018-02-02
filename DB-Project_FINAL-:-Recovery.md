# Project_FINAL : Recovery
This mark down is for design recovery

## Prerequisite
--------------------------------------
### Recovery
*  My DB is STEAL & NO FORCE - ARIES.
*  Write log as WAL protocol.
*  Recovery for update query with redo-history.
*  Use CLE with `prev_LSN`.
*  Old & new image is fixed length as `Pair`(key + value) 128bytes.
*  Log buffer size is almost 1MB ( 3542 * 296 = 1048432).

~~~
#define NUM_LOG 3542
...
// Log Buffer for recovery
Log log_buf[NUM_LOG];
~~~
~~~
/* Log record for recovery
 */
typedef struct Log_{
    int64_t LSN;
    int64_t prev_LSN;
    int type;
    int table_id;
    int page_number;
    int offset;
    Pair old;
    Pair new;
} Log;
~~~

## Scheme
--------------------------------------

### Recovery with CLE

*  Write log to log buffer - *BEGIN*, *UPDATE*, *COMMIT*, *ABORT* query.
*  When `init_db()` called, check if there is log.db.
*  If log.db is existed, do recovery.
*  There are 2 file pointer - `rlog_fp`, `blog_fp`.
*  `rlog_fp` is for read only log file, `wlog_fp` is for write only log file.
~~~
int init_db(int num_buf){
...
    rlog_fp = fopen("log.db", "r+");
    if(rlog_fp != NULL){
        wlog_fp = fopen("log.db", "a+");
    fprintf(stderr, "recover start!\n");
        recover_db();
    fprintf(stderr, "recover end!\n");

        fclose(rlog_fp);
        fclose(wlog_fp);
    }
    return 0;
}
~~~
*  When `recover_db()` is called, redo until `rlog_fp`meet `END`.
*  After redo phase, if there is uncommitted transaction do `roll_back()`.
*  In `roll_back()` do `undo()` until meet BEGIN transaction.
*  Both of `redo()`, `undo()` they compare `Page_LSN` with current log LSN and execute consider redo or consider undo.
~~~
void redo(Log* target){
    Page temp;
    int idx;

    idx = get_page_from_buffer(target->table_id, target->page_number * PAGESIZE);
    copy_page(&buf_pool[idx].frame_kind.page, &temp);

    /* Case: consider redo
     */
    if(target->LSN > temp.Page_LSN){
        int redo_point;
        redo_point = (target->offset - target->page_number * PAGESIZE)/128 -1;
        temp.set.pair[redo_point].key = target->new.key;
        strcpy(temp.set.pair[redo_point].value, target->new.value);
        temp.Page_LSN = target->LSN;
    }
...
~~~
~~~
void recover_db(void){
    TRX = 1;

    int is_uncommited = 0;
    int64_t END;

    fseek(rlog_fp, 0, SEEK_END);
    END = ftell(rlog_fp);
    rewind(rlog_fp);
    init_log_buf();

    Log temp;
    init_log(&temp);
    fread(&temp, 1, sizeof(Log), rlog_fp);

    /* Case: redo pahse
     */
    while(1){

        fseek(rlog_fp, temp.LSN, SEEK_SET);
        init_log(&temp);
        fread(&temp, 1, sizeof(Log), rlog_fp);

        if(ftell(rlog_fp) == END + sizeof(Log))
            break;

        if(temp.type == BEGIN || temp.type == COMMIT || temp.type == ABORT){
            is_uncommited = 0;
            continue;
        }

        if(table_id_map[temp.table_id -1] == NULL){
            char TABLE[10] = "";
            fprintf(stderr,"%d\n",temp.table_id);
            sprintf(TABLE, "DATA%d", temp.table_id);
            open_table(TABLE);
        }

        if(temp.type == UPDATE)
            is_uncommited = 1;

        redo(&temp);
        rewind(rlog_fp);
    }

    /* Case: undo phase
    */
    if(is_uncommited){
        roll_back(END);
        init_log(&temp);

        temp.LSN = get_last_LSN();
        temp.prev_LSN = temp.LSN - sizeof(Log);
        temp.type = ABORT;

        push_log_to_buffer(&temp);
        flush_log_buffer();
    }

    TRX = 0;
    flush_log_buffer();
    flush_page_buffer();

    return;
}
~~~
*  When page is evicted, flush log buffer to disk.
*  After *COMMIT* or *ABORT*, flush log buffer to disk.
*  By WAL always log flush to disk before data flush to disk - `flush_log_buffer()`.
~~~
int clock_request(int table_id, uint64_t offset){
    int current = clk_hand;

    while(1){
        if(buf_pool[current].pin_count == 0 && buf_pool[current].ref_bit == 0){
            if(buf_pool[current].is_dirty == 1){
                if(TRX)
                    flush_log_buffer();
                write_page(buf_pool[current].table_id, buf_pool[current].page_offset, current);
            }
...
}
~~~
~~~
int commit_transaction(void){
    Log commit;
    init_log(&commit);

    commit.LSN = get_last_LSN() + sizeof(Log);
    commit.prev_LSN = commit.LSN - sizeof(Log);
    commit.type = COMMIT;

    push_log_to_buffer(&commit);

    flush_log_buffer();
    fclose(rlog_fp);

    TRX = 0;

    return 0;
}
~~~