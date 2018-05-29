# E044

## `.input-group` 必须有一个 `.form-control` 组合一个 `.input-group-addon` 或组合一个 `.input-group-btn`.

`.input-group` 必须至少包含两个子元素， 一个必须是 `.form-control` 另一个必须是 `.input-group-addon` 或 `.input-group-btn`。 否则, 即使使用了 `.input-group` 也是没有意义的。

错误的:

```html
<div class="input-group">
  <input type="text" class="form-control" placeholder="Username" aria-describedby="basic-addon1">
</div>

<div class="input-group">
  <span class="input-group-addon" id="basic-addon1">@</span>
</div>
```

正确的:

```html
<div class="input-group">
  <span class="input-group-addon" id="basic-addon1">@</span>
  <input type="text" class="form-control" placeholder="Username" aria-describedby="basic-addon1">          
</div>

<div class="input-group">
  <input type="text" class="form-control" placeholder="Search for...">
  <span class="input-group-btn">
    <button class="btn btn-default" type="button">Go!</button>
  </span>
</div>
```