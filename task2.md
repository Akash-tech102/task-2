using System;

class Program
{
    static void Main(string[] args)
    {
        int n = 6;
        bool prime = true;

        for (int i = 2; i <= Math.Sqrt(n); i++)
        {
            if (n % i == 0)
            {
                prime = false;
                break;
            }
            else
            {
                prime = true;
                break;
            }

        };
        Console.WriteLine(prime ? "Prime Aan" : "Prime Alla");
    }
}
