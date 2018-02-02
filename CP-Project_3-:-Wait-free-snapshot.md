# Project_3 : Wait free snapshot
This mark down is for design wait free snapshot

## Prerequisite
--------------------------------------
### Wait free snapshot

>*  Each thread take a snapshot two times.
>*  Compare two snap shot, take it if two snap shots are same.
>~~~
            while(1){
                new_copy = collect();
                vector<int> result(size);
>
                for(int i = 0; i < size; i++){
                    if(old_copy[i].stamp != new_copy[i].stamp){
                        if(moved[i]){
                            for(int j = 0; j < size; j ++){
                                result[j] = old_copy[i].snap[j];
                            }
                            return result;
                        }
                        else{
                            moved[i] = true;
                            old_copy = new_copy;
                            continue;
                        }
                    }
                }
>
                for(int i = 0; i < size; i++)
                    result[i] = new_copy[i].value;
                return result;
            }
        };
>~~~

*

>* Below is the chart
![스크린샷_2017-11-06_오후_10.26.54](/uploads/ec48ca8ada77d20b6113c91b077e8104/스크린샷_2017-11-06_오후_10.26.54.png)

![스크린샷_2017-11-06_오후_10.29.45](/uploads/96c67683953d281c6109418e3990629d/스크린샷_2017-11-06_오후_10.29.45.png)