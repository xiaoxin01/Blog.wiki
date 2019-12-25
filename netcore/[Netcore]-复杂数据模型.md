# 外键约定



```c#
public class Article
{
    public string CategoryId { get; set; }
    public Category Category { get; set; }
}
```

# 利用ViewData传递

```c#
    ViewData["CategoryId"] = new SelectList(_dbContext.Category.ToList(), "Id", "CategoryName");
```

```html
    <select asp-for="CategoryId" class="form-control" asp-items="ViewBag.CategoryId"></select>
```

# 返回相关数据

```c#
    var article = await _dbContext.Article.Include(c => c.Category).SingleOrDefaultAsync(m => m.Id == key);
```

