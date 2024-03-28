//Faça um programa que peça uma nota, entre zero e dez. Mostre uma mensagem caso o valor seja inválido e continue pedindo até que o usuário informe um valor válido.

import java.util.Scanner;
public class Main {
  public static void main(String[] args) {
    Scanner ler = new Scanner(System.in);
    int nota;
    System.out.println("Digite uma nota de 0 a 10: ");
    nota = ler.nextInt();
    while(nota < 0 || nota > 10){
      System.out.println("Nota inválida. Digite uma nota de 0 a 10: ");
      nota = ler.nextInt();
    }
    System.out.println("Nota válida.");

    
  }

 
}