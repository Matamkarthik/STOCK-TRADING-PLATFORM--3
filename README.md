import java.util.*;

class Stock {
    String symbol;
    double price;

    Stock(String symbol, double price) {
        this.symbol = symbol;
        this.price = price;
    }

    void updatePrice(double newPrice) {
        this.price = newPrice;
    }
}

class Transaction {
    String symbol;
    int quantity;
    double price;
    String type;  // "BUY" or "SELL"

    Transaction(String symbol, int quantity, double price, String type) {
        this.symbol = symbol;
        this.quantity = quantity;
        this.price = price;
        this.type = type;
    }
}

class User {
    String name;
    double balance;
    Map<String, Integer> portfolio = new HashMap<>();
    List<Transaction> history = new ArrayList<>();

    User(String name, double balance) {
        this.name = name;
        this.balance = balance;
    }

    void buyStock(Stock stock, int qty) {
        double cost = stock.price * qty;
        if (balance >= cost) {
            balance -= cost;
            portfolio.put(stock.symbol, portfolio.getOrDefault(stock.symbol, 0) + qty);
            history.add(new Transaction(stock.symbol, qty, stock.price, "BUY"));
            System.out.println("Bought " + qty + " shares of " + stock.symbol);
        } else {
            System.out.println("Insufficient balance.");
        }
    }

    void sellStock(Stock stock, int qty) {
        int owned = portfolio.getOrDefault(stock.symbol, 0);
        if (owned >= qty) {
            balance += stock.price * qty;
            portfolio.put(stock.symbol, owned - qty);
            history.add(new Transaction(stock.symbol, qty, stock.price, "SELL"));
            System.out.println("Sold " + qty + " shares of " + stock.symbol);
        } else {
            System.out.println("Not enough shares to sell.");
        }
    }

    double getPortfolioValue(Map<String, Stock> market) {
        double value = balance;
        for (String symbol : portfolio.keySet()) {
            Stock stock = market.get(symbol);
            if (stock != null) {
                value += portfolio.get(symbol) * stock.price;
            }
        }
        return value;
    }
}

public class StockTradingPlatform {
    static Map<String, Stock> market = new HashMap<>();
    static User user;

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        // Initialize market stocks
        market.put("AAPL", new Stock("AAPL", 150));
        market.put("GOOGL", new Stock("GOOGL", 2800));
        market.put("TSLA", new Stock("TSLA", 750));

        // Create user
        user = new User("Alice", 10000);

        while (true) {
            System.out.println("
1. View Market
2. Buy Stock
3. Sell Stock
4. Portfolio Performance
5. Transaction History
6. Simulate Price Update
7. Exit");
            int choice = sc.nextInt();

            switch (choice) {
                case 1:
                    viewMarket();
                    break;
                case 2:
                    buyStock(sc);
                    break;
                case 3:
                    sellStock(sc);
                    break;
                case 4:
                    System.out.printf("Portfolio value: %.2f
", user.getPortfolioValue(market));
                    break;
                case 5:
                    viewHistory();
                    break;
                case 6:
                    simulatePriceUpdate();
                    break;
                case 7:
                    System.exit(0);
            }
        }
    }

    static void viewMarket() {
        for (Stock stock : market.values()) {
            System.out.println(stock.symbol + ": $" + stock.price);
        }
    }

    static void buyStock(Scanner sc) {
        System.out.print("Enter stock symbol: ");
        String symbol = sc.next();
        System.out.print("Enter quantity: ");
        int qty = sc.nextInt();
        Stock stock = market.get(symbol);
        if (stock != null)
            user.buyStock(stock, qty);
        else
            System.out.println("Stock not found.");
    }

    static void sellStock(Scanner sc) {
        System.out.print("Enter stock symbol: ");
        String symbol = sc.next();
        System.out.print("Enter quantity: ");
        int qty = sc.nextInt();
        Stock stock = market.get(symbol);
        if (stock != null)
            user.sellStock(stock, qty);
        else
            System.out.println("Stock not found.");
    }

    static void viewHistory() {
        for (Transaction t : user.history) {
            System.out.println(t.type + ": " + t.symbol + " x" + t.quantity + " @ $" + t.price);
        }
    }

    static void simulatePriceUpdate() {
        Random rand = new Random();
        for (Stock stock : market.values()) {
            double change = (rand.nextDouble() - 0.5) * 20; // price changes randomly
            stock.updatePrice(stock.price + change);
        }
        System.out.println("Stock prices updated.");
    }
}
