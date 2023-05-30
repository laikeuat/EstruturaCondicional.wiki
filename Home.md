# Algoritmos e Programação (1° semestre)
## Estruturas condicionais

Estruturas condicionais permitem que tenhamos
diferentes fluxos de execução dentro do mesmo
algoritmo/programa.

A condição de uma estrutura condicional pode conter
qualquer operador relacional.
![image](https://github.com/laikeuat/EstruturaCondicional/assets/135070495/88fb7138-9147-415e-a4a7-ceeeae773129)
### Exemplo de problema:
Faça um algoritmo que receba um número. Se esse
número for diferente de zero, deve ser mostrado o
número recebido e a metade desse número. Se esse
número for zero, deve ser mostrado apenas ele
mesmo

    import java.util.*;
    public class exemplo {
        public static void main(String[] args) {
            Scanner entrada = new Scanner(System.in);
            int num=entrada.nextInt();
            if(num!=0){
                System.out.println(num);
                num=num/2;
            }
            System.out.println(num);
        }
    }