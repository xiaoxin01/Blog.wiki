> 企业内的应用系统，大多都权限设定，人员只能查看其有权限的资料。本文介绍如何将这种带权限的数据，导入到elasticsearch，并实现带权限的搜索

## 思路

一个带权限搜索系统，包含2个部分：

* 索引的资料及其权限信息
* 进行搜索的人员拥有的权限信息

搜索时将这2部分数据进行比对，便可以让搜索的人员仅搜索出其有权限的资料。

## 如何在elasticsearch搜索的同时，对比权限信息？

在query时，可以用中filter功能来过滤有权限的文档，且不影响搜索结果的排序(_score)，详情可以参考[Query and filter context](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-filter-context.html)

于是可以在每条index的数据中，加入权限字段：

```json
{
    "title" : "trying out Elasticsearch",
    "security_data": true,
    "security_users": ["张三", "李四", "王五"],
    "security_groups": ["hr", "develop", "manager"],
}
```

在搜索时，加入搜索人员拥有的权限：

```json
{
  "query": {
    "bool": {
      "must":[{
        "query_string": {
          "fields" : ["title^2", "content"],
          "query" : "Elasticsearch",
          "default_operator": "AND"
        }
      }],
      "filter": {
        "bool": {
          "should": [{     
            "terms": {
              "security_groups.keyword": [
                "hr"
              ]
            }
          },
          {
            "terms": {
              "security_users.keyword": [
                "张三"
              ]
            }
          },
          {
            "bool": {
               "must_not": [{
                  "exists": {
                      "field": "security_data"
                  }
                }]
            }
          }]
        }
      }
    }
  }
}
```

这里最外层使用的是[bool query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-bool-query.html)，must段用来做关键字查询，filter段用来做权限匹配。filter段又嵌套了should，表示3个条件只要满足一个即可，最后一个must_not是为了兼容搜索不带权限信息的资料。

## 如何索引带权限的资料？

传送门：

## 如何获取人员的权限信息？

传送门：

## 参考

* [Query and filter context](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-filter-context.html)
* [bool query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-bool-query.html)
