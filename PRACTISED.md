
{

import matplotlib.pyplot as plt
import numpy as np
x=np.linspace(0,1,10)
m=0.6
c=2
y=m*x + c
plt.plot(x,y)
plt.show()

}
![image](https://github.com/01fe21bec133/python-codes/assets/131394040/0992c3ae-86b5-46a8-aa02-aa51bb92c976)

2)
{
import matplotlib.pyplot as plt
import numpy as np
temp=np.array([10,20,30,40,45,50])
res=np.array([100,300,345,567,778,779])
plt.scatter(temp,res)
plt.show()
}
![image](https://github.com/01fe21bec133/python-codes/assets/131394040/b6505f54-965f-43c3-b632-f77b2fff0c8c)

3)
{
  def birthday(c,i,ch):
  print("cake=",c)
  print("icecream=",i)
  print("chocolate=",ch)

birthday("coldcake","butterscotch","dairymilk")
}
OUTPUT:cake= coldcake
icecream= butterscotch
chocolate= dairymilk

4)

{
  def greet(**kwargs):
  print("hi")
  for key,value in kwargs.items():
    print(value)
greet(name="sukanya",usn="01fe21bec133",branch="e and c")

OUTPUT:hi
sukanya
01fe21bec133
e and c

5)Write a program that takes an integer input from the user and prints the multiplication table for that number using a for loop.

{
n=int(input("enter a number"))
print(f"multiplication table for {n}:")
for i in range(1,11):
  prod=n*i
  #print("{n}*{i} ={prod}")
 # print(f"{n}x{i}= {prod}")
  print(str(n) + " x " + str(i) + " = " + str(prod))

OUTPUT:enter a number3
multiplication table for 3:
3 x 1 = 3
3 x 2 = 6
3 x 3 = 9
3 x 4 = 12
3 x 5 = 15
3 x 6 = 18
3 x 7 = 21
3 x 8 = 24
3 x 9 = 27
3 x 10 = 30
}


}

