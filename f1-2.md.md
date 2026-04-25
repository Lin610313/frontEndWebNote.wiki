# 《Html、CSS基礎概念介紹》筆記

<標籤名稱>內容 ( 文字或下一層標籤 ) </標籤名稱>

“標籤 + 內容 = 元素” 

## a標籤

` <a href =“連結位址”> 超連結文字 </a> `

## 選擇器 CSS

選擇器{ 樣式屬性：設定值; }

element  元素選擇器

.class       類別選擇器

#id          ID 選擇器

## 權重規則

為避免互相影響可以多套父層結構，避免設定到其他東西

權重比數越大，越不會被蓋掉，建議多用element,class  
錯誤會有驚嘆號，沒有驚嘆號卻被畫掉就是權重問題  
一般情況下後寫會蓋過前面寫的，但要注意權重

1.“後寫的樣式會寫掉前面的樣式” ([pdf](zotero://open-pdf/library/items/JVC5XKS4?page=24))

2.“權重最大 0 - 0 - 0 - 0 - 0 權重最小” ([pdf](zotero://open-pdf/library/items/JVC5XKS4?page=25))

“!important” ([pdf](zotero://open-pdf/library/items/JVC5XKS4?page=25)) “style” ([pdf](zotero://open-pdf/library/items/JVC5XKS4?page=25)) “#id .class element” ([pdf](zotero://open-pdf/library/items/JVC5XKS4?page=25))

ex:

colorpalette .color{  }

- !important     1-0-0-0-0
    

div{

    width:300px !important;

}

- style    0-1-0-0-0
    

<div id=”John” class=”colorpalette” style\=”width:600px”></div>

- #id    0-0-1-0-0
    

#John{

    width:1200px;

}

- .class   0-0-0-1-0
    

.colorpalette{

    width:400px;

}

- element   0-0-0-0-1
    

p{

    margin-left:50px;

}

