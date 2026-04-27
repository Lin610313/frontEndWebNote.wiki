# @media 特殊符號寫法   ≡  ＋  －

## 屬性選擇器
```
[class^=”col-”]:last-child .service-item{
    margin 0;
}
```
## ≡  
### HTML  (範例)
```
 <a href="#!" class="menu-toggle"></a>
        <span></span>
        <span></span>
        <span></span>
```
### CSS  (範例)
```
/* menu-toggle */
.navbar .menu-toggle{
    width: 48px;
    height: 48px;
    /*border: 1px solid #fff;*/
    float: right;
    margin-top: 8px;
    display: none;
}

@media screen and (max-width: 768px){
    .navbar .menu-toggle{
        display: inline-block;
    }
}

.navbar .menu-toggle span{
    display: block;
    width: 32px;
    height: 2px;
    background-color: #d5a26f;
    position: absolute;
    left: 50%;
    transform: translate(-50%,0);
}

.navbar .menu-toggle span:nth-child(1){
    top: 12px;
}

.navbar .menu-toggle span:nth-child(2){
    top: 22px;
}

.navbar .menu-toggle span:nth-child(3){
    top: 32px;
}
```

