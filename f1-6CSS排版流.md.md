# 《CSS排版流》

查找項目:`ctrl+f `   
使用中文的編碼宣告:`@charset "utf-8"; `

## 文件開頭說明

- Page name (檔案名稱)     
- Copyright 2020(著作權)     
- Author(作者)      
- Licensed(遵守什麼規範)  
    
###  Content
```
/* --------------------------  
           Content            
 -------------------------- */     
```
    
- Content ............ You are reading it!  
- Globel ............ Set common styles      
- Layout ............ Set grid styles      
- Component ............ Set component styles     
- Pages……..different pages styles         
- Utility ............ Set some tools style
    
### Globel 全域
```
/* ------------------------- *\  
       Globel 全域
\* ------------------------- */
```
```
*{ box-sizing: border-box; position: relative; }  
html,body{ font-family: '微軟正黑體', arial; }   
h1,h2,h3,h4,h5,h6,p{ margin: 0; }   
ul{ margin: 0; padding: 0; list-style: none; }
a{ text-decoration: none; color: #333; }
```

### Layout col,row
```
/* -------------------------- *\ 
      Layout   col,row
\* -------------------------- */
```
/* grid system */

### Component   class
```
/* -------------------------- *\ 
      Component   class
\* -------------------------- /
```

*相關連結[《Html、CSS基礎概念介紹》筆記](f1‐2Html、CSS基礎概念介紹筆記.md)


## 權重

權重由小到大，較常重複的小元件寫上面

ex:    ` .btn{ }`    `.navber{ }`    `.navber  .btn{ }`

/* btn */  
/* image container */  
/* mask-dark */  
/* hero */  
/* navbar */  
/* menu-toggle*/ .  
/* close-btn */  
/* jumbotron */  
```
/* about-preview */   
@media screen and (max-width: 768px){   
.about-preview{ margin-bottom: 48px; } }    
.about-preview .title{ font-size: 32px; color: #333; margin-bottom: 24px; margin-top: 80px; }    
@media screen and (max-width: 960px){    
.about-preview .title{ margin-top: 0px; } }    
.about-preview .para{ font-size: 16px; line-height: 32px; text-align: justify; color: #333; margin-bottom: 24px; }   
 
/* section-intro */  

/* service-item */   
@media screen and (max-width: 768px){    
.service-item{ margin-bottom: 48px; }    
/* 屬性選擇器 */    
[class^="col-"]:last-child .service-item{ margin-bottom: 0; }   
 /*.service-item:last-child{ margin-bottom: 0; }*/ }    
.service-item .preview{ padding-top: 16px; }    
.service-item .title{ font-size: 24px; color: #333; margin-bottom: 8px;}   

/* reservation */   
/* menu-list */   
/* contact-info */   
/* footer */   
```

###  Pages
```
/* -------------------------- *\   
            Pages
\* -------------------------- */
```
/*homepage   
/*about  

### Utility
```
/* -------------------------- *\ 
           Utility
\* -------------------------- */
```
```
/*  .clear fix{ }    
.lg-hidden{ display: none; }   
@media screen and (max-width: 768px){   
.lg-hidden{ display: block; }   
.lg-display{ display: none; } }  
```


