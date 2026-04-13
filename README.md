namespace Circle_Calculations_Homework_Y9
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Enter the diameter of a circle.");
            double diameter = Convert.ToDouble(Console.ReadLine());
            Console.WriteLine();

            Console.WriteLine("Enter the angle of a particular sector.");
            double angle = Convert.ToDouble(Console.ReadLine());
            Console.WriteLine();

            if(diameter <= 0)
            {
                Console.WriteLine("The diameter of the circle must be greater than 0.");
            }
            else if(angle <= 0 || angle >= 360)
            {
                Console.WriteLine("The angle of the sector must be between 0 and 360 degrees.");
			}
			else
            {
                //RADIUS
                double radius = (diameter / 2);
                Console.WriteLine("Radius = " + radius);

                //WHOLE CIRCLE AREA
                double circlearea = (Math.PI * radius * radius);
                Console.WriteLine("Area of whole circle = " + circlearea);

                //WHOLE CIRCUMFERENCE LENGTH
                double circlecircumference = (2 * Math.PI * radius);
                Console.WriteLine("Circumference of whole circle = " + circlecircumference);

                //ARC LENGTH
                double arclength = (angle * circlecircumference / 360);
                Console.WriteLine("Arc length of sector = " + arclength);

            }
		}
    }
}
