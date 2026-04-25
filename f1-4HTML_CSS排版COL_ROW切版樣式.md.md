# 《HTML.CSS排版 COL.ROW切版樣式》

影片看2-3-5

格線系統用12格線去作單位

三欄式寫法就是.col-4

### HTML         三欄式寫法

<div class="container">

           <div class="row">

               <div class="col">111</div>

               <div class="col">222</div>

               <div class="col">333</div>

           </div>

       </div>

### CSS         三欄式寫法

/\* container 置中版 \*/

.container{

   width: 992px;

   margin: 0 auto;

   display: block;

   border:1px solid #000;

   height: 100%;

}

/\* grid \*/

.row{

   border: 1px solid#000;

}

.col-4{

   /\* 切三版的 \*/

   float: left;

   width: 33.333333%;

   border: 1px solid#000;

}

### 多個col寫法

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

## 高度消失、清除浮動方式

- clearfix方法
    

1. 缺點:目的模糊，不知道為什麼要放這個
    

<div class="container">

           <div class="row">

               <div class="col">111</div>

               <div class="col">222</div>

               <div class="col">333</div>

               <div class="clearfix"></div>

           </div>

       </div>

- row寫法     較頃向這個寫法   使用偽元素:after
    
    .row{
    
       border: 1px solid#000;
    
    }
    
    .row:after{
    

        content: ‘ ‘ ;

        display: block ;

        clear: both ;

    }