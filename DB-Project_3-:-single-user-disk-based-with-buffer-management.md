# Project_3 : single user disk based with buffer management
This mark down is for design single user disk based DB with buffer manager

## Prerequisite
--------------------------------------
### DB with buffer management

*  Each buffer frame has `PAGE` or `HeaderPage` structure and control variables.
*  Frame will be changed by clock algorithm.
~~~
typedef struct Buffer_{
    union{
        Page page;
        HeaderPage head;
    }frame_kind;
    int table_id;
    uint64_t page_offset;
    int is_dirty;
    int pin_count;
    int ref_bit;
} Buffer;
~~~

*  Number of max files(tables) is 10.
*  File pointer will be saved in `table_id_map` array.
*  Each header page will always be in buffer pool.
*  Each header page index in buffer pool will be saved in `header_page_idx` array.
~~~
FILE *table_id_map[NUM_FILE];
int header_page_idx[NUM_FILE];
~~~

* User can select buffer pool size.
* Minimun size of buffer pool is 16.
~~~
int init_db(int num_buf){

    MAXBUFFER = num_buf;
    buf_pool = (Buffer*)calloc(MAXBUFFER, sizeof(Buffer));

    if(buf_pool == NULL)
        return -1;
    else
        return 0;
}
~~~

## Scheme
--------------------------------------

### Buffer manager

*  Index should commute only with buffer manager.
*  Buffer manager commute with disk space manager.

### Logical flow

1.  If query (insert, delete, find) is coming, find the leaf page.
2.  From root page to target leaf page, search disk and load page to buffer.
~~~
void load_page(int table_id, uint64_t page_offset, int current)
~~~

3.  If modification occur, find target page and modify page in buffer and set dirty bit.
~~~
void push_page_to_buffer(int table_id, int target, uint64_t page_offset, Page* current)
~~~

4.  If buffer pool is full, get page from disk to buffer pool by clock algorithm and flush dirty page to disk.
~~~
int get_page_from_buffer(int table_id, uint64_t offset){

     /* Case: page is in buffer pool
     */
    for(int i = 0; i < MAXBUFFER; i++){
        if(buf_pool[i].table_id == table_id &&
                buf_pool[i].page_offset == offset){
            buf_pool[i].pin_count = 1;
            buf_pool[i].ref_bit = 1;
            return i;
        }
    }

    /* Case: the page doesn't
     * exist in buffer pool
     */
    return clock_request(table_id, offset);
}
~~~
~~~
int clock_request(int table_id, uint64_t offset){
    int current = clk_hand;

    while(1){
        if(buf_pool[current].pin_count == 0 && buf_pool[current].ref_bit == 0){
            if(buf_pool[current].is_dirty == 1)
                write_page(buf_pool[current].table_id, buf_pool[current].page_offset, current);

            memset(&buf_pool[current].frame_kind.page, 0, PAGESIZE);
            load_page(table_id, offset, current);
            buf_pool[current].table_id = table_id;
            buf_pool[current].page_offset = offset;
            buf_pool[current].is_dirty = 0;
            buf_pool[current].pin_count = 1;
            buf_pool[current].ref_bit = 1;
            clk_hand = current;
            break;
        }
        else if(buf_pool[current].pin_count == 0 && buf_pool[current].ref_bit == 1)
            buf_pool[current].ref_bit = 0;

        current = (current + 1) % MAXBUFFER;
    }
    return current;
}
~~~
~~~
void write_page(int table_id, uint64_t page_offset, int current)
~~~ 

### Bottleneck

1.  While executing operation, header page will be called frequently.
2.  While executing insert or delete, the page can be splitting or coalescing recursively.
3.  While changing frame in buffer by clock algorithm, there can be sequential flooding problem.

### Optimization

1.  Header page will always be in buffer pool, until close table
by fix `pin_count` as 1 when write page to buffer.
~~~
void push_header_to_buffer(int table_id, int target, 
uint64_t page_offset, HeaderPage* head){
    ...
    buf_pool[target].pin_count = 1;

    return ;
}
~~~


2.  Insert or delete should traverse all pages from root to target leaf page,
so load all pages from root to target leaf page to buffer.
~~~
uint64_t find_leaf_page(int table_id, int64_t key){
    ...
    // Load root page to buffer
    idx = get_page_from_buffer(table_id, root_page_offset);
    ...
    // Find until meet leaf page
    while(!temp.is_leaf){
        i = 0;
        if(key < temp.set.in_pair[0].key){
        ...
            idx = get_page_from_buffer(table_id, offset);
        ...
        }
        else{
        ...
            idx = get_page_from_buffer(table_id, offset);
        ...
        }
    }
    return offset;
}
~~~


3.  In my B+ tree, height will be less than 5 generally. So from root to leaf the traversed page will less than 5 and it is unlikely to occur sequential flooding cause minimum buffer pool size is 16.




### Result

>  Insert - sequential & random
![](https://hconnect.hanyang.ac.kr/2017_ITE2038_11735/2017_ITE2038_2013011509/uploads/649f334f6bfde9b9dec66016fd6a0f40/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2017-11-22_%EC%98%A4%ED%9B%84_9.07.10.png)

*  The buffer pool size of best performance is 16 both of graphs.
*  As sequential,
*  Compare 16 and no buffer there is *approximately twice the performance improvement*.
*  As random,
*  Compare 16 and no buffer there is *fewer performance improvements*.

>  Delete - sequential & reversal & random
![스크린샷_2017-11-22_오후_9.07.17](/uploads/1a0f7a138948b00462ed460c777b381a/스크린샷_2017-11-22_오후_9.07.17.png)

*  The buffer pool size of best performance is 16 both of sequential & reversal, 24 in random.
*  As sequential,
*  Compare 16 and no buffer there is *approximately twice the performance improvement*.
*  As reversal,
*  Compare 16 and no buffer there is *approximately twice the performance improvement*.
*  As random,
*  Compare 16 and no buffer there is *fewer performance improvements*.

### Analysis

*  In both case - insert & delete, I can see the improvement, but when buffer pool size grows up largely the performance is bad(except delete sequential).

1.  First, in `get_page_from_buffer` find target frame in buffer as linear search and I think this is the reason why performance is bad.
~~~
...
    for(int i = 0; i < MAXBUFFER; i++){
        if(buf_pool[i].table_id == table_id &&
                buf_pool[i].page_offset == offset){
            buf_pool[i].pin_count = 1;
            buf_pool[i].ref_bit = 1;
            return i;
        }
    }
...
~~~

2.  Second, when the buffer pool size is large may be the frames are not in the cache like L1 cache and that may cause bad performance.

3.  At last, in delete sequential size 1600 is faster than no buffer. In my design when coalescing occur target page get element from it's right sibling. So when delete sequential, the pages from root to first leaf are always in buffer pool. So the cost of traverse target page in buffer pool is low and lower I/O occurs that makes size 1600 is faster than no buffer.
![스크린샷_2017-11-22_오후_10.32.37](/uploads/052c6f489e3edc2016601edf9208ef74/스크린샷_2017-11-22_오후_10.32.37.png)