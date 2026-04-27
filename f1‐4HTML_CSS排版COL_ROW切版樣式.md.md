# 《HTML.CSS排版 COL.ROW切版樣式》格線系統
影片看2-3.5  
格線系統用12格線去作單位

## 三欄式寫法 (.col-4)
### HTML 
```    
<div class="container"> 
     <div class="row">  
          <div class="col">111</div>  
          <div class="col">222</div>  
          <div class="col">333</div>  
      </div>  
 </div>
```
### CSS (container 置中版)
```
.container{ 
   width: 992px;  
   margin: 0 auto; 
   display: block;  
   border:1px solid #000;  
   height: 100%;
}
```
/* grid */
```
.row{ 
   border: 1px solid#000;  
}
```
```
.col-4{ 
  /* 切三版的 */ 
   float: left;   
   width: 33.333333%;  
   border: 1px solid#000;  
}
```
## 多個col一起的寫法
```
.col-4,.col-6{  
   float: left;  
   border: 1px solid red;  
   height: 300px;  
   padding-left: 16px; 
   padding-right: 16px;  
}
.col-4{ 
    width: 33.333333%;  
} 
.col-6{  
   width: 50%;  
}  
```
## 高度消失、清除浮動方式
### 1.clearfix方法
    
缺點:目的模糊，不知道為什麼要放這個
```  
<div class="container">  
      <div class="row">  
            <div class="col">111</div>  
            <div class="col">222</div>  
            <div class="col">333</div>  
            <div class="clearfix"></div>   **放一個東西擋住，但意思不明確
      </div>  
</div>
```
###  2.row寫法     較頃向這個寫法   使用偽元素:after
```   
.row{   
    border: 1px solid#000;    
    }
.row:after{  
        content: ‘ ‘ ;  
       display: block ;  
       clear: both ;  
    }
```


# 響應式版面配置大中小  col-lg-6,.col-lg-4,.col-lg-3,.col-lg-12  ,快捷 Ctrl+Shift+f 可以取代修改
```
.col-md-6,.col-md-4,.col-md-3,.col-md-12,
.col-sm-6,.col-sm-4,.col-sm-3,.col-sm-12
```
```
/* container 置中版 */

.container{
    border: 3px solid#a11e1e;
    width: 100%;
    max-width: 1440px;
    margin: 0 auto;
    padding-left: 16px;
    padding-right: 16px;
}

.btn{
    background-color: #ffcc22;
    display: inline-block;
    vertical-align: top;
    font-size: 20px;
    line-height: 24px;
    padding: 15px;
    bottom: 20px;
    /* border: 1px solid #000; */
    color: #000;
    border-radius: 6px;
    transition: all 0.3s;
}

.btn:hover {
    background-color: #e6b800;
}

.btn a {          
    text-decoration: none;      
    display: inlinx-block;
}

@media screen and (max-width: 1020px){
    .btn{
        font-size: 15px;
        padding: 8px;
        bottom: 10px;
    }
}

/* grid */

.row{
    margin-left: -16px;
    margin-right: -16px;
}

.row:after{
    content:'';
    display: block ;
    clear: both ;
}
```
```
.col-lg-6,.col-lg-4,.col-lg-3,.col-lg-12,
.col-md-6,.col-md-4,.col-md-3,.col-md-12,
.col-sm-6,.col-sm-4,.col-sm-3,.col-sm-12{
    border: 1px solid red;
    float: left;
    padding-left: 16px;
    padding-right: 16px;
}
.col-lg-3{
    width: 25%;
}
.col-lg-4{
    width: 33.3333333%;
}
.col-lg-6{
    width: 50%;
}
.col-lg-12{
    width: 100%;
}

@media screen and (max-width: 768px){
    .col-md-3{
        width: 25%;
    }
    .col-md-4{
        width: 33.3333333%;
    }
    .col-md-6{
        width: 50%;
    }
    .col-md-12{
        width: 100%;
    }
}

@media screen and (max-width: 540px){
    .col-sm-3{
        width: 25%;
    }
    .col-sm-4{
        width: 33.3333333%;
    }
    .col-sm-6{
        width: 50%;
    }
    .col-sm-12{
        width: 100%;
    }
}
```