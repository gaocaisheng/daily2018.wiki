1. show xxx;
2. use xxxx;  use xxxx;
3. show tables;
4. desc table_name;
5. insert into table_name (字段...) values (字段值...)
6. dELETE FROM TABLE_NAME WHERE [条件] [限制条件]
7. INSET INTO TABLE_NAME (字段1,2) SELECT (字段1,2) from table_name2 [条件] [限制条件limit number] 
8. Update [table_NAME] SET  字段=字段值 WHERE [条件]

Redis
1.keys *


Mongodb

1.查询
DB.[表名字].find({参数1:限制条件}.{参数2:返回选择})
db.admin.find({adminType:"ADM",adminStatus:"WAT"},{comment:1,emailId:1,_id:0})

解密
SELECT 
count(xxx_id) 
FROM xxxx.xxxx_xxxxx
WHERE CONVERT(AES_DECRYPT(xxxxx, SHA2('xxxxxxxxxxxxxxxxxxxxxxxxxxxxx', 256)) USING utf8 ) like '%"dddddd":"d"%';