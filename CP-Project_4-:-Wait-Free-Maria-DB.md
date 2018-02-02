# Project_4 : Wait Free Maria DB
This mark down is for design wait free Maria DB

## Prerequisite
--------------------------------------
### Current Maria DB
*  Basic lock is Page level lock.
*  Use bitmap for management row. If there is trx that interests at same page, then set bit(`lock_rec_set_nth_bit()`).
~~~
lock_rec_fast()
{
...
            set */
            if (!lock_rec_get_nth_bit(lock, heap_no)) {
                lock_rec_set_nth_bit(lock, heap_no);
                status = LOCK_REC_SUCCESS_CREATED;
            }
        }
...
~~~

*  Get global hash table lock.
*  First check if can get fast lock(`lock_rec_lock_fast()`), then go to slow lock(`lock_rec_lock_slow()`).
~~~
lock_rec_lock()
{
...
    /* We try a simplified and faster subroutine for the most
    common cases */
    switch (lock_rec_lock_fast(impl, mode, block, heap_no, index, thr)) {
    case LOCK_REC_SUCCESS:
        return(DB_SUCCESS);
    case LOCK_REC_SUCCESS_CREATED:
        return(DB_SUCCESS_LOCKED_REC);
    case LOCK_REC_FAIL:
        return(lock_rec_lock_slow(impl, mode, block,
                      heap_no, index, thr));
    }

    ut_error;
    return(DB_ERROR);
}
~~~

*  If fast lock, check there is a lock or only one lock and that interests same page. And add lock (`lock_add()`).
~~~
...
    if (lock == NULL) {

        if (!impl) {
            RecLock rec_lock(index, block, heap_no, mode);

            /* Note that we don't own the trx mutex. */
            rec_lock.create(trx, false, true);
        }

        status = LOCK_REC_SUCCESS_CREATED;
    } else {
...
~~~

*  There are 2 function that insert to list - `HASH_INSERT()` & `lock_rec_insert_to_head()`.
~~~
void
RecLock::lock_add(lock_t* lock, bool add_to_hash)
{
...
            if (wait_lock) {
                HASH_INSERT2(lock_t, hash, lock_hash, key, lock);
            } else {
                lock_rec_insert_to_head(lock, m_rec_id.fold());
            }
        } else {
            HASH_INSERT2(lock_t, hash, lock_hash, key, lock);
        }
    }

    if (wait_lock) {
        lock_set_lock_and_trx_wait(lock, lock->trx);
    }

    UT_LIST_ADD_LAST(lock->trx->lock.trx_locks, lock);
}
~~~

## Scheme
--------------------------------------
### Ideal
*  Make lock free list for page lock.
*  Free lock object form list as lock free.

### Real
*  Because of milestone 1 is only for read only query, so just use origin structure.
*  Remove global hash table mutex.
~~~
lock_sec_rec_read_check_and_lock()
{
...
/*  lock_mutex_enter(); */
    ut_ad(mode != LOCK_X
          || lock_table_has(thr_get_trx(thr), index->table, LOCK_IX));
    ut_ad(mode != LOCK_S
          || lock_table_has(thr_get_trx(thr), index->table, LOCK_IS));

    err = lock_rec_lock(FALSE, mode | gap_mode,
                block, heap_no, index, thr);

    MONITOR_INC(MONITOR_NUM_RECLOCK_REQ);
 /*  lock_mutex_exit(); */
    
    ut_ad(lock_rec_queue_validate(FALSE, block, rec, index, offsets));
    
    return(err);
}
~~~

*  Get lock as page level - with lock free list.
*  Insert in list by CAS atomic operation - `lock_rec_insert_to_head()`
~~~
void
lock_rec_insert_to_head()
{
...
    /* Use CAS operation for insert new node */
    node = (lock_t *) cell->node;
    if(node != in_lock){
        while(!(__sync_bool_compare_and_swap(&cell->node, node, in_lock))){ };
    }
    in_lock->hash = node;
}
~~~
*  Insert in list by CAS atomic operation - `HASH_INSERT2`
~~~
#define HASH_INSERT2(TYPE, NAME, TABLE, FOLD, DATA)\
do {\
    hash_cell_t*    cell3333;\
    TYPE*       struct3333;\
\
    HASH_ASSERT_OWN(TABLE, FOLD)\
\
    (DATA)->NAME = NULL;\
\
    cell3333 = hash_get_nth_cell(TABLE, hash_calc_hash(FOLD, TABLE));\
\
    if (cell3333->node == NULL) {\
        while(!(__sync_bool_compare_and_swap(&cell3333->node, NULL, DATA))){};\
    } else {\
        struct3333 = (TYPE*) cell3333->node;\
\
        while (1){\
            struct3333 = (TYPE*) struct3333->NAME;\
\
            if(!(__sync_bool_compare_and_swap(&struct3333->NAME, NULL, DATA))){\
                continue;\
            }\
\
            break;\
        }\
\
    }\
} while (0)
~~~

*  I can not implement delete operation as lock free...

### Result
*  For this project, use `oltp_read_only.lua`.
*  In my local - original vs lock free insert as same thread number as 15.
*  `origin`
￼![Pasted_Graphic_2](/uploads/a2a2c795dec70622b2360043162f8db8/Pasted_Graphic_2.tiff)
*  `lock free insert`
![Pasted_Graphic_3](/uploads/0e54c8c7d35d6917e6995be5d4e3c49e/Pasted_Graphic_3.tiff)

*  As above two screenshot, I can see there is improved of query performed - (473984 -> 684610)

*  Second result is performed at server. Compare performance of 3 different thread numbers.

*  `5 threads`
![Pasted_Graphic_2](/uploads/654685db8ddda3cc90113b4f4d412896/Pasted_Graphic_2.tiff)

*  `16 threads`
![Pasted_Graphic](/uploads/d6b44192fb940085a377fb3e45d36a6f/Pasted_Graphic.tiff)

*  `32 threads`
![Pasted_Graphic_3](/uploads/5abbc1bfcd9b163d5ab4d2369391fff7/Pasted_Graphic_3.tiff)

*  As above three screenshot, I can see that when thread number is bigger than 32 the performance fall down.

*  This means that my lock free list is not perfect... I don't know the exact reason...