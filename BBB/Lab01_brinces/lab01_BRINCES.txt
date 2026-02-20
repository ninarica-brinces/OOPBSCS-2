#include <iostream>
using namespace std;
int main(){
	
	int x = 10, y = 20;
	int *px, *py;
	int *p;
	
	p = &x, &y;
   	
	cout <<"before swapping:\n"<< endl;
    cout <<"x = " << x << endl;
    cout <<"y = " << y << "\n" << endl;
    
    swap(x, y); 
	
	cout <<"after swapping:\n"<< endl;
	cout <<"x = " << x << endl;
    cout <<"y = " << y << endl;

    
    return 0;
}