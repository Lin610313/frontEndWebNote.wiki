# 《JavaScript 4-2.1 常用的 number 方法Console》

基本計算: `+,-,\*,% `

### 內建library——Math
```
const foo = 90
let bar = 123.45

// 無條件進位
console.log(Math.ceil(1.26))

// 無條件捨棄
console. log(Math. floor(3.26))

// 四捨五入
console. log(Math. round(3.56) )

// 絕對值
console.log(Math.abs(-9999))

// 最大值、最小值
console.log(Math.max(1, 2, -4, 2, -6))  \==2
console.log(Math.min(1, 2, -4, 2, -6))  \==-6

// 指數、對數
console. log(Math. log2(3))
console. log(Math. log10(2))
console. log(Math.pow(3, 10))
console.log(Math.pow(3, 1/2) )

// 亂數
console.log(Math.random())              // 0 ~ 1 不包含 1
console.log(Math.random() \* 10)      // 0 ~ 10 不包含 10
console.log(Math.floor(Math.random() \* 10 + 1)) // Math.floor(1~ 11 不包含 11)-> 1~10 的随機整數

// 轉成字串
用e代表10的幾次
bar=123.45
console.log(bar.toExponential()) //科學記號    1.2345e+4(10的4次)
console. log(bar. toFixed(5))      ==123.45000 小數點後第幾位，5就是第5位
```

<img width="700" height="auto" alt="image" src="https://github.com/user-attachments/assets/ff88da4a-48d4-4f96-b52b-94234037b6d4" />



# 《JavaScript 4-2.2常用的 String方法 Console》(library)

## 命名方式
```
駝峰式: firstName (js)
snake case: first_name  (python)
```
## 跳脫字元
要用到的符號被用過了，要用跳脫字元告訴電腦
```
\n 換行
\t Tab
```
```
console.log(‘I am “piper”.‘)
console.log(“I am \“piper\”.”)
```

### template string模板化字串

`  ……${變數 }${ }${ }……${ }   `

將反折號   `   放在開頭結尾，負責處理變數和常數混合的問題    
<img width="500" height="auto" alt="image" src="https://github.com/user-attachments/assets/7af1b29d-03e5-4309-87ca-8cc41fddd989" />

```
const intro = `Hi! ${firstName} ${lastName} is from ${department} `
console.log(intro)   印出上面的東東
```

### 大小寫 (全部改成大小寫)toUpperCase,toLowerCase
```
console.log(intro.toUpperCase())
console.log(intro.toLowerCase())
```
### 查詢字的位置 (從0開始,顯示數字) 通常找第一次出現的字indexOf, lastIndexOf
```
console.log(intro. indexOf('Tom'))
console. log(intro. indexOf ('!'))
console. log(intro. indexOf('?'))    (找不到會變成負的)
console. log(intro. lastIndex0f('i'))   (找最後面出現的字)
```
### 查詢位置的字(顯示字)  charAt
```
character
console.log(intro.charAt(2))
console. log(intro.charAt(5))
```
### 子字串: substring      slice
```
console. log(intro. length)
console. log(intro.slice(3, 5))       // 含頭不含尾
console.log(intro.slice(4, 7))       // 含頭不含尾7會沒有
console. log(intro.slice(0, -1))     //-1是從後面數回來的第一個
console. log(intro. slice(-2))
console.log(intro.slice(0, 3))
```
### 切割split
```
console. log(intro. split(' ') )   //切空格的地方，變成array
console. log(intro. split('!') )
console.log(intro.split('Tom'))
```
### 替換replace
```
console. log(intro. replace('!', '?'))
```
### 包含單字indexOf,includes
```
console.log(intro. indexOf('Hello") >= 0)    // >=0就會是有這個字
console. log(intro. includes ('Hello' ))     // js預設
```
<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/35f2cbbd-f043-4604-821b-8e333da45fcf" />


[查詢字串 - JavaScript | MDN](https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Reference/Global_Objects/String)



# 《JavaScript 4-2.3常用的 array 方法 Console》(library)
```
const favoriteMovies = [
   ”海街日記”,
   “刺激1995”,
   “死仕”,
   “教父”
]
console. log (favoriteMovies)
```
### 長度length
```
console. log(favoriteMovies. length)
```
### 查詢第 N 個元素
```
console. log(favoriteMovies[4])
```
### 查詢元素在第 N個
```
console. log(favoriteMovies. indexOf ('Hello'))
```
### 判斷是否為 Array  
```
console. log(Array. isArray (123))
```
### 新增push()unshift()/删除pop()shift()
```
favoriteMovies.push("失速列車”)                (push從後面把東西加進去)
console. log(favoriteMovies)
const tailElement = favoriteMovies. pop()     (pop從後面把東西拿出來)
console. log(tailElement, favoriteMovies)
favoriteMovies.unshift(')                     (unshift從前面把東西加進去)
console. log(favoriteMovies)
const headElement = favoriteMovies. shift()   (shift從前面取出東西)
console. log(headElement, favoriteMovies)
```
<img width="400" height="auto" alt="image" src="https://github.com/user-attachments/assets/636d0516-e655-42a0-a2a8-702373f6423f" />

### 倒過來.reverse()  
```
favoriteMovies.reverse()
console. log(favoriteMovies)
```
### 排序sort(),utf8萬國碼排序所以中文排的可能會不一樣
```
favoriteMovies.sort()
console. log(favoriteMovies)
const loveMovies = favoriteMovies
console. log (loveMovies)
loveMovies.pop ()
console. log("loveMovies", loveMovies)
console. log("favoriteMovies", favoriteMovies)      因為他們倆個是共用的所以兩個會一起修改，所以下面pass by reference會是true
```
### pass by reference
```
console. log (loveMovies == favoriteMovies)   (true)
```

<img width="500" height="auto" alt="image" src="https://github.com/user-attachments/assets/e5d7ab74-e166-4cd4-9ab4-9050fdf4c519" />



# 《JavaScript 4-2.4常用的 Object 方法 Console》(library)

儘量使用console. log(employee.address.postCode)點的寫法，用中括號的比較不方便    
<img width="450" height="auto" alt="image" src="https://github.com/user-attachments/assets/cfcaac43-3053-4c34-9bc2-e3daf0787e51" />

const可以更改object裡面的值，但不能整個換掉，let可以    
<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/d753deac-64f1-4693-b331-9a52adb16f45" />
<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/409b55a3-13f9-4c73-87dc-eb46e226ed21" />


