# Fuel Cost Calculator

A C# terminal simulation that calculates the cost of purchasing fuel. The user enters a balance, selects LPG, diesel or gasoline, and supplies the number of liters. The program reports the transaction cost and remaining balance or the shortfall.

## Run locally

Install the [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0). It includes the C# compiler and the `dotnet` CLI.

Open a terminal in the project folder containing `FuelCostCalculator.csproj`, then run:

```sh
dotnet run
```

If you are cloning the repository first, use:

```sh
git clone https://github.com/Eserakboga/fuel-cost-calculator.git
cd fuel-cost-calculator
dotnet run
```

Enter the fuel type in uppercase as prompted. Prices are fixed example values in the source code. Console prompts are in Turkish.

## Screenshots

### Successful purchase

![Successful fuel purchase](screenshots/successful-purchase.png)

### Insufficient balance

![Insufficient balance](screenshots/insufficient-balance.png)

## Implementation

The exercise uses a method, conditional branches, numeric conversions and console input/output.
