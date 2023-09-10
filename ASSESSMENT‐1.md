# 4 QUESTIONS AND ANSWER CODES OF ASSESSMENT 1

1) TAKE INPUT STRING FROM THE USER AND CHECK WETHER IT IS PALINDROME OR NOT

{
   
     def is_palindrome(s):
       return s==s[::-1]
       user_input=input("enter a string")
        if is_palindrome(user_input):
          print("given string is palindrome")
        else:
          print("given string is not palindrome")

        OUTPUT=
        enter a string gagag
        given string is palindrome

}

2) ENTER A NUMBER FROM USER AND CHECK WETHER IT IS A PALINDROME OR NOT IF IT IS DIVISIBLE BY 3,7,9,11 THEN PRINT DIVISIBLE ELSE PRINT PRIME

{

       n=int(input("enter the number"))
       for i in range(2,n):
        if(n%2==0):
       print("it is not prime")
       if((n%3==0) or (n%7==0) or (n%9==0)or (n%11==0)):
         print("is divisible by 3,7,9,11")
       else:
         print("not divisible by 3,7,9,11")
       break
      else:
       print("it is a prime")

     OUTPUT= enter the number7
             it is a prime

}

 3) print the pattern
           
 {

     n = int(input("Enter the number of rows"))
     for i in range(0, n):
        for j in range(i,n):
            # printing stars
            print("*",end="")
               print()

    OUTPUT:
         Enter the number of rows5

          *****
          ****
          ***
          **
          *
}

4) READ NO OF ELEMENTS FROM THE USER AND STORE EVEN AND ODD NUMBERS IN TWO DIFFERENT LISTS

{
        
        even_numbers = []

        odd_numbers = []

        num_elements = int(input("Enter the number of elements: "))

        for num in range(num_elements):
         num = int(input("Enter a number: "))
          if num % 2 == 0:
          even_numbers.append(num)
          else:
           odd_numbers.append(num)

        print("Even numbers:", even_numbers)
        print("Odd numbers:", odd_numbers)

           OUTPUT:
            
             Enter the number of elements: 4
             Enter a number: 1
             Enter a number: 2
             Enter a number: 3
             Enter a number: 4
             Even numbers: [2, 4]
             Odd numbers: [1, 3]

}


