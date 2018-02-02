# Project_3 : Wait free snapshot
This mark down is for design wait free snapshot

## Prerequisite
--------------------------------------
### Wait free snapshot

*  Each thread take a snapshot two times.
*  Compare two snap shot, take it if two snap shots are same.
~~~
            while(1){
                new_copy = collect();
                vector<int> result(size);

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

                for(int i = 0; i < size; i++)
                    result[i] = new_copy[i].value;
                return result;
            }
        };
~~~

* Below is the chart
![](https://github.com/JRalph2828/project/blob/master/images/WF_1.png)

![](https://github.com/JRalph2828/project/blob/master/images/WF_2.png)