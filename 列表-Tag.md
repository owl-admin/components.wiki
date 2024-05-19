### 方法

```php
/**
 * 列表 tag 展示
 *
 * @param string $name 
 * @param string $label
 * @param string $key      取数组中的哪一个键值
 * @param string $level    tag 颜色
 *
 * @return mixed
 */
public function listTags($name, $label = '', $key = '', $level = 'info')
```

### 使用

```php
amis()->CRUD()->columns([
    amis()->TableColumn('id', 'ID'),
    comp()->listTags('type')
]);
```