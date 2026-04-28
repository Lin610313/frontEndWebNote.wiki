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