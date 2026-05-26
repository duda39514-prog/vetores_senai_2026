# Atividades Vetores

Essas são as atividades sobre vetores feitas em aula e corrigidas. (A maioria feita junto com o professor)

# Atividade 1
```c
#include <stdio.h>
void main(){
	char numeros[5] = {65, 66, 67, 68, 69};
	char nome[10] = "Arnaldo Silva";
	printf("%c\n", numeros[0]);
	printf("%c\n", numeros[1]);
	printf("%c\n", numeros[2]);
	printf("%d\n", numeros[3]);
	printf("%d\n", numeros[4]);
	printf("%s\n", numeros);
	printf("%c\n", nome[0]);//Mostra a primeira letra do nome 
	printf("%s\n", nome);//Mostra o nome 
	getch();
}
```

# Atividade 2
```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <stdio.h>
void main (){
      char numeros[5] = {65, 66, 67, 68, 69};
      printf("%c\n", numeros[0]);
      printf("%c\n", numeros[1]);
      printf("%c\n", numeros[2]);
      printf("%c\n", numeros[3]);
      printf("%c\n", numeros[4]);
      printf("%s\n", numeros);
      getch();
}
```

# Atividade 3

```c
#include <stdio.h>
void main(){
	char numeros[5] = {65, 66, 67, 68, 69};
	char nome[10] = "Arnaldo Silva";
	printf("%c\n", numeros[0]);
	printf("%c\n", numeros[1]);
	printf("%c\n", numeros[2]);
	printf("%d\n", numeros[3]);
	printf("%d\n", numeros[4]);
	printf("%s\n", numeros);
	printf("%c\n", nome[0]);//Mostra a primeira letra do nome 
	printf("%s\n", nome);//Mostra o nome 
	getch();
}
```


# Atividade 4

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
void main(){
    //Gerar números pseudo aleatório a partir do tempo
    float numeros[10];
    //Obtem um tempo aleatório do relógio do computador 
    srand(time(NULL));
    //Preencher o vetor com os números de 20 a 50
    for(int i = 0; i < 10; i++){
    	numeros[i] = rand() %31 + 20;
		printf("%.0f\n", numeros[i]);
	}
	getch();
}

```

# Atividade 5

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
void main(){
	char nome[7][50] = {
	"Osmar Motta",
	"Osmar Educado",
	"Osmar Dito",
	"Osmar Amado",
	"Jacinto Pena", 
	"Jacinto Paixão",
	"Jacinto Raiva"
	}; //Um vetor de String é uma matriz
	
	//Percorrer o vetor mostrando nomes
	for(int i = 0; i < 7; i++){
		printf("%s\n", nome[i]);
	}
	getch();
}
```

# Atividade 6

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
void main(){
    //Gerar números pseudo aleatório a partir do tempo
    float numeros[10];
    //Obtem um tempo aleatório do relógio do computador 
    srand(time(NULL));
    //Preencher o vetor com os números de 1 a 100
    for(int i = 0; i < 10; i++){
    	numeros[i] = rand() %101;
	}
	//Mostrar os números gerados sem casa decimais 
	for(int i = 0; i < 10; i++){
		printf("%.0f\n", numeros[i]);
	}
	getch();
}
```

# Atividade 7

```c
#include <stdio.h>
void main(){
    int matriz[5][5]={
	{1, 18, 4, 7, 3},
	{10, 8, 14, 17, 31},
	{11, 81, 41, 71, 13},
	{19, 24, 4, 70, 30},
	{27, 18, 4, 78, 33},
	};
	for(int i = 0; i < 5; i++){//Mostra as linhas
	for(int j = 0; j < 5; j++){
		printf("%d", matriz[i][j]);
	}
	printf("\n");
}
	getch();
}
```

# Atividade 8

```c
#include <stdio.h>
void main(){
    int matriz[5][5]={
	{1, 18, 4, 7, 3},
	{10, 8, 14, 17, 31},
	{11, 81, 41, 71, 13},
	{19, 24, 4, 70, 30},
	{27, 18, 4, 78, 33},
	};
	for(int i = 0; i < 5; i++){//Mostra as linhas
	for(int j = 0; j < 5; j++){
		printf("%d", matriz[i][j]);
	}
	printf("\n");
}
	getch();
}
```

# Atividade 9

```c
#include <stdio.h>
void main(){
    int matriz[5][5]={
	{1, 18, 4, 7, 3},
	{10, 8, 14, 17, 31},
	{11, 81, 41, 71, 13},
	{19, 24, 4, 70, 30},
	{27, 18, 4, 78, 33},
	};
	for(int i = 0; i < 5; i++){//Mostra as linhas
	for(int j = 0; j < 5; j++){
		printf("%d", matriz[i][j]);
	}
	printf("\n");
}
	getch();
}
```

# Atividade 10

```c
#include <stdio.h>
void main(){
    int matriz[5][5]={
	{1, 18, 4, 7, 3},
	{10, 8, 14, 17, 31},
	{11, 81, 41, 71, 13},
	{19, 24, 4, 70, 30},
	{27, 18, 4, 78, 33},
	};
	for(int i = 0; i < 5; i++){//Mostra as linhas
	for(int j = 0; j < 5; j++){
		printf("%d ", matriz[i][j]);
	}
	printf("\n");
}
	getch();
}
```
