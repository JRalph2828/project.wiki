# Project_4 : Natural Join With Buffer Management
This mark down is for design natural join with buffer management

## Prerequisite
--------------------------------------
### Natural join with buffer management

*  Natural join with two tables.
*  Tables are *sorted* and has *unique key*.
*  Use 2 input buffer and 1 output buffer.
*  Buffer has 4KB `union` so make another data structure - `Join_result`
*  Join_result can have 16 pair of join result - key(8), value(120), key(8), value(120).
*  4096 / 256 = 16.
*  Because maximum number of record in buffer is 32, I think using 2 way sort merge and use another thread for I/O will mot make dramatically better performance.

~~~
 typedef struct Join_result_ {
     Pair pair[32];
} Join_result;
~~~

~~~
typedef struct Buffer_{
    union{
        Page page;
        HeaderPage head;
        Join_result join_result;
    }frame_kind;
    int table_id;
    uint64_t page_offset;
    int is_dirty;
    int pin_count;
    int ref_bit;
} Buffer;
~~~


## Scheme
--------------------------------------

### Sort Merge

*  Because table is sorted, using sort merge is efficient.
*  Prevent duplicated keys, so just compare two tables.
*  Advance mark by compare key.
*  If same key is detected write to output buffer.
*  If output buffer is full, flush buffer to disk.
*  Either table 1 or table 2's sibling offset is 0, that means the last leaf page. So join is completed.

~~~
     while(!is_done){
         while(page_1.set.pair[i].key < page_2.set.pair[j].key){
             i++;
             if(i == page_1.num_keys){
                 if(page_1.page_offset == 0){
                     ...
                     push_join_result_to_buffer(&result, k);
                     is_done = true;
                 }
                 else{
                     idx_1 = get_page_from_buffer(table_id_1, page_1.page_offset);
                     copy_page(&buf_pool[idx_1].frame_kind.page, &page_1);
                     i = 0;
                 }
             }
         }

         if(is_done)
             break;

         while(page_1.set.pair[i].key > page_2.set.pair[j].key){
             j++;
             ...
          }

         /* If output buffer is full
          * write to disk
          */
         if(k == 16){
             push_join_result_to_buffer(&result, k);
             k = 0;
         }

         if(page_1.set.pair[i].key == page_2.set.pair[j].key){
             result.pair[2*k].key = page_1.set.pair[i].key;
             strcpy(result.pair[2*k].value, page_1.set.pair[i].value);
             result.pair[2*k + 1].key = page_2.set.pair[j].key;
             strcpy(result.pair[2*k + 1].value, page_2.set.pair[j].value);
             k++;
             j++;
         }
         ...
    }
~~~

![스크린샷_2017-12-05_오전_1.55.32](/uploads/03c32457f32c7b28265574ddf7710b33/스크린샷_2017-12-05_오전_1.55.32.png)

