#include<iostream>
#include<cmath>
using namespace std;
int main()
{
	int numbers = 12345;
		int revNumbers = 0;
		//Reverse and reorder the number
		while (numbers)
		{
			//Get the last number of 'numbers' and add it to 'revNumber'
			revNumbers = revNumbers * 10 + numbers % 10;
			//Remove the last number from 'numbers'
			numbers /= 10;

		}

		cout << "Reversed numbers: " << revNumbers << "\n";
		return 0;
	

}
