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