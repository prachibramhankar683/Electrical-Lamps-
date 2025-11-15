# Electrical-Lamps-
Design a C Program to Stimulate the Operation of an Electrical Lamp where the program takes the input values of either 0 or 1, representing the lamp is on or off respectively.

 #include<stdio.h>
      
  int main()
  
  {
  
  int value;
  
  printf(“Enter value (0 for OFF, 1 for ON):”);   
  
  scanf("%d", &value);

 if (value== 1)

 {
 
 printf("The lamp is ON\n");
 
 }
 else if (value == 0)
 {
 printf("The lamp is OFF\n");
 
 }
 
else

{

printf("Invalid input! Please enter 0 or 1.\n");

}

return 0;

}
