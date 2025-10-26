
# Islam Ahmed  Ramadan
import java.util.ArrayList;
import java.util.Scanner;


public class Main {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
int num=((int)(Math.random()*100)+1);
int mynum;
int mychanse;
 System.out.println(":: start the my game ::");

for( mychanse=10-1;mychanse>=0;mychanse--) {
    System.out.print("::enter the number ::");
    mynum = input.nextInt();
    System.out.println("your have now " + mychanse);
    if (mychanse!=0){
        if (mynum > num) {
            System.out.println("your num is > random num is(--):" + mychanse);


        } else if (mynum < num) {
            System.out.println("your num is < random num is(++):" + mychanse);

        } else {
            System.out.println("your num is == random num is  and win:" + mychanse);

        }
    }
else{
        System.out.println("im sorry your lose in game:" + mychanse);
        System.out.println("the random number is:" + num);

    }
}

    }

}



