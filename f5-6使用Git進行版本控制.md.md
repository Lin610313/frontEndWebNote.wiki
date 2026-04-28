# 《JavaScript 5-6.1.2.3.4 使用 Git 進行版本控制 安裝》
```
+  是更動添加的
-  是少的部分(新的版本沒有的)
```
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/dab864c1-52e8-4808-8c15-c08446483b40" />

## 分散式與集中式
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/fc5eae74-eaf2-4339-a8c3-225335e73d6f" />

## 安裝
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/ecb88d97-77d2-488c-a382-060410b90b01" />
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/7290c94f-0f09-43d4-ad9d-97e901ad2236" />
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/401d68da-15bb-4614-a153-4e896dfe689b" />

### chocolatey 要怎麼下載 git 套件? (要在管理員裡面執行)
```
1. choco -v    
2. choco install git -y     
3. git --version(須重開管理員)
```    
**Git Bash就是透過 command line來操作Git的方法**   
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/c46416ac-9e55-4014-a7bd-b1f924ad3520" />

`git config --global --list`   (--list 檢查是否有設定)   
<img width="500" height="auto" alt="image" src="https://github.com/user-attachments/assets/d8e3d375-1092-4deb-9d5f-638095ebc291" />

### 可以更改設定   
<img width="500" height="auto" alt="image" src="https://github.com/user-attachments/assets/a6807bc6-afdd-4464-b28c-a3bb82dbb7aa" />

當一個專案需要加入多個不同人時，要做的設定方法
不是所有資料都被Git追蹤，而是想要被Git追蹤的資料夾都需要特別做一個**初始化處理**

```
git init
git config
```
<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/fd21b5bc-9203-4bd0-b7ff-da7e838c40b3" />   

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/0783d460-bbf7-4cff-afb7-86f36b69e0ba" />
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/95295f15-1a29-4feb-ac71-be818e6799a1" />


### 第一次的時候
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/b4ae8656-e0bc-419a-8b6b-c76c9a56ac91" />

### 再次修改
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/502c8d13-63b2-438c-bea6-ce534236e846" />

<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/fe9915e0-c129-4fde-b1e0-eb99ff25ee34" />    


* HEAD 會紀錄最新的版本是什麼
* config 是關於git的設定資料
* Branches 分支
* hooks 自動化部屬會用到



# 《JavaScript 5-6.5-9 git基本觀念與命令列操作》修改 && 分支 (Branch) && 合併 && 暫存

* branch（分支）才是「分支」
* merge（合併）不是分支，是一個「動作」
 
* git  status  :  查看所有檔案狀態
* git add 加上檔名  :  要加進去 Staging area 的檔案

如果一次要add很多東西的話用 `  git add .   ` 就可以一次將 Staging area 的所有東西上傳

git commit  :  沒寫的話會全部打包成一個版本

然後會進入 VI 的編輯器，因為沒寫 commit 要加上什麼訊息，要求輸入 commit 的 message

### VI 的編輯器
按 i 進入編輯模式 ， 按`  :w ` 存檔
離開 VI 的方式  按 esc 然後` :q`
有更動的話會需要儲存 輸入 ` :q!  ` 就可以離開

* git commit -m  “  (內容什麼都可以)     “          //表示要加入message
* git log  :  會記錄commit的資訊
* staging 是集貨區
* report 是儲存區
* commit 是把staging的東西打包放進 repport

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/4f22539e-9e4b-4abf-b6ce-b096aa3df733" />
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/79fba6e1-27f9-434e-bbdb-6cdb4bce420c" />


## 分支方式
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/fe7bc002-2af3-46b6-887e-ef693b0bafc4" />

## 合併
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/541556a1-0e63-4295-ab61-20606bc64470" />

## no fast forward 想要有分支，不要快轉合併，就要用  `$ git merge --no-ff`

不然會直接連起來     
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/01ff890b-3fe2-415a-a53c-7370f1f02f45" />
```
分支連起來的時候會有衝突, ` * `  是分支的地方        
```
**可以直接在 git 圖形介面 creat new branch 也就是開新的分支**    
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/53b7eec1-2a3c-4ef4-8077-16e2374ab09e" />

**要切換分支必須當前分支都 commit 才可以切換， git status 不能有檔案**
**但如果還沒設計完又必須要切到別的分支的話，就會用到暫存**





# 《JavaScript 5-6.9 遠端操作及Github介紹》建立一個遠端git repository 多人合作開發
## origin遠端
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/be871395-fffc-479b-b6f6-6eb40e884778" />


# Git push &&  pull

到 Github 的 code 然後 clone 網址    

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/ca5190b1-0056-4988-8625-9509fbd8a180" />

在git bash裡面 輸入git clone複製的網址    

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/fc6e038e-1b1a-48ba-9083-766f81433444" />

Git 的 issues 會寫下專案開發那些新功能，或是解決了什麼問題都會寫在 issues

## fork「把整個專案複製一份到你自己的帳號底下」直接點擊就可以了

如果想要貢獻一個專案的話，可以先fork一部分內容到自己的介面去做開發，寫完之後覺得內容可以加入他的官方版本的話，
可以提出 Pull request (在git的head的地方)，如果對方審核通過，就會加入你的修改內容

## 在 commit message 加入 # 數字 會有超連結的動作，進入 Pull request 裡面，方便查看對話及內容
<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/f852a1bd-6781-4e1f-8fef-e889fff19a4b" />
