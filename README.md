 README: List Operations in Python
 Overview
This Python script demonstrates various operations on lists, including appending, inserting, extending, deleting, sorting, and indexing. It's a great example for beginners learning how to manipulate lists in Python.

 Code Breakdown
1. Initialize and Print a List
python
my_list = [2, 4, 5, 6, 7, 8]
print(my_list)
Creates a list of integers.

Prints the initial list.

2. Append New Values
python
my_list.append(10)
my_list.append(20)
my_list.append(30)
my_list.append(40)
print(my_list)
Adds four new values to the end of the list.

Prints the updated list.

3. Insert a Value at a Specific Position
python
my_list.insert(2, 15)
print(my_list)
Inserts 15 at index 2 (third position).

Prints the list after insertion.

4. Extend the List with Another List
python
even_numbers = [50, 60, 70]
print(even_numbers)
my_list.extend(even_numbers)
print(my_list)
Creates a second list of even numbers.

Extends my_list with the contents of even_numbers.

Prints both lists.

5. Delete an Item by Index
python
del my_list[13]
print(my_list)
Deletes the item at index 13 from my_list.

Prints the list after deletion.

6. Sort the List in Ascending Order
python
my_list.sort()
print(my_list)
Sorts the list in ascending order.

Prints the sorted list.

7. Find the Index of a Specific Value
python
index_of_30 = my_list.index(30)
print(index_of_30)
Finds and prints the index of the value 30.

 Output Summary
The script shows how a list evolves through various operations and ends with a sorted list and the index of a specific value.

 Learning Highlights
List creation and printing

.append() and .insert() methods

.extend() for combining lists

del for removing elements by index

.sort() for ordering elements

.index() for locating values
