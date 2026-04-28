# 《JavaScript 5-3.1 網頁元素 DOM 操作 （Document Object Model）JavaScript 跟 HTML 之間的關係》

### DOM就是JavaScript 操作網頁的方式
```
DOM = JS 控制 HTML 的橋樑   
把 DOM 想成： JS 手裡的一個「遙控器」，可以控制 HTML
```
### DOM 可以做什麼？
```
✔ 找到網頁上的元素
✔ 改文字 / 顏色 / 樣式
✔ 監聽使用者動作（點擊、輸入）
✔ 動態新增 / 刪除元素
```
## DOM API流程
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/5658a391-0e44-450b-beb6-4409cfd2b596" />
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/f15077d1-ee5b-4872-9f6c-5c6421f1daea" />
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/cdd62706-134a-4bf8-b580-2ffb1ae4dd04" />
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/37edbb60-f568-4313-ba54-51d2e0f16089" />

## JavaScript 跟 HTML 之間的關係
```
選取DOM上的節點，才可以對節點或節點之下進行新增或調整 
對 js 跟 DOM 節點的操作都必須先選取，選取方式都是用 querySelector  
通常都是從 Document，或是任何一個 element 往下找，不一定要 Document
```
## 選取
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/fc8250bb-bb72-46d9-bd37-b1ba040bd101" />

data-value 裡的數字 = 給 JS 用的自訂資料，意思完全由你決定

## 對樣式、屬性、class list(樣式與CSS之間的樣式表，要有哪些class做調整)

讓頁面的元素有變化  
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/07dcedb1-d1c8-49fc-9b42-df473a5824c0" />

## 新增或移除元素

不管是新增或移除都要在選取的節點下面去新增   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/7ed8a156-077f-4fc8-979c-b99caed1e703" />

## 新增監聽器

點擊事件、滑鼠經過事件、對整個檔案去做監聽、是否 Loading 完成……   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/b8e50d6d-efba-4cea-8230-289bf2f67711" />


## 總結
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/7d774642-47ff-4358-88db-da2a52bd56f0" />




# 《JavaScript 5-3.2 網頁元素 DOM 操作 存取 DOM 元素》選取(程式碼)
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/b25728a5-3de1-4fdb-b3cf-01ca74486f63" />
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/e3fe9755-19d5-420a-a957-ae7b1016decf" />


## 選擇器的規則
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/7282c50b-f54c-47bc-bea7-f1a0a95728af" />

### 'rule1 rule2'（後代選擇器）

`document.querySelector('.container .item')`   
在` .container `裡面的` .item`（不管第幾層）  
✔ 會選到：item1、item2、item3   
**但 querySelector 只拿第一個**  

### 'rule1, rule2'（或 OR）

`document.querySelector('.item1, .item2')`  
item1 或 item2  
✔ 會選到：item1（第一個符合的） 

### 'rule1rule2'（同時擁有兩個 class） 

`document.querySelector('.item.item1')`  
同時有 item 和 item1 的元素    
✔ 只會選到：item1    
⚠️ 中間 沒有空格

### 'rule1 > rule2'（直接子層）

`document.querySelector('.container > .item')`   
container 的「第一層小孩」item  
✔ 會選到：item1、item2、item3   
⚠️ 如果中間再包一層 div，就選不到了

### 'rule1 + rule2'（下一個兄弟）

`document.querySelector('.item1 + .item')`  
緊接在 item1 後面的 item  
✔ 會選到：item2   
❌ 不會選 item3  

### 'rule1 ~ rule2'（後面所有兄弟）

`document.querySelector('.item1 ~ .item')`  
item1 後面「所有」item   
✔ 會選到：item2、item3  

<img width="350" height="auto" alt="image" src="https://github.com/user-attachments/assets/8ec56426-bc78-494f-8494-30b00f8603ba" />

## 程式碼
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/aca2c5c1-cb00-4936-86bb-4d14e0cee7f5" />



# 《JavaScript 5-3.3 網頁元素 DOM 操作 存取 DOM 元素》

### 主要使用 `parenNode,children` 的上下關係節點,其他周遭節點都使用`querySelector`
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/3093b109-f865-40bc-b360-4c9f60115c28" />

## children v.s. childrenNode

`childrenNode`會連文字一起選取進來   
連Task(div裡面細項的文字)都會單獨做一個node來處理

## Node v.s. Element

Node會連中間的文字(task1)都選取進來      
`<div class="item__child item1">task1</div>`   

Element的話是整條都是`<div class="item__child item1">task1</div>`   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/e5292621-4682-46c7-aad3-ccb5b27e5e6b" />

## 程式碼
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/111c38cc-ed2a-4bee-8b7d-7d1e1b70c8e1" />



# 《JavaScript 5-3.4 網頁元素 DOM 操作 調整 DOM 元素》 記帳小程式
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/19dfd306-a4d4-4d83-bf3b-8b68b3c04112" />

## 樣式有:classList , className ,style 可以做調整

`classList :把 className 一個一個抓出來，變成一個 array 回傳  `      
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/1bfb1b29-6f81-4867-bfbb-02e1cf491628" />    

```
contains : 尋找是否有包含我們想要的特定 class
add : 新增 class
remove : 移除 class
toggle: 沒有的話新增，有的話移除
class 也可以當成字串處理，也就是 className ，就會回傳 string
```
```
/*classList

    const node = document.querySelector('.item__child,item1')
    console.log(node.classList)
    node.classList.add('sp')
    console.log(node.classList)
    node.classList.remove('item1')
    console.log(node.classList)
    node.classList.toggle('item1')
    console.log(node.classList)
    node.classList.toggle('item1')         //toggle:沒有的話新增，有的話移除
    console.log(node.classList)
    */
```
```
    /*className

    const node = document.querySelector('.item__child,item1')
    console.log(node.className)
    node.className = 'item__child item1 sp'
    console.log(node.className)
    node.style.background = 'yellow'       //style的用法
    */
```
## 屬性: getAttribute() 取得, setAttribute() 設定
```
/*改變屬性，取的屬性

    const node = document.querySelector('.item__child,item1')
    console.log(node.getAttribute('data-value'))
    node.setAttribute('data-value',3)
    console.log(node.getAttribute('data-value'))
    */
```    
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/2e0d47e4-a375-40c4-a006-65196d5fca78" />

## 內容: innerHTML , innerText

* innerHTML : 回傳整串 String ,回傳一段 HTML 的純文字   
* innerText : 回傳內部文字

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/e2adf042-7f49-41cb-bdb5-45b5507d1042" />   
 
```
// const node = document.querySelector('.item__child,item1')
    // console.log(node.innerText)
    // const node = document.querySelector('.item.item1')
    // console.log(node.innerHTML)                       //回傳一段HTML的純文字

```
## template string 直接換行的方法
```
const node = document.querySelector('.item.item1')
    node.innerHTML= `
        <div>1</div>
        <div>2</div>
        <div>3</div>
        <div>4</div>
    `                                      //template string  "` `"  這樣可以直接換行
    console.log(node)
```

## 記帳小程式
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>記帳程式</title>
</head>

<style>
    .up{
        color: red;
    }
    .down{
        color: green;
    }
</style>

<body>
    <h1>記帳程式</h1>
    <input type="number" name="item" placeholder="品項">
    <input type="number" name="cost" placeholder="金額">
    <div class="item">
        <span>小白菜</span>
        <span>-30</span>
    </div>
    <div class="item">
        <span>薪水</span>
        <span>22000</span>
    </div>
    <div class="item">
        <span>狀獎</span>
        <span>500</span>
    </div>
    <div class="item">
        <span>小白菜</span>
        <span>-30</span>
    </div>
</body>

<script>
    document.querySelectorAll('.item span:last-child').forEach(node =>{
        node.setAttribute('data-value', node.innerText);
        if(Number(node.getAttribute('data-value')) > 0){
            node.classList.add('up')
        }else node.classList.add('down')
    })
</script>
</html>

```


# 《JavaScript 5-3.5 網頁元素 DOM 操作 新增跟刪除 DOM 元素》`記帳小程式`
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/c3ccddc7-7495-49c5-a577-d1c6432a4154" />  

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/96f14407-0875-4e17-b196-3d63ac2d7839" />    
<img width="900" height="auto" alt="image" src="https://github.com/user-attachments/assets/55538f74-c6f6-4d45-a861-97bf22a007be" />    
<img width="900" height="auto" alt="image" src="https://github.com/user-attachments/assets/12e32aed-c84d-44bd-8290-946fb0b71f0d" />   

## 記帳小程式
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>記帳程式</title>
</head>

<style>
    .up{
        color: red;
    }
    .down{
        color: green;
    }
</style>

<body>
    <h1>記帳程式</h1>
    <input type="number" name="item" placeholder="品項">
    <input type="number" name="cost" placeholder="金額">
    <div class="container">
        <div class="item">
            <span>小白菜</span>
            <span>-30</span>
        </div>
        <div class="item">
            <span>薪水</span>
            <span>22000</span>
        </div>
        <div class="item">
            <span>狀獎</span>
            <span>500</span>
        </div>
        <div class="item">
            <span>小白菜</span>
            <span>-30</span>
        </div>
    </div>
</body>

<script>
    document.querySelectorAll('.item span:last-child').forEach(node =>{
        node.setAttribute('data-value', node.innerText);

        if(Number(node.getAttribute('data-value')) > 0){
            node.classList.add('up')
        }else node.classList.add('down')
    })

    const node = document.querySelector('.container');
    const newEle = document.createElement('div');
     newEle.innerHTML = `
        <span>青江菜</span>
        <span class="down">-40</span>
    `
    node.appendChild(newEle);
</script>
</html>
```



# 《JavaScript 5-3.6 網頁元素 DOM 操作 JavaScript Event 機制》 `記帳小程式,監聽器`    
<img width="400" height="auto" alt="image" src="https://github.com/user-attachments/assets/3468e036-5f73-49a4-9ae9-249a860ee37c" />    

## addEventListener加一個事件監聽器

`預設在 addEventListener 裡面 callback function 的第一個參數，都會是 event object 的資訊`   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/1a28eb87-6b50-42de-b5ce-1d974946b812" />   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/28256407-9890-42a2-8350-5fb7806885ed" />   
<img width="900" height="auto" alt="image" src="https://github.com/user-attachments/assets/db6f0e7b-0c47-4788-873f-0e8a60097117" />   

##  記帳小程式
```
 /*document.querySelector('.item span:last-child').addEventListener('click',(evt)=>{
        console.log(evt.target)
        evt.stopPropagation();
    })
    document.querySelector('.item').addEventListener('click',(evt)=>{console.log('test')})
    */

   /*
   document.querySelectorAll('.btn.delete').forEach(ele =>
        ele.addEventListener('click',()=>{console.log('test')})
    )
        */

    document.querySelector('.container').addEventListener('click',(evt)=>{
        if(evt.target.classList.contains('delete')){
            evt.target.parentNode.parentNode.removeChild(evt.target.parentNode);
        }
    })
```



# 《JavaScript 5-3.7 網頁元素 DOM 操作 事件種類》`記帳小程式`
```
  // ${inputs[1].value > 0 ? 'up':'down'   ,條件判斷 ? 條件成立(True)時的值 : 條件不成立(False)時的值
```
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/ef04d03b-5998-430a-9bbb-bd61cf3d5a78" />

### 滑鼠點擊
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/17f56e66-6f95-488d-bd18-320f9f7a7b19" />
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/ab945e8b-dd1f-4346-9abe-821d01b11a95" />

```
click可以分解成mousedown,mouseup 
mouseover (滑過去沒有點擊)可以分解成 mouseenter, mouseleave
```
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/fbe61b0b-a63e-4414-97fa-ef2bfa345e6f" />

### 鍵盤偵測

* keypress:會連續偵測
* keyup , keydown:會分段偵測

## 視窗之類的變動
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/363ae7cd-e0ec-4e2a-8d12-c300dcf07cb2" />
