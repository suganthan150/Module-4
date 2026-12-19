# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
```python
class cse:
    def mech(self, r):
        area = 3.14 * r * r
        print("Area of circle:", area)

r = float(input("Enter radius: "))
obj = cse()
obj.mech(r)
```
<img width="785" height="301" alt="image" src="https://github.com/user-attachments/assets/f032cb63-641b-4237-9230-7af62f41207d" />

## Output
<img width="762" height="142" alt="image" src="https://github.com/user-attachments/assets/2a7184cd-e441-471a-b335-ee00381111ec" />

## Result
the ouput verified sucessfully
