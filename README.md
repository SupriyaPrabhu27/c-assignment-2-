# c-assignment-2-
# SUPRIYA PRABHU 
# 212224240165
# 1. Write a C program to traverse a 2D matrix and print the values until a negative number is found. Use break statement.
```
#include <stdio.h>

int main() {
    int a[3][3] = {{1,2,3},{4,-5,6},{7,8,9}};
    
    for(int i=0;i<3;i++){
        for(int j=0;j<3;j++){
            if(a[i][j] < 0)
                break;
            printf("%d ", a[i][j]);
        }
    }
    return 0;
}


```
## OUTPUT 

<img width="617" height="151" alt="image" src="https://github.com/user-attachments/assets/6379273b-b926-460a-b6ab-aa7e31593580" />


# 2. Write a C program to print the numbers from 1 to 100 but avoid printing multiples of 3 and number containing digit 5(5,15,25,35,..). Use continue in the program.


```
#include <stdio.h>

int main() {
    for(int i=1;i<=100;i++){
        if(i%3==0 || i%10==5 || i/10==5)
            continue;
        printf("%d ", i);
    }
    return 0;
}


```


# OUTPUT 

<img width="799" height="198" alt="image" src="https://github.com/user-attachments/assets/5fd74d95-d45c-455f-86ce-c030d304c265" />


# 3. Write a C program that performs division of two user inputs and uses goto  to handle errors like division by zero or invalid input by redirecting control for re-entry.


```


#include <stdio.h>

int main() {
    int a,b;

start:
    printf("Enter two numbers: ");
    if(scanf("%d %d",&a,&b)!=2){
        printf("Invalid input!\n");
        while(getchar()!='\n');
        goto start;
    }

    if(b==0){
        printf("Division by zero not allowed!\n");
        goto start;
    }

    printf("Result = %d\n", a/b);
    return 0;
}


```

# OUTPUT


<img width="597" height="266" alt="image" src="https://github.com/user-attachments/assets/61ebdc24-b4e5-4e4a-9674-c7ed8e1d0e22" />

# 4. Write a C program for a number guessing game where the loop continues for wrong guesses, breaks on a correct guess, and exits the program using return if the user enters -1.


```


#include <stdio.h>

int main() {
    int secret = 7, guess;

    while(1){
        printf("Enter guess (-1 to exit): ");
        scanf("%d",&guess);

        if(guess == -1)
            return 0;

        if(guess == secret){
            printf("Correct guess!\n");
            break;
        }
        else
            printf("Wrong guess!\n");
    }
    return 0;
}

```

# OUTPUT 


<img width="643" height="322" alt="image" src="https://github.com/user-attachments/assets/56b82e30-b4d8-4904-a829-e4db82cbfc7d" />

# 5. Write a C program that iterates through an array and, within a loop, uses continue  to skip negative elements, break when a zero is encountered, and return to exit the program if an element greater than 100 is found, then print the resulting behavior for the array {10, -5, 20, 0, 150, 30}.


```

#include <stdio.h>

int main() {
    int arr[] = {10, -5, 20, 0, 150, 30};
    int n = 6;

    for(int i = 0; i < n; i++) {

       
        if(arr[i] < 0) {
            continue;
        }

        
        if(arr[i] > 100) {
            printf("\nElement greater than 100 found. Exiting program.\n");
            return 0;
        }

       
        if(arr[i] == 0) {
            printf("\nZero encountered. Breaking loop.\n");
            break;
        }

       
        printf("%d ", arr[i]);
    }

    printf("\nProgram finished.\n");
    return 0;
}


```

# OUTPUT

<img width="516" height="188" alt="image" src="https://github.com/user-attachments/assets/95c9577e-f34f-437f-963e-b5cd860b2ee6" />



