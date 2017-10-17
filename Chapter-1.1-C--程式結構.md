![](https://github.com/TKU-ME-Lab/C-C-_tutorial/blob/master/Picture/C_C%2B%2B/C1/C1.7.png)

前置處理區提供敘述再入程式所需的標頭檔,因此前置處理區必須置於main函數宣告之前.


![](https://github.com/TKU-ME-Lab/C-C-_tutorial/blob/master/Picture/C_C%2B%2B/C1/C1.3.png)

//....及/*.....*/   為註解的意思


![](https://github.com/TKU-ME-Lab/C-C-_tutorial/blob/master/Picture/C_C%2B%2B/C1/C1.2.png)


將標頭檔案插入程式之內,例如因cout與cin函數不包含於C++語言核心的函數,而是屬於輸入/輸出串列資料庫的一個函數,
cout定義在iostream標題檔案中的函數,所以使用cout及cin必須先插入iostream到程式內.


![](https://github.com/TKU-ME-Lab/C-C-_tutorial/blob/master/Picture/C_C%2B%2B/C1/C1.4.png)


傳回型態 main ( 參數 )

{


return 傳回值; 

}

每個C++程式都是由一個或多個函數組成的,所以都包含main()函數
傳回型態表示函數傳回的資料型態,若傳回值為void表示不傳回任何值給作業系統
參數則是作業系統傳給main的值,若為void則表示這個函數不接受任何參數


![](https://github.com/TKU-ME-Lab/C-C-_tutorial/blob/master/Picture/C_C%2B%2B/C1/C1.6.png)

*延伸閱讀


argc為整數,用來統計執行程式時送給main函數的命令列引數的個數:而argv[]:為字串陣列,用來存放指向字串引數的指標陣列每一個元素指向一個引數
Argc,argc這兩個引數一般用在命令列顛義氣時有用,
