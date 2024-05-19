### 方法

```php
/**
 * 详情 tag 展示
 *
 * @param string $name 
 * @param string $label
 * @param string $key      取数组中的哪一个键值
 * @param string $level    tag 颜色
 *
 * @return mixed
 */
public function detailTags($name, $label = '', $key = '', $level = 'info')
```

### 使用

```php
amis()->form()->body([
    amis()->text('name', 'Name'),
    comp()->detailTags('category', '分类', 'label')
]);
```