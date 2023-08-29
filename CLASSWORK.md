# CODES

 1) write first 10 natural numbers

 {
       
       for i in range(1,11):
       print(i)

       OUTPUT=1,2,3,4,5,6,7,8,9,10

}


USING FUNCTIONS

{  
   
    def display_natural(n):

    for i in range(1,n+1):
     print(i)

    display_natural(10)

}

2)FIBONICCI SERIES

{
  
     n=0
     n1=1
     print(n)
     print(n1)
     for i in range(1,10):
     s=n+n1
     print(s)
     n=n1
     n1=s

     OUTPUT=1,1,2,3,5,8,13,21,34,55
}

3) FACTORIAL

{

     fact=1
     for i in range(1,20):
       fact=fact*i
       if(i%2!=0):
        print(fact)

     OUTPUT=1
            6
           120
           5040
           362880
           39916800
           6227020800
           1307674368000
           355687428096000
           121645100408832000

}

4)PRINT 10 ODD NUMBERS

{
    
    for i in range(1,20):
     if(i%2!=0):
      print(i)

     OUTPUT= 1 3 5 7 9 11 13 15 17 19

}

5) FIRST 10 EVEN NUMBERS IN REVERSE ORDER

{
    
    n=20
    while(n!=0):
      if(n%2==0):
       print(n)
    n=n-1
    
    OUTPUT=  20 18 16 14 12 10 8 6 4 2 

}

6)TO ARRANGE THE NUMBERS HALF IN ASCENDING AND HALF IN DESCENDING ORDER

{

    input_no = [7, 2, 9, 4, 5, 1, 8, 3, 6]
    n = len(input_no)

    Bubble sort implementation for ascending order (first half)
    for i in range(n):
      for j in range(0, n-i-1):
         if j < n // 2 and input_no[j] > input_no[j+1]:
            input_no[j], input_no[j+1] = input_no[j+1], input_no[j]

    Bubble sort implementation for descending order (second half)
    for i in range(n):
      for j in range(n // 2, n-i-1):
         if input_no[j] < input_no[j+1]:
            input_no[j], input_no[j+1] = input_no[j+1], input_no[j]

     print(input_no)
 
     OUTPUT=[2, 4, 5, 7, 9, 8, 6, 3, 1]

}

7) CODE TO SEPARATE ODD AND EVEN NUMBERS AND STORE IN TWO DIFFERENT LISTS

{

     lst=[1,2,3,4,5,6,7,8,9,10]
     even_lst=[]
     odd_lst=[]

     for i in lst:
       if(i%2==0):
         even_lst.append(i)

     else:
       odd_lst.append(i)

     print("even numbers are:",even_lst)
     print("ODD NUMBERS ARE:",odd_lst)

     OUTPUT=even numbers are: [2, 4, 6, 8, 10]
            ODD NUMBERS ARE : [1, 3, 5, 7, 9]

}

8) ACCEPT 10 NUMBERS FROM THE USER AND FIND THEIR AVERAGE

{

    n1=int(input("enter the number of elements"))
    lis=[]
    for i in range(n1):
      x=int(input("enter the numbers"))
      lis.append(x)
     print(lis)
     m=len(lis)
     sum=0
     for i in lis:
       sum=sum+i
     print(sum)
     print("average=",sum/m)

     OUTPUT= enter the number of elements5
             enter the numbers1
             enter the numbers2
             enter the numbers3
             enter the numbers4
             enter the numbers5
              [1, 2, 3, 4, 5]
               SUM=15
              average= 3.0

}

9) write program to display all the numbers which are divisible by 11 nut not by 2 between 100 and 500

{
    
     list1=[]
     divisible=[]
     for i in range(100,500):
      list1.append(i)
        print(list1)
      for i in list1:
       if(i%11==0 and i%2!=0):
         divisible.append(i)
        print("divisible by 11=",divisible)

        OUTPUT=divisible by 11= [121, 143, 165, 187, 209, 231, 253, 275, 297, 319, 341, 363, 385, 407, 429, 451, 473, 495]

}

10) FIND FACTORIAL NUMBERS TILL 00 ENTER

{

     n2=int(input("enter the size of array"))
     list2=[]
     for i in range (n2):
      x=int(input("enter the numbers"))
      if (x==00):
      break
      else:
       list2.append(x)
      fact=1
     for i in list2:
       fact=fact*i
     print(fact)

     OUTPUT=
     enter the size of array5
     enter the numbers1
     enter the numbers2
     enter the numbers4
     enter the numbers0
      1
      2
      8

}


*) If user enters 6,then print 1,2,3,4,5 else print numbers 1 to 10 except 6

{  

     number=int(input("enter the size of array"))
     list3=[]
     for i in range(number):
       x=int(input("enter the numbers"))
       list3.append(x)
      print(list3)
      print("1","2","3","4","5","7","8","9","10")
        if(x==6):
       for i in range(1,6):
       print(i)

     OUTPUT=enter the size of array2
            enter the numbers1
            [1]
            1 2 3 4 5 7 8 9 10
            enter the numbers6
            [1, 6]
            1 2 3 4 5 7 8 9 10
            1
            2
            3
            4
            5

}

*) CALCULATOR

{

      a=int(input("enter value of a"))
      b=int(input("enter value of b"))
      for i in range (1,5):
         n=int(input("enter the n"))

        if(n==1):
         print("sum=",a+b)
        elif(n==2):
         print("dif=",a-b)
        elif(n==3):
          print("prod=",a*b)
        else:
         print("div=",a/b)

       OUTPUT=enter value of a5
              enter value of b2
              enter the n1
              sum= 7
              enter the n2
              dif= 3
              enter the n3
              prod= 10
              enter the n4
              div= 2.5

}

*)  DEFINE 10 NAMES AND ADD SURNAME TO ALL THOSE USING FUNCTION

{   

       def add_suname(names,surname):
        full_names=[names +'']
        return full_names

        names=["sukanya","siri","shiva","mitra","rudrappa","kasu","anu","ammu","gundu","danu"]
        print(names)
       common_surname=input("enter the sirname")
       full_names_with_surname=add_surname(names,common_surname)

       for full_name in full_names_with_surname:
         print(full_name)

       OUTPUT=['sukanya', 'siri', 'shiva', 'mitra', 'rudrappa', 'kasu', 'anu', 'ammu', 'gundu', 'danu']
              enter the sirnamekannal
              sukanya kannal
              siri kannal
              shiva kannal
              mitra kannal
              rudrappa kannal
              kasu kannal
              anu kannal
              ammu kannal
              gundu kannal
              danu kannal

}








  
 