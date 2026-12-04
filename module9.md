EXP NO:11 C PROGRAM TO DISPLAY STACK ELEMENTS USING AN ARRAY.

Aim:
To write a C program to display stack elements using an array.
Algorithm:
1.	Include Necessary Header Files
2.	Declare Global Variables
3.	Define the Display Function
4.	Main Function (or Other Relevant Code)
5.	Initialize the stack and top as needed.
6.	Perform stack operations (push, pop, etc.).
7.	Use the display function to visualize the stack's contents
 
Program:

```python
#include <stdio.h>

int stack[5] = {10, 20, 30};
int top = 2;

void display()
{
    int i;

    if (top == -1)
        printf("Stack is empty");
    else
    {
        for (i = top; i >= 0; i--)
            printf("%.2f\n", (float)stack[i]);
    }
}

int main()
{
    display();
    return 0;
}
```

Output:

<img width="198" height="247" alt="image" src="https://github.com/user-attachments/assets/09630f88-2e0a-4db3-8732-8bc4ea64a7f2" />




Result:
Thus, the program to display stack elements using an array is verified successfully.
 

EXP NO:12  PROGRAM TO PUSH THE GIVEN ELEMENT IN TO A STACK USING ARRAY.
Aim:
To create a C program to push the given element in to a stack using array.
Algorithm:
1.	Declare global variables for the stack size, top index, and the stack itself.
2.	Define the push function to add a floating-point number to the stack.
3.	Initialize the stack size, top index, and the stack itself.
4.	Call the push function as needed.
 
Program:
```python
#include <stdio.h>

float stack[5];
int top = -1;

void push(float x)
{
    if (top == 4)
        printf("Stack Overflow");
    else
    {
        top++;
        stack[top] = x;
    }
}

int main()
{
    push(10.10);
    push(20.20);
    push(30.30);

    printf("Stack elements:\n");

    while (top != -1)
    {
        printf("%.2f\n", stack[top]);
        top--;
    }

    return 0;
}
```
Output:

<img width="248" height="237" alt="image" src="https://github.com/user-attachments/assets/f91034e6-f38f-4a6a-b86c-385685c6185b" />



Result:
Thus, the program to push the given element in to a stack using array is verified successfully


 
EXP NO:13 C PROGRAM TO DISPLAY QUEUE ELEMENTS USING ARRAY.
Aim:
To write a C program to display queue elements using array

Algorithm:
1.	Declare global variables for the queue, rear, front, and iteration.
2.	Define the display function to print the elements of the queue.
3.	Initialize the queue, rear, and front as needed.
4.	Call the display function and perform other queue operations as needed.
 
Program:

```python
#include <stdio.h>

float queue[5] = {10.10, 20.20, 30.30};
int front = 0, rear = 2;

void display()
{
    int i;

    if (front == -1)
        printf("Queue is empty");
    else
    {
        for (i = front; i <= rear; i++)
            printf("%.2f\n", queue[i]);
    }
}

int main()
{
    display();
    return 0;
}
```

Output:


<img width="218" height="236" alt="image" src="https://github.com/user-attachments/assets/82d267fd-45d7-46f6-a4e8-70bc0ed9989a" />



Result:
Thus, the program to display queue elements using array is verified successfully.


 
EXP NO:14 C PROGRAM TO INSERT ELEMENTS IN QUEUE USING ARRAY.
Aim:
To write a C program to insert elements in queue using array.

Algorithm:
1.	Declare global variables for the size, rear, front, and the queue itself.
2.	Define the enqueue function to add a float to the queue.
3.	Initialize the rear, front, and size of the queue as needed.
4.	Call the enqueue function as needed.

Program:

```python
#include <stdio.h>

float queue[5];
int front = -1, rear = -1;

void enqueue(float x)
{
    if (rear == 4)
        printf("Queue Overflow\n");
    else
    {
        if (front == -1)
            front = 0;

        rear++;
        queue[rear] = x;
    }
}

int main()
{
    enqueue(10.10);
    enqueue(20.20);
    enqueue(30.30);

    printf("Queue elements:\n");

    for (int i = front; i <= rear; i++)
        printf("%.2f\n", queue[i]);

    return 0;
}
```

Output:

<img width="282" height="250" alt="image" src="https://github.com/user-attachments/assets/44dcc20e-a771-4336-a33a-08db01d9b420" />


Result:
Thus, the program to insert elements in queue using array is verified successfully.



 
EXP NO:15 C FUNCTION TO DELETE ELEMENTS IN QUEUE USING ARRAY



Aim:

To create a function in C that deletes an element from a queue implemented using an array.

Algorithm:

1.	Check if the Queue is Empty
o	If the front pointer is -1, it means the queue is empty, and there are no elements to delete. Print a message indicating that the queue is empty.
2.	Delete the Front Element
o	If the queue is not empty, the element at the front index is deleted.
o	Increment the front pointer by 1 to remove the element and point to the next element in the queue.
3.	Check if the Queue Becomes Empty After Deletion:
o	After deletion, check if the front pointer has passed the rear pointer (front > rear). If this is true, reset both front and rear to -1, indicating that the queue is now empty.
4.	End the Function.



Program:

```python
#include <stdio.h>

float queue[5] = {10.10, 20.20, 30.30};
int front = 0, rear = 2;

void dequeue()
{
    if (front == -1)
        printf("Queue is empty");
    else
    {
        printf("Deleted element: %.2f\n", queue[front]);

        front++;

        if (front > rear)
        {
            front = -1;
            rear = -1;
        }
    }
}

int main()
{
    dequeue();

    printf("Queue elements:\n");

    if (front == -1)
        printf("Queue is empty");
    else
    {
        for (int i = front; i <= rear; i++)
            printf("%.2f\n", queue[i]);
    }

    return 0;
}
```

Output:

<img width="285" height="247" alt="image" src="https://github.com/user-attachments/assets/bcb0dafd-fdf6-4071-93a6-1d0ea1ca04ae" />



Result:
Thus, the function that deletes an element from a queue implemented using an array is verified successfully.
