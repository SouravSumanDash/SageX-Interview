# SageX-Interview
Interview Questions and Answers


employees(id, manager_id, name)

SELECT 
   e.id,
   e.name,
   e.manager_id
FROM employees e


import java.util.Scanner;

public class Assignment {

public static void main(String[] args) {
Scanner s = new Scanner(System.in);
System.out.println("Enter the base price of goods:");
double bp = sc.nextDouble();
System.out.println("Enter the sales tax of goods:");
double st = sc.nextDouble();

System.out.println("Enter the import duty percentage of goods:");
double d = sc.nextDouble();

double st = (10 /100) * bp;
double p = (5 /100) * bp;

double fp = bp + st + d ;

System.out.println("Base Price : " + bp);
System.out.println("Sales Tax:" + st);
System.out.println(" Import Duty: " + d);
System.out.println("Final price: " + fp);
}
}

