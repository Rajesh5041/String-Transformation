import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String str = sc.nextLine();
        long k = sc.nextLong();

        // Since shifting by 26 gives the same character
        k = k % 26;

        StringBuilder result = new StringBuilder();

        for (char ch : str.toCharArray()) {
            char newChar = (char) ((ch - 'a' + k) % 26 + 'a');
            result.append(newChar);
        }

        System.out.println(result.toString());

        sc.close();
    }
}