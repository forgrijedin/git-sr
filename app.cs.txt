//version 1.0.0 
using System;
   class App {
    static int Subtract(int a, int b) {
        return a - b;
    }
       static void Main() {
        Console.WriteLine("Калькулятор v2.0-FINAL");
        Console.Write("Введите первое чсило: ");
        int a =int.Parse(Console.ReadLine());
        Console.Write("Введите второе чсило: ");
        int b = int.Parse(Console.ReadLine());
        Console.Write("Выберите операцию (+, -, *): ");
        string op = Console.ReadLine();
        
        if (op == "+") Console.WriteLine($"Результат: {a +b}");
        else if (op == "-") Console.WriteLine($"Результат: {Subtract(a, b)}");
        else if (op == "*") Console.WriteLine($"Результат: {a * b}");
        else Console.WriteLine("Неизвестная операция");
       }
   }
