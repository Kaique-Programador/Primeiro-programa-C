# Primeiro-programa-C
Programa feito com coisas básicas em linguagem C 

#include <stdio.h>
#include <ctype.h>
#include <stdlib.h>
#include <string.h>

int Par_Impar()
{
    int x;
    
    printf("Digite um numero: ");
    scanf("%d",&x);
    
    if((x%2)==0){
        printf("\n\tEste numero eh PAR\n\n");
    }else{
        printf("\n\tEste numero eh IMPAR\n\n");
    }
    
    system("pause");
        
    return 0;
}

int IMC()
{
    float peso,altura;
    float imc;
    
    
    printf("\n\nDigite seu peso: \n");
    scanf("%f",&peso);
    printf("Digite a sua altura: \n");
    scanf("%f",&altura);
    
    imc = peso / (altura * altura);
    
    printf("\nSeu IMC eh: %2.f\n",imc);
    
    if(imc<18.5){
        printf("\nVoce esta abaixo do peso!!!\n\n");
    }else if(imc > 18.5 && imc < 24.9){
        printf("\nVoce esta no peso ideal!!!\n\n");
    }else if(imc > 25 && imc < 29.9){
        printf("\nVoce esta com sobrepeso!!!\n\n");
    }else if(imc > 30){
        printf("\nVoce esta com obesidade!!!\n\n");
    }
    
    system("pause");
    
    return 0;
}

int Tabuada()
{
    int x;
    int soma;
    printf("\nDigite qual tabuada vc quer: ");
    scanf("%d",&x);
    
    if(x==1){
        printf("\nTabuada do 1:\n");
        for(int i=1;i<=10;i++){
        printf("\n1 * %d = %d",i,soma=1*i);
        }
    }else if(x==2){
        printf("\nTabuada do 2:\n");
        for(int i=1;i<=10;i++){
        printf("\n2 * %d = %d",i,soma=2*i);
        }
    }else if(x==3){
        printf("\nTabuada do 3:\n");
        for(int i=1;i<=10;i++){
        printf("\n3 * %d = %d",i,soma=3*i);
        }
    }else if(x==4){
        printf("\nTabuada do 4:\n");
        for(int i=1;i<=10;i++){
        printf("\n4 * %d = %d",i,soma=4*i);
        }
    }else if(x==5){
        printf("\nTabuada do 5:\n");
        for(int i=1;i<=10;i++){
        printf("\n5 * %d = %d",i,soma=5*i);
        }
    }else if(x==6){
        printf("\nTabuada do 6:\n");
        for(int i=1;i<=10;i++){
        printf("\n6 * %d = %d",i,soma=6*i);
        }
    }else if(x==7){
        printf("\nTabuada do 7:\n");
        for(int i=1;i<=10;i++){
        printf("\n7 * %d = %d",i,soma=7*i);
        }
    }else if(x==8){
        printf("\nTabuada do 8:\n");
        for(int i=1;i<=10;i++){
        printf("\n8 * %d = %d",i,soma=8*i);
        }
    }else if(x==9){
        printf("\nTabuada do 9:\n");
        for(int i=1;i<=10;i++){
        printf("\n9 * %d = %d",i,soma=9*i);
        }
    }else if(x==10){
        printf("\nTabuada do 10:\n");
        for(int i=1;i<=10;i++){
        printf("\n10 * %d = %d",i,soma=10*i);
        }
    }
    printf("\n\n\n");

    system("pause");

    return 0;
}

char Decodificador()
{
    char msg[100];
    int i, rot;

    printf("Digite a palavra a ser cifrada: ");
    scanf("%s", msg);
    printf("\n\nQuantidade de rotacoes: ");
    scanf("%d", &rot);

    for(i = 0; i < (int)strlen(msg); i++){
        if(isupper(msg[i])){
            msg[i] = ((msg[i] - 'A' + rot) %26) + 'A';
        }else if(islower(msg[i])){
            msg[i] = ((msg[i] - 'a' + rot) %26) + 'a';
        }
    }
    printf("\nPalavra cifrada: %s\n", msg);

    for(i = 0; i < (int)strlen(msg); i++){
        if(isupper(msg[i])){
            msg[i] = ((msg[i] - 'A' - rot + 26) % 26) + 'A';
        }else if(islower(msg[i])){
            msg[i] = ((msg[i] - 'a' - rot + 26) % 26) + 'a';
        }
    }
    printf("\nPalavra decifrada: %s\n", msg);

    system("pause");

    return 0;
 }

int main()
{
    system("color 1F");
    
    
    int funcoes;
    
    printf("\n\n\t\tBem vindo ao Menu de Opcoes\n");
    printf("\t\tDesenvolvido por: Kaique Roniery\n");
    do{
        printf("\n\t\tMENU DE OPCAO\n");
        printf("\t\t1 - Par ou Impar\n");
        printf("\t\t2 - Calculo do IMC\n");
        printf("\t\t3 - Tabuada\n");
        printf("\t\t4 - Decodificador\n");
        printf("\t\t5 - Sair\n");
        
        printf("\n\nEscolha uma opcao: \n");
        scanf("%d", &funcoes);

        system("cls");
        


    switch(funcoes){
        case 1:
        printf("\nEscolhido opção 1: \n");
        Par_Impar();
        break;
        case 2:
        printf("\nEscolhido opção 2: \n");
        IMC();
        break;
        case 3:
        printf("\nEscolhido opção 3: \n");
        Tabuada();
        break;
        case 4:
        printf("\nEscolhido opção 4: \n");
        Decodificador();
        break;
        case 5:
        printf("\nSaindo...\n");
        break;
        default:
        printf("Opção invalida!!! \n");
        break;
        }
    }while(funcoes != 5);


}
