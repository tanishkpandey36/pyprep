concatination - adding two string 
len(str) - to find len 
slicing [starting_indx : ending_indx] includes only starting indx

#string func 
.endswith #return true if string ends with substr
.capitalize #capitalize 1st char
.replace(old,new)
.find(word) #return first index of first occurer 
.count() #counts the occurence of substr

strings - immutable
list - mutable

#list function 
.append #adds one element at the end 
.sort #sort in ascending order
.sort(reverse = true) #sorts in descending order
.reverse() #reverses list 
.insert(idx , el) #insert element at index

#list method 
.remove(1) #removes first occurences of element 
.pop(idx) #removes element at idx

#tuple 
immutable datatype
parenthesis
.index
.count

#dictonary
key-value pair

.keys() #returns all keys
.values() #returns all values
.items() #returns all(key , val) pairs as tuples
.get("key") #return key according to value
.update(newDict) #insert the specified items to the dict

#set 
unordered
set must be unique and immutable
{} always is this form 
collection = set() --> to create empty set
.add(el) #adds an element 
.remove(el) #removes the element 
.clear() #empties the set
.pop() #remove a random value

methods
.union 
.intersection 

#loops

-> while loops
while (condition):
    #some work

Break & continue

break: used to terminate the loop when encountered 

continue : terminates execution in the current iteration & continues execution of the loop s with the next iteration


#for loop
are used for sequential traversal . for traversing list string tuples etc