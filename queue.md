# 📘 Queue Data Structure – Complete Guide (Clean + Full Code)

---

# 📌 1. Definition of Queue

A **Queue** is a **linear data structure** that follows:

> **FIFO (First In First Out)**

### Meaning:
- First inserted → first removed
- Last inserted → last removed

---

# 🧠 2. Real-Life Examples

- Ticket counter line  
- Printer queue  
- CPU scheduling  
- Call center systems  

---

# 📌 3. Terminology

| Term | Meaning |
|------|--------|
| Front | First element |
| Rear | Last element |
| Enqueue | Insert at rear |
| Dequeue | Remove from front |
| Peek | View front |
| Overflow | Queue full |
| Underflow | Queue empty |

---

# 📌 4. Basic Operations

- Enqueue → Insert at rear  
- Dequeue → Remove from front  
- Peek → View front  
- isEmpty → Check empty  

---

# 📌 5. Queue using Java (Collections)

    import java.util.*;

    public class QueueBasic {
        public static void main(String[] args) {

            Queue<Integer> queue = new ArrayDeque<>();

            // Enqueue
            queue.offer(10);
            queue.offer(20);
            queue.offer(30);

            System.out.println("Queue: " + queue);

            // Dequeue
            queue.poll();

            System.out.println("After Dequeue: " + queue);

            // Peek
            System.out.println("Front: " + queue.peek());

            // isEmpty
            System.out.println("Empty? " + queue.isEmpty());
        }
    }

---

# 📌 6. Output

    Queue: [10, 20, 30]
    After Dequeue: [20, 30]
    Front: 20
    Empty? false

---

# 📌 7. Important Methods

| Method | Work |
|--------|------|
| offer() | Insert |
| poll() | Remove |
| peek() | View |
| isEmpty() | Check |

---

# 📌 8. Limitation of Simple Queue

- Fixed size  
- Memory wastage  
- Cannot reuse space  

---

# 🚨 Problem Example

    Initial: [10, 20, 30, _, _]

    After dequeue:
    [_, _, 30, _, _]

👉 Still space exists but cannot use ❌

---

# ✅ 9. Circular Queue

### Idea:
Connect end → start

---

# 🔄 10. Formula

    rear = (rear + 1) % size

---

# 📌 11. Conditions

Full:

    (rear + 1) % size == front

Empty:

    front == -1

---

# 📌 12. Circular Queue Implementation

    class CircularQueue {

        int[] arr;
        int front, rear, size;

        CircularQueue(int n) {
            size = n;
            arr = new int[n];
            front = -1;
            rear = -1;
        }

        void enqueue(int x) {

            if ((rear + 1) % size == front) {
                System.out.println("Queue is Full");
                return;
            }

            if (front == -1) {
                front = 0;
            }

            rear = (rear + 1) % size;
            arr[rear] = x;
        }

        void dequeue() {

            if (front == -1) {
                System.out.println("Queue is Empty");
                return;
            }

            System.out.println("Removed: " + arr[front]);

            if (front == rear) {
                front = rear = -1;
            } else {
                front = (front + 1) % size;
            }
        }

        int peek() {
            if (front == -1) return -1;
            return arr[front];
        }

        void display() {

            if (front == -1) {
                System.out.println("Empty");
                return;
            }

            int i = front;

            while (true) {
                System.out.print(arr[i] + " ");

                if (i == rear) break;

                i = (i + 1) % size;
            }

            System.out.println();
        }
    }

---

# 📌 13. Driver Code

    public class Main {
        public static void main(String[] args) {

            CircularQueue q = new CircularQueue(5);

            q.enqueue(10);
            q.enqueue(20);
            q.enqueue(30);
            q.enqueue(40);

            q.display();

            q.dequeue();
            q.dequeue();

            q.display();

            q.enqueue(50);
            q.enqueue(60);

            q.display();
        }
    }

---

# 📌 14. Output

    10 20 30 40
    Removed: 10
    Removed: 20
    30 40
    30 40 50 60

---

# 🔥 15. Key Insight

- Circular queue reuses memory ✅  
- Avoids wastage ✅  
- Used in real systems  

---
# 📘 Queue Data Structure – Part 3 (Priority Queue / Heap)

---

# 📌 1. What is a Priority Queue?

A **Priority Queue** is a special type of queue where:

> Elements are processed based on **priority**, NOT insertion order.

---

# 🧠 2. Key Idea

- In normal queue → FIFO
- In priority queue → **Highest (or lowest) priority first**

---

# 📌 3. Types of Priority Queue

### 🔹 Min Priority Queue (Default in Java)
- Smallest element comes first

### 🔹 Max Priority Queue
- Largest element comes first

---

# 📌 4. Real-Life Examples

- CPU scheduling (priority-based tasks)
- Dijkstra’s Algorithm
- Operating systems
- Emergency systems (higher priority first)

---

# 📌 5. How it is Implemented?

👉 Using **Heap Data Structure**

### 🔹 Min Heap:
- Parent ≤ children

### 🔹 Max Heap:
- Parent ≥ children

---

# 📌 6. Priority Queue in Java

Java provides:

    PriorityQueue<Integer> pq = new PriorityQueue<>();

👉 By default → **Min Heap**

---

# 📌 7. Basic Implementation (Min Heap)

    import java.util.*;

    public class PQExample {
        public static void main(String[] args) {

            PriorityQueue<Integer> pq = new PriorityQueue<>();

            pq.offer(30);
            pq.offer(10);
            pq.offer(20);

            System.out.println(pq); // internal structure

            System.out.println("Removed: " + pq.poll()); // 10
            System.out.println("Peek: " + pq.peek());    // 20
        }
    }

---

# 📌 8. Output

    [10, 30, 20]
    Removed: 10
    Peek: 20

---

# 📌 9. Max Heap Implementation

👉 Use comparator

    import java.util.*;

    public class MaxHeapExample {
        public static void main(String[] args) {

            PriorityQueue<Integer> pq = new PriorityQueue<>(Collections.reverseOrder());

            pq.offer(10);
            pq.offer(30);
            pq.offer(20);

            System.out.println("Removed: " + pq.poll()); // 30
        }
    }

---

# 📌 10. Output

    Removed: 30

---

# 📌 11. Important Methods

| Method | Work |
|--------|------|
| offer() | Insert |
| poll() | Remove highest priority |
| peek() | View highest priority |
| isEmpty() | Check empty |

---

# 📌 12. Time Complexity

| Operation | Time |
|----------|------|
| Insert | O(log n) |
| Delete | O(log n) |
| Peek | O(1) |

---

# 📌 13. Internal Working (Heap Concept)

Example insert:

Insert: 10, 20, 5

Step:
    Insert 10 → [10]
    Insert 20 → [10, 20]
    Insert 5 → [5, 20, 10] (heapify)

👉 Smallest always at top

---

# 📌 14. Custom Objects (VERY IMPORTANT 🔥)

👉 Use Comparator

    import java.util.*;

    class Student {
        int marks;

        Student(int m) {
            marks = m;
        }
    }

    public class CustomPQ {
        public static void main(String[] args) {

            PriorityQueue<Student> pq = new PriorityQueue<>(
                (a, b) -> a.marks - b.marks
            );

            pq.offer(new Student(50));
            pq.offer(new Student(30));
            pq.offer(new Student(70));

            System.out.println(pq.poll().marks); // 30
        }
    }

---

# 📌 15. When to Use Priority Queue?

- When order depends on priority
- Graph algorithms (Dijkstra, Prim)
- Scheduling problems
- Top K elements problems

---

# 📌 16. Common Interview Problems

- Kth largest element
- Top K frequent elements
- Merge K sorted arrays
- Dijkstra’s shortest path

---

# 🔥 17. Key Insight

👉 Priority Queue ≠ Normal Queue

| Feature | Queue | Priority Queue |
|--------|------|---------------|
| Order | FIFO | Priority |
| Structure | Linear | Heap |

---
# 📘 Queue Data Structure – Part 4 (Deque + Monotonic Queue)

---

# 📌 1. What is Deque?

A **Deque (Double Ended Queue)** is a data structure where:

> You can insert and delete elements from **both ends (front and rear)**

---

# 🧠 2. Key Idea

Deque = Queue + Stack combined

- Insert from front ✅
- Insert from rear ✅
- Delete from front ✅
- Delete from rear ✅

---

# 📌 3. Real-Life Example

Think of a **train coach**:

- People can enter from front or back
- People can exit from front or back

---

# 📌 4. Deque in Java

Implemented using:

    Deque<Integer> dq = new ArrayDeque<>();

---

# 📌 5. Basic Operations

| Operation | Method |
|----------|--------|
| Add front | addFirst() |
| Add rear | addLast() |
| Remove front | removeFirst() |
| Remove rear | removeLast() |
| Peek front | peekFirst() |
| Peek rear | peekLast() |

---

# 📌 6. Deque Implementation (Java)

    import java.util.*;

    public class DequeExample {
        public static void main(String[] args) {

            Deque<Integer> dq = new ArrayDeque<>();

            dq.addFirst(10);   // [10]
            dq.addLast(20);    // [10, 20]
            dq.addFirst(5);    // [5, 10, 20]

            System.out.println(dq);

            dq.removeLast();   // remove 20
            dq.removeFirst();  // remove 5

            System.out.println(dq);
        }
    }

---

# 📌 7. Output

    [5, 10, 20]
    [10]

---

# 📌 8. Deque as Stack

    Deque<Integer> stack = new ArrayDeque<>();

    stack.push(10);
    stack.push(20);
    stack.pop(); // 20

---

# 📌 9. Deque as Queue

    Deque<Integer> queue = new ArrayDeque<>();

    queue.offer(10);
    queue.offer(20);
    queue.poll(); // 10

---

# 📌 10. Time Complexity

| Operation | Time |
|----------|------|
| Add/remove front | O(1) |
| Add/remove rear | O(1) |

---

# 🔥 11. Monotonic Queue (VERY IMPORTANT)

---

## 📌 What is Monotonic Queue?

A **Monotonic Queue** is a deque where:

> Elements are kept in **increasing or decreasing order**

---

## 📌 Why use it?

To solve problems like:

- Sliding Window Maximum 🔥
- Sliding Window Minimum
- Next Greater Element

---

# 📌 12. Sliding Window Maximum Problem

### Problem:
Given array and window size k → find max in every window

Example:

    arr = [1,3,-1,-3,5,3,6,7]
    k = 3

Output:

    [3,3,5,5,6,7]

---

# 📌 13. Brute Force

- Check each window
- Time: O(n*k) ❌

---

# ✅ 14. Optimized using Deque (O(n))

### Idea:

- Store indices in deque
- Maintain decreasing order
- Front = maximum

---

# 📌 15. Code (Sliding Window Maximum)

    import java.util.*;

    public class SlidingWindow {

        public static void main(String[] args) {

            int[] arr = {1,3,-1,-3,5,3,6,7};
            int k = 3;

            Deque<Integer> dq = new ArrayDeque<>();

            for (int i = 0; i < arr.length; i++) {

                // Remove out of window
                if (!dq.isEmpty() && dq.peekFirst() == i - k) {
                    dq.pollFirst();
                }

                // Remove smaller elements
                while (!dq.isEmpty() && arr[dq.peekLast()] < arr[i]) {
                    dq.pollLast();
                }

                dq.offerLast(i);

                // Print result
                if (i >= k - 1) {
                    System.out.print(arr[dq.peekFirst()] + " ");
                }
            }
        }
    }

---

# 📌 16. Output

    3 3 5 5 6 7

---

# 🧠 17. Intuition (IMPORTANT)

- Deque stores indices
- Remove:
  - Out of window elements
  - Smaller useless elements
- Front always = maximum

---

# 📌 18. Time Complexity

| Approach | Time |
|---------|------|
| Brute Force | O(n*k) |
| Deque | O(n) ✅ |

---

# 🔥 19. Key Insight

Deque is powerful because:

- It supports both ends
- Enables optimized solutions
- Used in top interview problems

---

# 🚀 Final Topics Covered

✔ Queue  
✔ Circular Queue  
✔ Priority Queue  
✔ Deque  
✔ Monotonic Queue  

---

# 🎯 You are now ready for:

- Sliding Window problems 🔥  
- Graph BFS  
- Heap problems  
- Interview coding rounds  

---
# 📘 Queue / Deque – Top Interview Questions (With Solutions)

---

# 🔥 1. Reverse a Queue

## 📌 Problem
Reverse a given queue.

---

## ✅ Approach
- Use stack OR recursion

---

## 💻 Code (Using Stack)

    import java.util.*;

    public class ReverseQueue {
        public static void main(String[] args) {

            Queue<Integer> q = new ArrayDeque<>();
            q.offer(1);
            q.offer(2);
            q.offer(3);

            Stack<Integer> st = new Stack<>();

            // Move queue → stack
            while (!q.isEmpty()) {
                st.push(q.poll());
            }

            // Move stack → queue
            while (!st.isEmpty()) {
                q.offer(st.pop());
            }

            System.out.println(q);
        }
    }

---

## ⏱ Complexity
- Time: O(n)
- Space: O(n)

---

# 🔥 2. Generate Binary Numbers (1 to N)

## 📌 Problem
Print binary numbers from 1 to N using queue.

---

## 💻 Code

    import java.util.*;

    public class BinaryNumbers {
        public static void main(String[] args) {

            int n = 5;
            Queue<String> q = new ArrayDeque<>();

            q.offer("1");

            for (int i = 1; i <= n; i++) {
                String curr = q.poll();
                System.out.print(curr + " ");

                q.offer(curr + "0");
                q.offer(curr + "1");
            }
        }
    }

---

## 🧠 Idea
Queue generates sequence like BFS

---

# 🔥 3. First Non-Repeating Character in Stream

## 📌 Problem
Given stream → find first non-repeating character at each step

---

## 💻 Code

    import java.util.*;

    public class FirstNonRepeating {
        public static void main(String[] args) {

            String str = "aabc";
            int[] freq = new int[26];

            Queue<Character> q = new ArrayDeque<>();

            for (char ch : str.toCharArray()) {

                q.offer(ch);
                freq[ch - 'a']++;

                while (!q.isEmpty() && freq[q.peek() - 'a'] > 1) {
                    q.poll();
                }

                if (q.isEmpty()) {
                    System.out.print("-1 ");
                } else {
                    System.out.print(q.peek() + " ");
                }
            }
        }
    }

---

## 🧠 Output
    a -1 b b

---

# 🔥 4. Sliding Window Maximum (VERY IMPORTANT)

## 📌 Problem
Find max in every window of size k

---

## 💻 Code

    import java.util.*;

    public class SlidingWindow {

        public static void main(String[] args) {

            int[] arr = {1,3,-1,-3,5,3,6,7};
            int k = 3;

            Deque<Integer> dq = new ArrayDeque<>();

            for (int i = 0; i < arr.length; i++) {

                if (!dq.isEmpty() && dq.peekFirst() == i - k) {
                    dq.pollFirst();
                }

                while (!dq.isEmpty() && arr[dq.peekLast()] < arr[i]) {
                    dq.pollLast();
                }

                dq.offerLast(i);

                if (i >= k - 1) {
                    System.out.print(arr[dq.peekFirst()] + " ");
                }
            }
        }
    }

---

## ⏱ Complexity
- Time: O(n)
- Space: O(k)

---

# 🔥 5. Implement Queue using Stack

## 📌 Problem
Implement queue using stacks

---

## 💻 Code

    import java.util.*;

    class MyQueue {

        Stack<Integer> s1 = new Stack<>();
        Stack<Integer> s2 = new Stack<>();

        void enqueue(int x) {
            s1.push(x);
        }

        int dequeue() {

            if (s2.isEmpty()) {
                while (!s1.isEmpty()) {
                    s2.push(s1.pop());
                }
            }

            return s2.pop();
        }
    }

---

# 🔥 6. Circular Tour (Gas Station Problem)

## 📌 Problem
Find starting point to complete circular tour

---

## 💻 Code

    public class CircularTour {

        public static int tour(int[] petrol, int[] dist) {

            int start = 0, balance = 0, deficit = 0;

            for (int i = 0; i < petrol.length; i++) {

                balance += petrol[i] - dist[i];

                if (balance < 0) {
                    start = i + 1;
                    deficit += balance;
                    balance = 0;
                }
            }

            return (balance + deficit >= 0) ? start : -1;
        }
    }

---

# 🔥 7. Kth Largest Element

## 📌 Problem
Find kth largest element

---

## 💻 Code

    import java.util.*;

    public class KthLargest {

        public static void main(String[] args) {

            int[] arr = {3,2,1,5,6,4};
            int k = 2;

            PriorityQueue<Integer> pq = new PriorityQueue<>();

            for (int num : arr) {
                pq.offer(num);

                if (pq.size() > k) {
                    pq.poll();
                }
            }

            System.out.println(pq.peek());
        }
    }

---

# 🔥 8. Rotten Oranges (BFS)

## 📌 Problem
Minimum time to rot all oranges

---

## 💻 Code

    import java.util.*;

    public class RottenOranges {

        static class Pair {
            int x, y;
            Pair(int x, int y) {
                this.x = x;
                this.y = y;
            }
        }

        public static int orangesRotting(int[][] grid) {

            Queue<Pair> q = new ArrayDeque<>();
            int fresh = 0, time = 0;

            int[][] dir = {{1,0},{-1,0},{0,1},{0,-1}};

            for (int i = 0; i < grid.length; i++) {
                for (int j = 0; j < grid[0].length; j++) {

                    if (grid[i][j] == 2) q.offer(new Pair(i, j));
                    if (grid[i][j] == 1) fresh++;
                }
            }

            while (!q.isEmpty() && fresh > 0) {

                int size = q.size();

                for (int i = 0; i < size; i++) {

                    Pair p = q.poll();

                    for (int[] d : dir) {
                        int nx = p.x + d[0];
                        int ny = p.y + d[1];

                        if (nx >= 0 && ny >= 0 && nx < grid.length && ny < grid[0].length
                            && grid[nx][ny] == 1) {

                            grid[nx][ny] = 2;
                            fresh--;
                            q.offer(new Pair(nx, ny));
                        }
                    }
                }

                time++;
            }

            return fresh == 0 ? time : -1;
        }
    }

---

# 🎯 Final Tips

- Master **Deque (Sliding Window) 🔥**
- Practice **Priority Queue problems**
- Learn **BFS using Queue**

---

# 🚀 You are Ready for:

- DSA interviews  
- Coding rounds  
- Competitive programming  

---
