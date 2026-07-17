# Stock Portfolio Tracker 📈

A simple console-based **Stock Portfolio Tracker** built using **Python**. This application allows users to enter stock symbols and quantities, calculates the total investment value based on predefined stock prices, and saves the portfolio summary to a text file.

## Features

* Hardcoded stock price dictionary
* User-friendly console interface
* Accepts multiple stock entries
* Calculates investment value for each stock
* Displays total portfolio investment
* Saves the portfolio summary to a `.txt` file
* Handles invalid stock symbols and incorrect input

## Technologies Used

* Python 3
* VS Code
* Git & GitHub

## Project Structure

```
Stock-Portfolio-Tracker/
│── stock_portfolio_tracker.py
│── portfolio_summary.txt
└── README.md
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/usmanshaik786/Stock-Portfolio-Tracker.git
```

2. Navigate to the project folder:

```bash
cd Stock-Portfolio-Tracker
```

3. Run the program:

```bash
python stock_portfolio_tracker.py
```

If your system uses Python 3, run:

```bash
python3 stock_portfolio_tracker.py
```

## Available Stocks

| Stock Symbol | Price (USD) |
| ------------ | ----------: |
| AAPL         |        $180 |
| TSLA         |        $250 |
| GOOGL        |        $140 |
| MSFT         |        $330 |
| AMZN         |        $135 |

## How It Works

1. The program displays the available stocks and their prices.
2. The user enters a stock symbol.
3. The user enters the quantity of shares.
4. The program calculates the investment value for each stock.
5. The user can continue adding stocks until entering `done`.
6. The program displays a portfolio summary and the total investment value.
7. The portfolio summary is saved to `portfolio_summary.txt`.

## Example Output

```
=============================================
      STOCK PORTFOLIO TRACKER
=============================================

Available Stocks:
AAPL : $180
TSLA : $250

Enter Stock Symbol (or 'done' to finish): AAPL
Enter Quantity: 5

Enter Stock Symbol (or 'done' to finish): TSLA
Enter Quantity: 2

=============================================
         PORTFOLIO SUMMARY
=============================================

AAPL
Price      : $180
Quantity   : 5
Investment : $900

TSLA
Price      : $250
Quantity   : 2
Investment : $500

---------------------------------------------
Total Investment Value : $1400
---------------------------------------------
```

## Future Improvements

* Read live stock prices from an API
* Store portfolio in a CSV file or database
* Portfolio editing and deletion
* Profit/Loss calculation
* Graphical User Interface (GUI)
* Portfolio performance charts
* Real-time market updates

## Learning Objectives

This project demonstrates the use of:

* Dictionaries
* Loops
* Conditional statements
* User input/output
* Basic arithmetic operations
* File handling
* Exception handling

## Author

**Usman Shaik**

GitHub: https://github.com/usmanshaik786

## License

This project is open source and intended for learning and educational purposes.
