import java.util.Scanner;
public class Main {

    private static char[][] board = new char[3][3];
    private static char currentPlayer = 'X';
    private static Scanner scanner = new Scanner(System.in);

    public static void main(String[] args) {
        System.out.println("=== Welcome to Tic Tac Toe ===");
        System.out.println("Instructions:");
        System.out.println(" - The board has 3 rows and 3 columns.");
        System.out.println(" - Players take turns entering their move as: row column");
        System.out.println(" - Example: Enter '0 2' to place your mark on row 0, column 2.\n");

        boolean playAgain = true;
        while (playAgain) {
            initializeBoard();
            playGame();
            playAgain = askToPlayAgain();
        }

        System.out.println("Thanks for playing Tic Tac Toe! Goodbye!");
        scanner.close();
    }

  
    //  Initializes the board with empty spaces.
    private static void initializeBoard() {
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                board[i][j] = ' ';
            }
        }
        currentPlayer = 'X';
    }

    //Displays the current state of the board.
    private static void printBoard() {
        System.out.println("\nCurrent board:");
        System.out.println("  0   1   2");
        for (int i = 0; i < 3; i++) {
            System.out.print(i + " ");
            for (int j = 0; j < 3; j++) {
                System.out.print(board[i][j]);
                if (j < 2) System.out.print(" | ");
            }
            System.out.println();
            if (i < 2) System.out.println(" ---+---+---");
        }
        System.out.println();
    }

    //   Runs the main game loop until there is a win or a draw.
    private static void playGame() {
        boolean gameEnded = false;
        printBoard();

        while (!gameEnded) {
            System.out.println("Player " + currentPlayer + ", enter your move (row and column): ");

            int row, col;

            // Validate input
            while (true) {
                if (scanner.hasNextInt()) {
                    row = scanner.nextInt();
                } else {
                    System.out.println("Invalid input. Please enter numbers for row and column.");
                    scanner.next(); // discard invalid input
                    continue;
                }

                if (scanner.hasNextInt()) {
                    col = scanner.nextInt();
                } else {
                    System.out.println("Invalid input. Please enter numbers for row and column.");
                    scanner.next(); // discard invalid input
                    continue;
                }

                if (isValidMove(row, col)) {
                    break;
                } else {
                    System.out.println("Invalid move. Try again (0, 1, or 2 for both row and column).");
                }
            }

            // Place move
            board[row][col] = currentPlayer;
            printBoard();

            // Check for win or draw
            if (checkWinner()) {
                System.out.println("Player " + currentPlayer + " wins! 🎉");
                gameEnded = true;
            } else if (isBoardFull()) {
                System.out.println("It's a draw! 🤝");
                gameEnded = true;
            } else {
                // Switch player
                currentPlayer = (currentPlayer == 'X') ? 'O' : 'X';
            }
        }
    }

    //  Checks whether the provided move is valid.
    private static boolean isValidMove(int row, int col) {
        if (row < 0 || row > 2 || col < 0 || col > 2) {
            return false;
        }
        return board[row][col] == ' ';
    }

    //   Checks if the board is full (used to detect draws).
    private static boolean isBoardFull() {
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                if (board[i][j] == ' ') {
                    return false;
                }
            }
        }
        return true;
    }

    //   Checks all winning conditions (rows, columns, diagonals).
    private static boolean checkWinner() {
        // Check rows and columns
        for (int i = 0; i < 3; i++) {
            if ((board[i][0] == currentPlayer && board[i][1] == currentPlayer && board[i][2] == currentPlayer) ||
                (board[0][i] == currentPlayer && board[1][i] == currentPlayer && board[2][i] == currentPlayer)) {
                return true;
            }
        }

        // Check diagonals
        if ((board[0][0] == currentPlayer && board[1][1] == currentPlayer && board[2][2] == currentPlayer) ||
            (board[0][2] == currentPlayer && board[1][1] == currentPlayer && board[2][0] == currentPlayer)) {
            return true;
        }

        return false;
    }

    //   Asks players if they want to play again.
    private static boolean askToPlayAgain() {
        System.out.print("Would you like to play again? (y/n): ");
        String response = scanner.next().trim().toLowerCase();
        return response.equals("y") || response.equals("yes");
    }
}
