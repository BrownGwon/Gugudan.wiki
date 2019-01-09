## Java 반복문 
 *  While 문법
 ```
import java.util.Scanner;

public class Gugudan2and3 {
	public static void main(String[] args){
		
		//6단  while 문으로 구현
		
		int i = 1 ; //초기값 
		while(i < 10)//조건값{
			System.out.println(6 * i);
			i = i + 1;// i++ // 증가값
		}
		
  ``` 

*  While 단점
1.  초기값 조건값 증가값이 코드상 다른 코드로 인해 떨어지거나 사이에 무수히 많은 코드들이 있으면 가독성이 매우 떨어짐
2.  For문의 비하여 코드 수가 많음.




***



 *  For 문법
 ```
import java.util.Scanner;

public class Gugudan2and3 {
	public static void main(String[] args){
		
                for(int j = 1; j < 10; j++)//초기, 조건, 증가 {
			System.out.println(1 +  j);
			
		} 
		
		
  ``` 

*  For 단점
1.  While 보다 살짝 이해하기 힘들수도 있지만 이사실 단점은 잘 모르겠음 While에 비교해 봐도 좋음.



