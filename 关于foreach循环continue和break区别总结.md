#### 今天完善了一个功能，主要用到以下几个技术点
#### 1、foreach 跳出本轮循环 continue 单次循环 lock
#### 2、 MySQL 事务开启、提交、回滚
#### 3、 php数组拼接、解析、ajax返回

#### 1 continue 和 break 的区别
#### `$foo = [a,b,c,d,e];`
   `foreach ($foo as $val) {
     if(b === $val) {
   continue;
    }
    if(d === $val){
    break;
    }
   }`
#### 对于以上这段代码，continue的意思是，执行的是跳出本轮循环，即当`$val == b`时，不再执行下面的代码，本轮循环结束，跳到`c`循环。
#### 当到`d`轮循环时，整个循环停止，不再循环到e轮循环。
### continue 和 break 的区别是，前者跳过本轮循环，循环还是继续，不会停止。而break则是中断的意思，即本次循环结束，满足条件时停止本次循环。













