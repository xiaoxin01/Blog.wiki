# 简介

文档数据库，每条document包含多个键值对，值除了是字符串以外，还可以是其他document。

好处：
1. 可以减少昂贵的join操作，使用array代替
2. 动态的栏位，方便扩展和多态

关键功能：

* High Performance
  * Support for embedded data models reduces I/O activity on database system.
  * Indexes support faster queries and can include keys from embedded documents and arrays.
* Rich Query Language
* High Availability
  * automatic failover
  * data redundancy.
* Horizontal Scalability
  * Sharding distributes data across a cluster of machines.
  * Starting in 3.4, MongoDB supports creating zones of data based on the shard key.
* Support for Multiple Storage Engines
  * WiredTiger Storage Engine (including support for Encryption at Rest)
  * In-Memory Storage Engine.

## 入门

mongodb的database和collection都是在插入document的时候自动创建，所以无需特别的指令

* db：输出当前所在db名称
* use [db]：切换到db
* insert([json-object|json-array])/insertOne([json-object])/insertMany([json-array])：插入document，如果不包含_id栏位，则会自动创建
* db.collection.find({})[.pretty()]：查找所有document
* db.collection.find([json-object])：查找指定document
  * db.collection.find( { size: { h: 14, w: 21, uom: "cm" } } )
  * db.collection.find( { tags: [ "red", "blank" ] } )
* db.inventory.find( {}, [projection-json-object] )：返回指定栏位，默认返回所有栏位
  * db.inventory.find( {}, { _id: 0, item: 1, status: 1 } )

The maximum BSON document size is 16 megabytes.

# CRUD

## insert

* db.collection.insertOne()
* db.collection.insertMany()
* db.collection.insert()

下面的方法也可以插入数据:

* db.collection.update() when used with the upsert: true option.
* db.collection.updateOne() when used with the upsert: true option.
* db.collection.updateMany() when used with the upsert: true option.
* db.collection.findAndModify() when used with the upsert: true option.
* db.collection.findOneAndUpdate() when used with the upsert: true option.
* db.collection.findOneAndReplace() when used with the upsert: true option.
* db.collection.save().
* db.collection.bulkWrite().

## query

查询内嵌文档时，必须加引号："hobby.movies":"hero"

## update

* db.collection.update(<filter>, <update>, <options>)：默认只改1个，可以通过multi: true options来修改多个
* db.collection.updateOne(<filter>, <update>, <options>)：默认只改1个
* db.collection.updateMany(<filter>, <update>, <options>)
* db.collection.replaceOne(<filter>, <update>, <options>)：只修改某些属性

### Update Operators

Fields

| Name         | Description                                                                                                                                   |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| $currentDate | Sets the value of a field to current date, either as a Date or a Timestamp.                                                                   |
| $inc         | Increments the value of the field by the specified amount.                                                                                    |
| $min         | Only updates the field if the specified value is less than the existing field value.                                                          |
| $max         | Only updates the field if the specified value is greater than the existing field value.                                                       |
| $mul         | Multiplies the value of the field by the specified amount.                                                                                    |
| $rename      | Renames a field.                                                                                                                              |
| $set         | Sets the value of a field in a document.                                                                                                      |
| $setOnInsert | Sets the value of a field if an update results in an insert of a document. Has no effect on update operations that modify existing documents. |
| $unset       | Removes the specified field from a document.                                                                                                  |

**$addToSet** only ensures that there are no duplicate items added to the set and does not affect existing duplicate elements. $addToSet does not guarantee a particular ordering of elements in the modified set.

[operator](https://docs.mongodb.com/manual/reference/operator/update/)

## delete

* db.collection.deleteOne()
* db.collection.deleteMany()
* db.collection.remove()

下面的方法也可以删除：

* db.collection.findOneAndDelete()
* db.collection.findAndModify()
* db.collection.findAndModify()
* db.collection.bulkWrite()

drop()：删除collection
dropDatabase()：删除database

## code

```
var arr = [];
for(var i=0; i<1000; i++) {
    arr.push({num: i});
}
db.collection.insert(arr)
```

11_0














导入数据：

    mongoimport -d [database] -c [collection] --file [datafile] -u [username] -p [password] -h localhost:27017 --authenticationDatabase admin

查询：

    db.collection.find(query, projection)
    db.getCollection([collection]).find({field:{$regex:"[text]"}})

返回指定的field：

    {"id":1, "description":1}


连接字符串：

    mongodb://[username:password@]host1[:port1][,...hostN[:portN]][/[database][?options]]

https://docs.mongodb.com/manual/reference/connection-string/


.net core使用mongodb

    https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-mongo-app?view=aspnetcore-3.1&tabs=visual-studio


# 参考：

[mongodb manual](https://docs.mongodb.com/manual/https://docs.mongodb.com/manual/)
