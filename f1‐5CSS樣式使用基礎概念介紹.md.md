# 《CSS樣式使用基礎概念介紹》

### html&&css連結<link>  
`<link rel=”stylesheet” href=”./style.css”>`  
`<link rel="stylesheet" href="css/normalize.css">`(網頁初始化)讓不同瀏覽器可以一致  
`<link rel="stylesheet" href="css/style.css">`  

### 選擇器{ 樣式屬性：設定值; }

`element`     元素選擇器  
`.class`     類別選擇器  
`#id `        ID 選擇器  

## Globel全域選擇器
```
*{ box-sizing: border-box; 
    border:1px solid #000;  
}   
```
( ` * ` 表示選取所有標籤)


## CSS樣式

width: 數值+單位; (寬度設定)    
height: 數值+單位; (高度設定)    
border: 大小 種類 色碼; (邊界)    
margin: 數值+單位; (外距)    
padding: 數值+單位; (內距)     


background-color: 色碼; (背景色)  
background:linear-gradient(色號 , 色號); (線性 漸層色)  
color: 色碼; (文字顏色)  
font-weight:數值; (文字粗細)  
font-size: 數值+單位; (文字字級)  
font-family: 數值+單位; (文字字型)  
letter-spacing: 1px; (字母間距)  
line-height: 倍率或數值; (行高)  

text-align: left | center | right; (文字對齊)justify(自訂義 讓文字切齊)  
text-shadow: x座標 y座標 模糊值 擴散值 顏色; (文字陰影)  
text-decoration:none; (移除底線)超連結預設  
box-shadow: x座標 y座標 模糊值 擴散值 顏色; (陰影)  
box-sizing:border-box; (寬度高度、內容區域、內距、邊界)  



### 相關內容
[《小元件Thumbnail-2-4Background屬性》切版起手式]  
[overflow - 《CSS 2-1.1 盒模型》]