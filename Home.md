Welcome to the -WSQ09.cpp wiki!

/*
#WSQ09
Main: Loops
By: Jorge Cervantes
#TC1017
Referencia: XXXXX
---------------------------------------------------------------------
*/

#include <iostream>
#include <string>
using namespace std;

string ans;
int fact, n;
char m;
long total;

void orden(){

if( n < 0 ){
	m = 1;
}
else{

	if( n >= 0 && n <= 25){
		m = 2;
	}
	else{
		m = 3;
	}
}

}

int main(){

	cout << "En estre programa despejaremos factorisaremos un numero no negativo\n";
	do{
	cout << "Dame un nuemro entero no mayor a 25 "; // El programa no puede factorizar un numero mayor a 25 ya que long no puede con un numero mas grande.
	cin >> n;
	fact = 0;
	total = 1;
orden();
	switch(m){

	case(1):

cout << "Tu nuemero es invalido ya que es un negativo, intenta de nuevo\n";
ans = "si";

	break;

	case(2):

cout << "" << n << "!= ";

do{
	fact = 1 +fact;
cout << "" << fact << ", ";
	total = total * fact;
}while(fact < n);
cout << "el total es " << total << ".\n";
cout << "Una mas???\n";
cin >> ans;

	break;

	case(3):

cout << "Numero mayor a 25, intenta de nuevo.\n";
ans = "si";
n = 1;

	break;
}

}while( ans == "si" || ans == "SI" || ans == "Si" || ans == "s");

cout << "Fin\n";

return 0;
}