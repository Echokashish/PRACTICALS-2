1. Write a C# program to calculate the factorial of a given number using while
and for loop.

CODE:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace kashish2
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.Write("Enter a number: ");
            int num = int.Parse(Console.ReadLine());

            int i = 1;
            long factorialWhile = 1;
            while (i <= num)
            {
                factorialWhile *= i;
                i++;
            }

            long factorialFor = 1;
            for (int j = 1; j <= num; j++)
            {
                factorialFor *= j;
            }

            Console.WriteLine($"\nFactorial of {num} using while loop: {factorialWhile}");
            Console.WriteLine($"Factorial of {num} using for loop: {factorialFor}");

            Console.ReadLine();
        }
    }
}

OUTPUT:  <img width="472" height="162" alt="image" src="https://github.com/user-attachments/assets/ca4ce4fd-fab5-40ae-a660-83d943e94784" />

2. Write a C# program to check whether the entered number is a prime
number or not.

CODE:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace kashish2
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.Write("Enter a number: ");
            int num = int.Parse(Console.ReadLine());

            bool isPrime = true;

            if (num <= 1)
            {
                isPrime = false;
            }
            else
            {
                for (int i = 2; i <= Math.Sqrt(num); i++)
                {
                    if (num % i == 0)
                    {
                        isPrime = false;
                        break;
                    }
                }
            }

            if (isPrime)
                Console.WriteLine($"{num} is a Prime number.");
            else
                Console.WriteLine($"{num} is not a Prime number.");

            Console.ReadLine();
        }
    }
}


OUTPUT:   <img width="339" height="99" alt="image" src="https://github.com/user-attachments/assets/33f6b9ca-ecf2-432d-87f2-7e8768741dab" />

3. Write a C# program to reverse a given number.

CODE: 

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace kashish2
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.Write("Enter a number: ");
            int num = int.Parse(Console.ReadLine());

            int reversed = 0;
            int original = num;

            while (num != 0)
            {
                int digit = num % 10;
                reversed = reversed * 10 + digit;
                num /= 10;
            }

            Console.WriteLine($"Reversed number of {original} is {reversed}");
            Console.ReadLine();
        }
    }
}


OUTPUT:   <img width="387" height="76" alt="image" src="https://github.com/user-attachments/assets/353c6109-6336-476c-86ec-11fbd8fd707d" />

4. Write a C# program to check whether a number is a palindrome or not.

CODE:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace kashish2
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.Write("Enter a number: ");
            int num = int.Parse(Console.ReadLine());

            int original = num;
            int reversed = 0;

            while (num != 0)
            {
                int digit = num % 10;
                reversed = reversed * 10 + digit;
                num /= 10;
            }

            if (original == reversed)
                Console.WriteLine($"{original} is a Palindrome number.");
            else
                Console.WriteLine($"{original} is not a Palindrome number.");

            Console.ReadLine();
        }
    }
}

OUTPUT:     <img width="440" height="78" alt="image" src="https://github.com/user-attachments/assets/f9e32ad2-bd47-415b-9402-aebb3a1fc6ce" />

5. Write a C# program to find the sum of digits of a given number.

CODE:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace kashish2
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.Write("Enter a number: ");
            int num = int.Parse(Console.ReadLine());

            int sum = 0;
            int original = num;

            while (num != 0)
            {
                int digit = num % 10;
                sum += digit;
                num /= 10;
            }

            Console.WriteLine($"Sum of digits of {original} is {sum}");
            Console.ReadLine();
        }
    }
}


OUTPUT:    <img width="363" height="65" alt="image" src="https://github.com/user-attachments/assets/c64e804b-c535-4cbb-bbff-665a8dace2b9" />

6. Create a menu-driven program to manage student marks:
Enter marks of 3 subjects
Calculate total and average
Display grade based on average
Note: Use if-else ladder for grading:
A: 80 and above
B: 60–79
C: 40–59
F: Below 40

CODE:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace kashish2
{
    internal class Program
    {
        static void Main(string[] args)
        {
            int sub1 = 0, sub2 = 0, sub3 = 0;
            int total = 0;
            double average = 0;
            string grade = "";
            bool marksEntered = false;
            int choice;

            do
            {
                Console.WriteLine("\n--- Student Marks Management ---");
                Console.WriteLine("1. Enter Marks of 3 Subjects");
                Console.WriteLine("2. Calculate Total and Average");
                Console.WriteLine("3. Display Grade");
                Console.WriteLine("4. Exit");
                Console.Write("Enter your choice: ");
                choice = int.Parse(Console.ReadLine());

                switch (choice)
                {
                    case 1:
                        Console.Write("Enter marks for Subject 1: ");
                        sub1 = int.Parse(Console.ReadLine());
                        Console.Write("Enter marks for Subject 2: ");
                        sub2 = int.Parse(Console.ReadLine());
                        Console.Write("Enter marks for Subject 3: ");
                        sub3 = int.Parse(Console.ReadLine());
                        marksEntered = true;
                        break;

                    case 2:
                        if (marksEntered)
                        {
                            total = sub1 + sub2 + sub3;
                            average = total / 3.0;
                            Console.WriteLine($"Total Marks: {total}");
                            Console.WriteLine($"Average Marks: {average:F2}");
                        }
                        else
                        {
                            Console.WriteLine("Please enter marks first.");
                        }
                        break;

                    case 3:
                        if (marksEntered)
                        {
                            if (average >= 80)
                                grade = "A";
                            else if (average >= 60)
                                grade = "B";
                            else if (average >= 40)
                                grade = "C";
                            else
                                grade = "F";

                            Console.WriteLine($"Grade: {grade}");
                        }
                        else
                        {
                            Console.WriteLine("Please calculate total and average first.");
                        }
                        break;

                    case 4:
                        Console.WriteLine("Exiting program...");
                        break;

                    default:
                        Console.WriteLine("Invalid choice. Please try again.");
                        break;
                }
            } while (choice != 4);
        }
    }
}


OUTPUT:  <img width="643" height="625" alt="image" src="https://github.com/user-attachments/assets/f08ca28e-70fc-4817-9298-9a7107b7acb3" />
