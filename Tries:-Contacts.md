This is a simple python implementation of Tries for the following problem in Hackerrank.

We're going to make our own Contacts application! The application must perform two types of operations:

* add name, where name is a string denoting a contact name. This must store  as a new contact in the application.
* find partial, where partial is a string denoting a partial name to search the application for. It must count the number of contacts starting with  and print the count on a new line.
* Given n sequential add and find operations, perform each operation in order.

###Input Format

The first line contains a single integer, , denoting the number of operations to perform. 
Each line  of the  subsequent lines contains an operation in one of the two forms defined above.

###Output Format

For each find partial operation, print the number of contact names starting with  on a new line.

###Sample Input
```
4
add hack
add hackerrank
find hac
find hak
```
###Sample Output
```
2
0
```
###Explanation

We perform the following sequence of operations:

* Add a contact named hack.
* Add a contact named hackerrank.
* Find and print the number of contact names beginning with hac. There are currently two contact names in the application and both of them start with hac, so we print  on a new line.
* Find and print the number of contact names beginning with hak. There are currently two contact names in the application but neither of them start with hak, so we print  on a new line

A simple solution that passed all the test cases:
```
contacts = {}

def add(contact):
    global contacts
    cur = contacts
    for char in contact:
        if char not in cur:
            cur[char] = [{},0]
        cur[char][1] += 1
        cur = cur[char][0]

def find(contact):
    global contacts
    cur = contacts
    count = 0
    for char in contact:
        if char not in cur:
            return 0
        count = cur[char][1]
        cur = cur[char][0]
    return count

n = int(raw_input().strip())
for a0 in xrange(n):
    op, contact = raw_input().strip().split(' ')
    if op == 'add':
        add(contact)
    elif op == 'find':
        count = find(contact)
        print count

```