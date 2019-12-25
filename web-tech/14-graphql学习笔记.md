## GraphQL核心概念

https://segmentfault.com/a/1190000014131950

## mutation

mutation定义的类型用input修饰，如

```graphql
input AccountInput {
    id: ID
    Age: Int
    Name: String
}

type mutation {
    updateAccount(id: ID!, input: AccountInput): Account
}

```

注：graphql要求至少要有一个query，否则不会列出mutation方法

## contructing type

将graphsql的schema定义，从string方式转变为类型定义的方式，虽然代码量会上升，但是多了类型检查，便于维护。

```js
const schema = buildSchema(`
    type Account {
        id: ID
        name: String
        age: Int
    }
    type Query{
        account(username: String): Account
    }
`)
```

上述代码转为3部分：

```js
var AccountType = new graphql.GraphQLObjectType({
    name: 'Account',
    fields: {
        id: {type: graphql.GraphQLID},
        name: {type: graphql.QraphQLString},
        age: {type: graphql.GraphQLInt}
    }
})
var queryTYpe = new graphql.GraphQLObjectTpe({
    name: 'Query'
    fields: {
        account: {
            type: AccountType,
            args: {
                id: {type: graphql.GraphQLID}
            },
            resolve: function(_, {id}) {
                return {
                    id: 1,
                    name: "test",
                    age: 18
                }
            }
        }
    }
})
var query = new graphql.GraphQLSchema({query: queryType});
```
