# lab_6892D151 : Factorial Calculation
#include<stdio.h>
long calculate_factorial(int number)
{
  long res=1;
  inti;
  if(number<0 || number > 20)
  {
     return -1;
  }
  for(i = 2; i <= number; i++)
  }
     res = res * i;
  }
  return res;
}
int main()
{
  int n;  
  long ans;   
  printf("Input a positive integer: ")
  scanf("%d",&n);
  ans = calculate_factorial(n);
  if(ans == -1)    
  {
     printf("The number inputted should be between 1 and 20.\n");    
  }    
  else    
  {
     printf("Factorial: %ld\n",ans);    
  }
  return 0;
}
