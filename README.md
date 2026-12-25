# Practice Programs in C++

Six small C++ console programs and one web calculator, written while learning to program. Each folder has its own short README.

| Folder | What it does |
|---|---|
| `Bank Account System` | Deposits, withdrawals and balance for one account |
| `Calculator Programm` | Adds, subtracts, multiplies and divides two numbers, using function pointers |
| `Clinic system Project` | Patient records, a doctor for each type of checkup, and a bill saved to a text file |
| `Electricity Bill` | A bill from the units used, with a 15% surcharge above Rs. 400 |
| `Keyword Indicator` | Counts the letters, digits, spaces and other characters in a text |
| `Multiplication Table` | Prints the table of any number |
| `Functional Web Calculator` | A calculator as a web page (HTML, CSS, JavaScript) |

The `Read Me` folder describes three more programs (complex numbers, quadratic roots, student records). Their code is not in this repository.

## Run it

```bash
g++ -std=c++11 -fpermissive -w "Bank Account System/BankAccount.cpp" -o bank
./bank
```

The same options build all six programs. For the web calculator, open `Web Calculator.html` in a browser.
