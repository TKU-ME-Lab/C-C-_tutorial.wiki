## 迴圈類型
    for 計數型迴圈
    while 前測試迴圈
    do-while 後測試迴圈

## while迴圈

    while(條件式)
    {
      程式敘述;
      .....
     }

![C 2.2.1]()

    #include<iostream>

    using namespace std;
    
    void main()
    {
      int i=0,sum=0;

      while(i <= 10)
      {
        sum += i;
        i++;
       }
        cout <<"1+2+3+...+10 ="
             << sum <<endl;

        system("pause");
        return;
       }

## do...while

    do
    {
      程式敘述;
      ......
    }while(條件式);


![c 2.2.2]()

    #include <iostream>

    using namespace std;

    void main()
    {
	int i = 0, sum = 0;
	do
	{
          sum += i;
	  i++;
	}
      while (i <= 10);
	cout << " 1 + 2 + 3 + ... + 10 = "
	     << sum << endl;

	system("pause");
	return;
     }

## for迴圈
迴圈語法如下:

    for(起始運算式;測試條件式;遞增運算式)
    {
      程式敘述;
      .....
     }


![c 2.2.3]()

    #include <iostream>

    using namespace std;

    int main()
      {
	  int i,sum = 0;
	  for (i = 0;i <= 10;i++)

            sum += i;

	  cout << " 1 + 2 + 3 + ... + 10 = "
	  	<< sum << endl;

	  system("pause");

	  return 0;
       }

## 巢狀for迴圈
語法如下
    for(i=0;i<10;i++)
    {
       for(j=0;j<10;j++)
       {
         程式敘述;
         .....
        }
     }

## break
