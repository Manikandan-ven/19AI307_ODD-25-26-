# Ex.No:1(B) CONDITIONAL STATEMENT
          - Print "Strong Code".
     c. Else:
          - Print "Access Denied".
5. If 'code' is odd:
     - Print "Access Denied".
6. End the program.






## PROGRAM:
 ```
Program to implement a conditional statement using Java
Developed by: MANIKANDAN V
RegisterNumber: 212224230151
```

## SOURCE CODE:
```JAVA
import java.util.Scanner;

public class PirateCodeLock {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int code = sc.nextInt();

        if (code % 2 == 0) {
            if (code < 100) {
                System.out.println("Weak Code");
            } else if (code >= 100 && code <= 999) {
                System.out.println("Strong Code");
            }
            else
            {
                System.out.println("Access Denied");
            }
        } else {
            System.out.println("Access Denied");
        }
    }
}

```


## OUTPUT:
<img width="1253" height="395" alt="image" src="https://github.com/user-attachments/assets/4a2d9365-69a5-452d-bc72-f619377d3b5a" />


## RESULT:
Therefore,the program has been executed successfully.





