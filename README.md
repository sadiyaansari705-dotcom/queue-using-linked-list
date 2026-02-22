Queue Implementation in C (Using Linked List)

This project demonstrates how to implement a Queue Data Structure in C using a Linked List.

The queue follows the FIFO (First In, First Out) principle.

🧾 Program Description

The program:

Defines a Node structure containing:

data

next pointer

Uses two global pointers:

front → points to the first element

rear → points to the last element

Implements:

✅ Enqueue operation

✅ Peek (display front element) operation

Memory is dynamically allocated using malloc().

🧠 Concepts Used

Structures in C

Pointers

Linked List

Dynamic Memory Allocation (malloc)

Queue (FIFO Principle)

Functions

📚 Queue Operations Explained
🔹 Enqueue

Create a new node using malloc().

Assign the value to the node.

If the queue is empty:

Set both front and rear to the new node.

Otherwise:

Link the new node at the end.

Update rear.

🔹 Peek

If the queue is empty, print "Queue is Empty".

Otherwise, display the value at front.

📤 Sample Output
Front element = 10

Since the queue follows FIFO:

10 is inserted first,

so it remains at the front.

🚀 How to Run
🔹 Compile the Program
gcc main.c -o output
🔹 Run the Program
./output

(For Windows)

output.exe
📂 Project Structure
📁 queue-using-linked-list
 ├── main.c
 └── README.md
⚠️ Limitations

Dequeue operation is not implemented.

No memory deallocation (free()).

No display function for full queue.

🔧 Possible Improvements

Add dequeue operation.

Add full display function.

Implement menu-driven program.

Free allocated memory before program termination.

👨‍💻 Author


B.Tech Student

If you want, I can also provide:

⭐ Full queue implementation (enqueue, dequeue, peek, display)

⭐ Menu-driven version

⭐ Comparison between array queue and linked list queue
