# Studentmark
import java.util.Scanner;
class StudentGrade{
public static void main(String[] args){
Scanner sc=new Scanner(System.in);

String name;
int marks;
int total;
float average;
System.out.println("Enter your name:");
name=sc.nextLine();
total=0;
for(int i=0;i<5;i++){
System.out.println("Enter your marks:"+(i+1));
marks=sc.nextInt();
total=total+marks;
}
average=total/5.0f;
char grade;
if(average>=90){
grade='A';
}else if(average>=80){
grade='B';
}else{
grade='C';
}
System.out.println("===STUDENT RESULT===");
System.out.println("NAME="+name);
System.out.println("TOTAL="+total);
System.out.println("AVERAGE="+average);
System.out.println("STUDENT GRADE="+grade);
}
}

