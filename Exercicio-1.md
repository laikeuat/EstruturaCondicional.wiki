# Exercício 1
### Faça um algoritmo que receba dois números inteiros (digitados pelo usuário) e mostre o maior e o menor número digitado.


    import java.util.*;
    public class ex1 {
        public static void main(String[] args) {
            Scanner entrada = new Scanner(System.in);
            int num1= entrada.nextInt();
            int num2= entrada.nextInt();
            int maior;
            int menor;
            if(num1>num2){
                maior=num1;
                menor=num2;
            } else{
                maior=num2;
                menor=num1;
            }
            System.out.println("o menor numero inserido é: "+maior+" e o menor é: "+menor);
        
        }
    }