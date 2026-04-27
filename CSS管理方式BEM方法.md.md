# CSS管理方式BEM方法

**BEM = 用 class 名字描述「結構 + 狀態」**
BEM 是一個「讓 CSS 不會亂掉」的命名規則
BEM = Block - Element - Modifier

* 用「名字」就看得出結構和狀態
* 解決：class 太亂、互相影響、看不懂是誰的

## Block（區塊）

一個「獨立元件」  
`<div class="card"></div>`
* 可以單獨存在
* 不依賴外面

## Element（元素）
Block 裡面的零件

```
<div class="card">
  <h2 class="card__title"></h2>
  <p class="card__text"></p>
</div>
```

### 規則：

* `__` 代表「屬於誰」    
* 不能脫離 block 單獨用
    
##  Modifier（狀態 / 變化）
外觀或狀態不同

```
<div class="card card--active"></div>
```

### 規則：
* `--` 代表「變化」
* 不單獨用，一定配 block / element
    
## 命名規則總整理

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/3ae3289a-9255-4bec-b57f-d5a28d24ade3" />
