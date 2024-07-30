# Implementation of STACK Data structure:


class Stack:
   
     def __init__(self, max_size=5):
        self.max_size = max_size
        self.stack = []
        self.top = -1

    def is_full(self):
        return self.top == self.max_size - 1

    def is_empty(self):
        return self.top == -1

    def push(self, element):
        if self.is_full():
            print("Stack is full")
        else:
            self.stack.append(element)
            self.top += 1

    def pop(self):
        if self.is_empty():
            print("Stack is empty")
            return None
        else:
            element = self.stack.pop()
            self.top -= 1
            return element

    def peek(self):
        if self.is_empty():
            print("Stack is empty")
            return None
        else:
            return self.stack[self.top]

    def print_stack(self):
        if self.is_empty():
            print("Stack is empty")
        else:
            print("Elements in stack:", self.stack)


     def main():
       s = Stack()
        while True:
        print("\n1: Push\n2: Pop\n3: Peek\n4: Print stack\n5: Exit")
        ch = int(input("Enter your choice: "))
        if ch == 1:
            if s.is_full():
                print("Stack is full")
            else:
                e = int(input("Enter element to be pushed: "))
                s.push(e)
        elif ch == 2:
            if s.is_empty():
                print("Stack is empty")
            else:
                e = s.pop()
                print(f"Popped element is: {e}")
        elif ch == 3:
            if s.is_empty():
                print("Stack is empty")
            else:
                e = s.peek()
                print(f"Top element is: {e}")
        elif ch == 4:
            s.print_stack()
        elif ch == 5:
            break
        else:
            print("Invalid choice")

    if __name__ == "__main__":
    main()

# Implementation of QUEUE Data structure

