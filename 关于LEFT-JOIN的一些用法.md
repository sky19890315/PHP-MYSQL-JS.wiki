#### 对于LEFT JOIN,作用除了增加搜索结果之外，还有一个好处，就是作为延伸字段。例如a表和b表，共用的是userid，如果a表有title字段，
b表有time字段。如果需要对a表进行某段时间的统计，则可以通过LEFT JOIN作为延伸条件，例如 `SELECT * FROM a AS a LEFT JOIN b AS b
USING(userid) WHERE b.time >= ...`