# CODES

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


6) Write a program that takes a string input from the user and counts the number of occurrences of a specific letter

{

    name=input("enter a name: ")
    letter_tobe_count=input("enter the letter")
    count=0
    for letter in name:
    if letter_tobe_count==letter:
     count+=1
    print("total no of occurence of letter=",count)
     OUTPUT: enter a name: sukanyasiri
             enter the letters
             total no of occurence of letter= 2

7)PASSWORD SECURITY

{


      correct_password = "sukanyak"

      while True:
       user_password = input("Enter the password: ")

      if user_password == correct_password:
         print("Correct password entered. Access granted!")
         break
      else:
        print("Incorrect password. Please try again.")

      OUTPUT:Enter the password: sukanya
             Incorrect password. Please try again.
             Enter the password: sukanyak
             Correct password entered. Access granted!
}

8)garnishing graphs

{

     import matplotlib.pyplot as plt
     import numpy as np
     Temp=np.array([10,20,25,30,40,50,60,70,80,90,100,110,120])
     Res=np.array([18476,12185,10000,8260,5740,4080,2960,2188,1645,1257,973,765,608])
     plt.title("Thermister charecteristics")
     plt.xlabel("Temp")
     plt.ylabel("Res")

     plt.plot(Temp,Res)
     plt.grid()
     plt.show()
 
 ![image](https://github.com/01fe21bec133/python-codes/assets/131394040/4d868299-4aa2-420c-97ba-f2498dad0bf8)

9) bargraphs and piecharts

{

     import matplotlib.pyplot as plt
     import numpy as np

      x=np.array(["sukanya","anchal","siri","shiva"])
      y=np.array([80,70,90,40])

      plt.bar(x,y)
      plt.show()

      plt.pie(y)
      plt.show()
![image](https://github.com/01fe21bec133/python-codes/assets/131394040/ad016ff5-2ee6-45bb-bc56-72d28cbdf8ec)
![image](https://github.com/01fe21bec133/python-codes/assets/131394040/f7c8379c-351b-43fb-8ce0-407060e47fb7)

9)Histograms
{


    import matplotlib.pyplot as plt
    import numpy as np

     x=np.random.normal(5,1,100000)
     plt.hist(x,100)
     plt.grid()
     plt.show()

 ![image](https://github.com/01fe21bec133/python-codes/assets/131394040/7d224617-618d-47dc-988d-a76e78a2d9b5)

10)import matplotlib.pyplot as plt
{


      import numpy as np
      import pandas as pd
      x=pd.read_csv('/content/drive/MyDrive/drain charecteristics.csv')
      y=pd.read_csv('/content/drive/MyDrive/drain charecteristics.csv')
      print(x)
      plt.plot(x.loc[0:17,"Vds"],y.loc[0:17,"Id"])
      plt.show()

          Vds     Id
      0   0.0   1.00
      1   0.5   3.00
      2   1.0   5.50
      3   1.5   7.00
      4   2.0   8.75
      5   2.5   9.75
      6   3.0  10.50
      7   3.5  10.75
      8   4.0  10.75
      9   4.5  10.75
      10  5.0  10.75
      11  5.5  10.75
      12  6.0  10.75
      13  6.5  10.75
      14  7.0  10.75

 ![image](https://github.com/01fe21bec133/python-codes/assets/131394040/dd3492aa-4382-4497-b807-f5e3d7823346)

11)
{


     import numpy as np
     import pandas as pd
     import matplotlib.pyplot as plt

      data=pd.read_csv("/content/drive/MyDrive/Uni_linear (1).txt",header=None)

      data.head()


     plt.scatter(data[0],data[1])
     plt.xticks(np.arange(5,30,step=5))
     plt.yticks(np.arange(-5,30,step=5))
     plt.xlabel("Population of city(10,000s)")
     plt.ylabel("Profit($10,000)")
     plt.title("Profit prediction")
     plt.show()
     print(data)


           0         1
      0    6.1101  17.59200
      1    5.5277   9.13020
     2    8.5186  13.66200
     3    7.0032  11.85400
     4    5.8598   6.82330
     ..      ...       ...
     92   5.8707   7.20290
     93   5.3054   1.98690
     94   8.2934   0.14454
     95  13.3940   9.05510
     96   5.4369   0.61705

     [97 rows x 2 columns]
![image](https://github.com/01fe21bec133/python-codes/assets/131394040/26890741-9a25-475c-be08-4bb3715e759e)

12)

***
