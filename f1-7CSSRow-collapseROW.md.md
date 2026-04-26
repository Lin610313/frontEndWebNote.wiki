# 《CSS Row-collapse》ROW塌陷去除中間間隔

### HTML  (範例)
```
<div class="container-fluid">
       <div class="row row-collapse">
           <div class="col-4">
               <div class="card"></div>
           </div>
           <div class="col-4">
               <div class="card"></div>
           </div>
           <div class="col-4">                    
                  <div class="card"></div>
           </div>
       </div>
   </div>
```
### CSS  (範例)
```
.container-fluid{
   display: block;
   border: 1px solid#000;
   height: 100%;
   width: 100%;
}

.row-collapse{
   margin-left: 0;
   margin-right: 0;
}

.row-collapse .col-4,.col-6{
(去除padding)
   padding-left: 0;
   padding-right: 0;
}
```

**以上要注意權重**