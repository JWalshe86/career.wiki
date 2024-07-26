# code wars

## Unique in Order

Implement the function unique_in_order which takes as argument a sequence and returns a list of items without any elements with the same value next to each other and preserving the original order of elements.

For example:

unique_in_order('AAAABBBCCDAABBB') == ['A', 'B', 'C', 'D', 'A', 'B']
unique_in_order('ABBCcAD')         == ['A', 'B', 'C', 'c', 'A', 'D']
unique_in_order([1, 2, 2, 3, 3])   == [1, 2, 3]
unique_in_order((1, 2, 2, 3, 3))   == [1, 2, 3]

solution
```
def unique_in_order(*sequence):
    for x in sequence:
        
        return x

x = unique_in_order(12,12,4,3)

print('x', x)
```
![image](https://github.com/user-attachments/assets/b1690688-58e7-427c-b553-fbd0567b2356)
Using * got rid of the multiple args being passed into one parameter error

🐛 AttributeError: 'str' object has no attribute 'push'

```
def unique_in_order(*sequence):   
    list=[] 
    for x in sequence:
        list.append(x)
        if list[0][0] == list[0][1]:
            print('hi')
    
    return list

x = unique_in_order('AAAABBBCCDAABBB')

print('list', x)
```

![image](https://github.com/user-attachments/assets/b92fe3f8-024b-410a-ac39-2e4f791e346f)

Trying this [Add values into an empty list from python for loop](https://www.geeksforgeeks.org/add-values-into-an-empty-list-from-python-for-loop/)

```
def unique_in_order(*sequence):
    unique_list = []
    for x in sequence:
        unique_list.append(x)


    return unique_list

unique_list = unique_in_order(12,12,4,3)

print('unique_list', unique_list)
```
![image](https://github.com/user-attachments/assets/0684a1e4-18c0-4e3a-809d-06a9885085d3)

Looked at [appending-an-id-to-a-list-if-not-already-present-in-the-list](https://stackoverflow.com/questions/17370984/appending-an-id-to-a-list-if-not-already-present-in-the-list)
![image](https://github.com/user-attachments/assets/cadf43f7-edb5-4f9e-af7a-7b604ff16852)

```
def unique_in_order(*sequence):
    unique_list = []
    for x in sequence:
        unique_list.append(x) if x not in unique_list else unique_list

    return unique_list

unique_list = unique_in_order(12,12,4,3)

print('unique_list', unique_list)

```

gives 
![image](https://github.com/user-attachments/assets/acd18928-4807-4484-9d7c-fe5d583d054d)

However inserting 'AAAABBBCCDAABBB' gives:
![image](https://github.com/user-attachments/assets/c34c9038-9ca4-4906-9a60-6cdf5ed2e541)
This is because all the values here as seen as one.

[how-do-i-split-a-string-into-a-list-of-characters](https://stackoverflow.com/questions/4978787/how-do-i-split-a-string-into-a-list-of-characters)
![image](https://github.com/user-attachments/assets/e4a2251d-7ede-4641-982e-c62130e22f4f)


```
def unique_in_order(*sequence):
    unique_list = []
    for x in sequence:
        unique_list.append(x) if x not in unique_list else unique_list

    unique_list = unique_list[0]
    unique_list = list(unique_list)
    
    return list(unique_list)

unique_list = unique_in_order('AAAABBBCCDAABBB')

print('unique_list', unique_list)

```
![image](https://github.com/user-attachments/assets/63f13186-e918-4ab1-b888-f55bc8543d70)
```
def unique_in_order(*sequence):
    unique_list = []
    sequence = sequence[0]
    for x in sequence:
        unique_list.append(x) if x not in unique_list else unique_list

    
    return list(unique_list)

unique_list = unique_in_order('AAAABBBCCDAABBB')

print('unique_list', unique_list)
```

![image](https://github.com/user-attachments/assets/236eb184-f658-4188-b7c1-98ca55a64174)
```
def unique_in_order(*sequence):
    unique_list = []
    sequence = sequence[0]
    for x in sequence:
        unique_list.append(x) if x not in unique_list else unique_list

    
    return list(unique_list)
```

However, I don't want to print [ or , as unique

unique_list = unique_in_order('[1, 2, 2, 3, 3]')

print('unique_list', unique_list)

![image](https://github.com/user-attachments/assets/e5c838f7-f546-4d7a-b49e-8e387f77e1d0)

![image](https://github.com/user-attachments/assets/e2431c2b-56bf-41e0-a1d4-c4b378fa211b)

```
def unique_in_order(*sequence):
    unique_list = []
    sequence = sequence[0]
    for x in sequence:
        unique_list.append(x) if x.isalpha() or x.isdigit() and x not in unique_list else unique_list

    
    return list(unique_list)

unique_list = unique_in_order('[1, 2, 2, 3, 3]')

print('unique_list', unique_list)
```

![image](https://github.com/user-attachments/assets/86b00975-48fa-4959-8b3d-187550e9baeb)

However this no longer works
![image](https://github.com/user-attachments/assets/a23cfef3-15e4-4282-92ff-adf1cbba9b8d)

🎉 All 4 entries pass the test with the following code:
```
def unique_in_order(*sequence):
    unique_list = []
    sequence = sequence[0]
    for x in sequence:
        if x.isalpha() or x.isdigit():
            unique_list.append(x) if x not in unique_list else unique_list

    
    return list(unique_list)

unique_list = unique_in_order('(1, 2, 2, 3, 3)')

print('unique_list', unique_list)
```








