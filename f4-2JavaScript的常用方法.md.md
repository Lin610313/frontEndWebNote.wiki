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
