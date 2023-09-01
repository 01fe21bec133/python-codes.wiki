# 4 QUESTIONS AND ANSWER CODES OF ASSESSMENT 1

 TAKE INPUT STRING FROM THE USER AND CHECK WETHER IT IS PALINDROME OR NOT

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

 ENTER A NUMBER FROM USER AND CHECK WETHER IT IS A PALINDROME OR NOT IF IT IS DIVISIBLE BY 3,7,9,11 THEN PRINT DIVISIBLE ELSE PRINT PRIME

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



n = int(input("Enter the number of rows"))
for i in range(0, n):
        for j in range(i,n):
            # printing stars
            print("*",end="")