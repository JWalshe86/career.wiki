# code wars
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



