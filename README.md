# Assignment 3 – Bank Counter Service System

## Student Details
- **Name:** Saman Rafique
- **Roll Number:** F24-0001
- **City:** Jauharabad
- **Course:** Data Structures and Algorithms
- **Language:** C++

## Project Description
This C++ project demonstrates data structures in a bank counter service system. It stores customer records and demonstrates FIFO queue processing, priority-based service, deque operations, and searching/sorting customer IDs.

## Personalized Parameters
The last two digits of roll number F24-0001 are used.

| Parameter | Value |
|---|---:|
| RR | 01 |
| T | 0 |
| U | 1 |
| Number of records (N) | 9 |
| VIP ID | 0199 |
| Existing SearchID | 0102 |
| MissingID | 0100 |

Calculations:
- `N = 8 + (RR mod 5) = 8 + (1 mod 5) = 9`
- Record IDs: `0101` to `0109`
- VIP ID: `0199`
- Existing SearchID: `01 + ((1 mod 9) + 1) = 0102`
- MissingID: `0100`
- `Priority(k) = ((k × (U + 2) + T) mod 3) + 1`. Since `U = 1` and `T = 0`, every generated record has priority `1`.

## Implemented Components

### 1. Queue Using a Singly Linked List
The `LinkedQueue` class follows FIFO (First In, First Out).
- `enqueue()` adds a record at the rear.
- `dequeue()` removes a record from the front.
- `front()` returns the front record.
- `rear()` returns the rear record.
- `isEmpty()` checks whether the queue is empty.
- `display()` displays all records.
- The program displays the front, rear, and size after each of the first three dequeue operations and demonstrates an empty-queue dequeue attempt.

### 2. Priority Queue Using a Sorted Singly Linked List
The `PriorityQueue` class keeps records in ascending priority-number order (priority 1 is served first).
- Inserts all records individually and displays the queue after each insertion.
- Removes and displays all records in serving order.
- Equal-priority records retain arrival order. The insertion logic moves past existing nodes with priority less than or equal to the new record's priority, preserving stable ordering.

### 3. Deque Using a Doubly Linked List
The `Deque` class implements:
- `insertFront()`
- `insertRear()`
- `deleteFront()`
- `deleteRear()`
- `display()`

The program inserts original records at the rear, inserts the VIP record at the front, removes a record from the rear, and demonstrates deletion and insertion at both ends.

### 4. Searching and Sorting
- **Linear Search:** searches for `0102` and `0100`, and displays the result and comparison count.
- **Bubble Sort:** sorts records in ascending order of record ID.
- **Binary Search:** searches the sorted array for `0102` and `0100`, displays `low`, `mid`, and `high` on each iteration, and reports the comparison count.

## Software Requirements
- C++ compiler supporting C++11 or later.
- Code::Blocks, Visual Studio, VS Code with a C++ compiler, or another C++ IDE.

## How to Compile and Run

### Using g++
Compile:
```bash
g++ -std=c++11 Assignment3_Saman_Rafique_F24-0001.cpp -o Assignment3
```

Run on Windows:
```bash
Assignment3.exe
```

Run on Linux/macOS:
```bash
./Assignment3
```

### Using Code::Blocks
1. Open `Assignment3_Saman_Rafique_F24-0001.cpp`.
2. Select **Build → Build and Run** or press **F9**.
3. Confirm that the console banner says **ASSIGNMENT 3** and shows the correct student details.

## Suggested GitHub Repository Structure
```text
DSA-Assignment-3-F24-0001/
|
|-- README.md
|-- Source_Code/
|   |-- Assignment3_Saman_Rafique_F24-0001.cpp
|-- Screenshots/
|   |-- Queue/
|   |-- Priority_Queue/
|   |-- Deque/
|   |-- Searching_Sorting/
|-- Report/
    |-- Assignment3_Report.pdf
```

## Practical Evidence and Submission Checklist
- [ ] Capture your own original, full-screen screenshots while running the program.
- [ ] Keep the source filename, program output, taskbar, and system clock visible.
- [ ] Include evidence for queue, priority queue, deque, linear search, bubble sort, and binary search.
- [ ] Under each screenshot, state the operation, input, output, and a 3–4 line explanation.
- [ ] Draw the priority queue after the first four insertions by hand, showing nodes, record IDs, priorities, links, and head pointer.
- [ ] Write the required 6–8 line reflection in your own words.
- [ ] Upload source code, README, screenshots, and final report PDF to your GitHub repository.
- [ ] Include the working repository URL in the printed report and sign every report page.

## Important Notes Before Submission
This README describes the supplied source code. Compare the program with the assignment rubric before submitting: the rubric asks for a menu-driven application and a deque display after every operation. The current source is a sequential demonstration rather than a menu-driven program, and not every deque operation is followed by its own display. Update the code and capture fresh screenshots if these requirements must be demonstrated exactly.

For this roll number, the priority formula correctly gives priority `1` to all records because `U = 1` and `T = 0`.
