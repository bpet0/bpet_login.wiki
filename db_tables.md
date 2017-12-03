## user info design  
#### user table  
table name: user  

|Field|Type|Description|isPrimary|allowNull|
|---|---|---|---|---|
|id|long|userid, eg:123|**Yes**|**No**| 
|nickname|varchar(100)|别名, eg：飞飞|No|**No**| 
|phone_num|varchar(30)|phone_number| No|Yes| 
|email| varchar(100)|email | No|Yes| 
|password|varchar(200)|password| No|Yes| 
|gender|tinyint|gender,0=male, 1=female eg:0,1|No|Yes| 
|addr|string|addr,地址 |No|Yes| 
|update_time|datetime|更新时间,eg:2017-06-01 21:26:00|No|Yes|   
|create_time|datetime|创建日期,eg:2017-06-01 21:26:00|No|Yes|   

#### pet table  




