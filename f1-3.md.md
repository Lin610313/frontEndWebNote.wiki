# 《Html快捷標籤使用》

## 檔案宣告:  !+Tab

`<!DOCTYPE html>`  
`<!--語言屬性-->`  
`<html lang=’zh-TW’>`

## 註解: ctrl+/

`html<-- -->`

`css /*   */(小註解)`

`/*--------- *\`  
  `   大註解   `  
`\*--------- */`

同時更改兩個相同標籤:ctrl+D

直接換行:ctrl+Enter

向上換行:ctrl+shift+Enter

“撤消”ctrl+Z (ctrl+Y可以恢復ctrl+Z的結果)

反轉“撤消”功能撤消的最後一個命令或操作:ctrl+Y

較大的區塊切割用標籤`<div> </div>`(區塊用標籤)

## Class快捷

.加上class名稱可以直接產生一個div的class

`ex:  .hero  `  => ` <div class="hero"></div>  `

## Llorem 產生假文字

`<p></p>`(文字段落用標籤)

`假文字<p>lorem</p>     <p>lorem10</p>`(產生10個假文字)

`<span></span>`小節標籤(文字裝飾，Botton上的小文字)

`<a href=” ” target=”_blank”\></a>`超連結 (`target=”_blank”`新開分頁)

`<img src=” ./ ” alt=” ”>`圖片

\==========================================

`<b></b>`Bold粗體

`<strong></strong>`Strong強調粗體

`<i></i>`Italic斜體

`<em></em>`Emphasized強調斜體

`<s></s>`Strikethrough刪除線(代表著這段文字『不再正確(No longer correct)』)

`<del></del>`Delete刪除線

`<br></br>`Break換行

`<hr></hr>`Horizontal Rule水平線

`<u></u>`Underline底線

\=============================================

## 清單寫法

1.under list

`<ul>`  
    `<li>list1</li>  `               (內部也可以寫<a href….>)  
    `<li>list2</li> `                
    `<li>list3</li> `                         
`</ul>   `     

  顯示: 
<ul>
    <li>list1</li>
    <li>list2</li>
    <li>list3</li>
    <li>預設</li>                     
</ul> 

2.order list

`<ol>`  
   ` <li>list1</li> `   
   ` <li>list2</li> `                           
   ` <li>list3</li> `                           
`</ol>`

  顯示:  
<ol>  
    <li>list1</li>  
    <li>list2</li>  
    <li>list3</li>  
    <li>預設</li>
</ol>
    
## 去除前面的符號●、1.方法

使用 `list-style-type:none;`

- `none`（無符號）
    
- `disc`（預設圓點）
    
- `circle(空心圓)`
    
- `square(實心方塊)`
    
- `decimal`（數字）
    
- `decimal-leading-zero`（01, 02…）
    
- `lower-roman` / `upper-roman`（羅馬數字）
    
- `lower-alpha` / `upper-alpha`（英文字母）
    
- 自訂的 `counter-style`（CSS3 支援）
    
### ex:  
    `<ul style=”list-style-type:none”><li>…….`

`ul li{`  
    `list-style-type:none;`  
    `list-style-image:url(image/icon.gif);`             (放圖片)  
`}`

清除其他預設值:  
`ul{`  
  ` list-style:none;`  
    `margin:0;`  
    `padding:0;`  
`}`

\=============================================

## “表格寫法“table   ` <tr>`一個列    ` <td>`小內容     `<th>`預設文字標題(加粗)
`<table>  `  
    `<tr> `  
       `<td>內容1</td> `  
       `<td>內容2</td> `   
    `</tr> `   
    `<tr>  `  
       `<td>內容3</td>`   
       `<td>內容4</td>`    
    `</tr>`   
    `<tr>`  
       `<td>內容5</td>`   
       `<td>內容6</td>`   
    `</tr>`  
`</table>`

 顯示: 
<table><tr><td>內容1</td><td>內容2</td></tr><tr><td>內容3</td><td>內容4</td></tr><tr><th>內容5</td><th>內容6</td></tr></table>

\=============================================

# HTML5新標籤

## 表頭
`<header></header>`

## 表尾
`<footer></footer>`

## 區塊分割
`<section></section>`

`<article></article>`     (文章)

`<aside></aside>`         (旁邊欄位分割)**比div更有視覺提示**

## 多媒體使用   flash

`<video src=” ”></video>`           (影片)  
`<audio src=” ”></audio>`           (音訊)

## 內嵌用標籤    

`<iframe src=” ” frameborder=”o”></iframe> `   
`<iframe width=” ” height=” ” src=” ” frameborder=”o” allow=” ” allowscream>`    
`</iframe>複製嵌入程式碼(網路上的影片複製)`