# QUESTIONS AND ANSWERS OF ASSESSMENT 2

1) WRITE CODE TO PRINT 'HUMPTY' IF THE NUMBER IS DIVISIBLE BY 3 AND IF 5,THEN PRINT 'DUMPTY',IF IT DIVISIBLE BY BOTH 3 AND 5,THEN PRINT 'HUMPTY_DUMPTY'.

{

      def Humpty_Dumpty(number):
       if number % 3 == 0 and number % 5 == 0:
        return "Humpty_Dumpty"
       elif number % 3 == 0:
        return "Humpty"
       elif number % 5 == 0:
        return "Dumpty"
       else:
        return number


       num = int(input("Enter a number: "))
       output = Humpty_Dumpty(num)
       print(output)

       OUTPUT: Enter a number: 60
               Humpty_Dumpty

2) READ TWO MATRICES AND PERFORM MATRIX MULTIPLICATION

{
     
       def input_matrix(rows, cols):
        matrix = []
        print(f"Enter the {rows}x{cols} matrix:")
          for i in range(rows):
          row = []
          for j in range(cols):
            element = float(input(f"Enter element at position ({i+1}, {j+1}): "))
               row.append(element)
            matrix.append(row)
           return matrix

       def matrix_multiplication(matrix_a, matrix_b):
          result_matrix = []
         for i in range(len(matrix_a)):
           row = []
           for j in range(len(matrix_b[0])):
            sum = 0
            for k in range(len(matrix_b)):
                 sum += matrix_a[i][k] * matrix_b[k][j]
                row.append(sum)
            result_matrix.append(row)
         return result_matrix

       matrix_a = input_matrix(3, 2)

      matrix_b = input_matrix(2, 3)

     result_matrix = matrix_multiplication(matrix_a, matrix_b)

     print("\nMatrix A:")
      for row in matrix_a:
       print(row)

    print("\nMatrix B:")
     for row in matrix_b:
      print(row)

    print("\nResultant Matrix (A * B):")
    for row in result_matrix:
     print(row)

     OUTPUT:
     Enter the 3x2 matrix:
     Enter element at position (1, 1): 2
     Enter element at position (1, 2): 1
     Enter element at position (2, 1): 0
     Enter element at position (2, 2): 4
     Enter element at position (3, 1): 1
     Enter element at position (3, 2): 2
     Enter the 2x3 matrix:
     Enter element at position (1, 1): 7
     Enter element at position (1, 2): 9
     Enter element at position (1, 3): 5
     Enter element at position (2, 1): 3
     Enter element at position (2, 2): 1
     Enter element at position (2, 3): 0

     Matrix A:
     [2.0, 1.0]
     [0.0, 4.0]
     [1.0, 2.0]

      Matrix B:
     [7.0, 9.0, 5.0]
     [3.0, 1.0, 0.0]

      Resultant Matrix (A * B):
     [17.0, 19.0, 10.0]
     [12.0, 4.0, 0.0]
     [13.0, 11.0, 5.0]

3)PRINT THE NUMBER OF MULTIPLES OF 3 AND 5BETWEEN THE GIVEN RANGE(RANGE SHOLUD BE USER INPUT)

{

    def multiples_sum(limit):
      result = 0
       for num in range(limit + 1):
         if num % 3 == 0 or num % 5 == 0:
            result += num
      return result

     # Example usage:
     limit = int(input("Enter the limit: "))
     total_sum = multiples_sum(limit)
     print(f"The sum of multiples of 3 and 5 between 0 and {limit} is: {total_sum}")

     OUTPUT: Enter the limit: 20
             The sum of multiples of 3 and 5 between 0 and 20 is: 98
