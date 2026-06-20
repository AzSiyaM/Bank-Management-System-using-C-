# Bank-Management-System-using-C++

#include <iostream>
#include <string>
using namespace std;

class Account {
public:
    int accNo;
    string name;
    double balance;
};

Account accounts[100];
int totalAccounts = 0;

void createAccount() {
    cout << "\nEnter Account Number: ";
    cin >> accounts[totalAccounts].accNo;
    cin.ignore();

    cout << "Enter Account Holder Name: ";
    getline(cin, accounts[totalAccounts].name);

    cout << "Enter Initial Balance: ";
    cin >> accounts[totalAccounts].balance;

    totalAccounts++;

    cout << "Account Created Successfully!\n";
}

void deposit() {
    int accNo;
    double amount;

    cout << "\nEnter Account Number: ";
    cin >> accNo;

    for(int i = 0; i < totalAccounts; i++) {
        if(accounts[i].accNo == accNo) {
            cout << "Enter Amount: ";
            cin >> amount;

            accounts[i].balance += amount;

            cout << "Deposit Successful!\n";
            cout << "New Balance: " << accounts[i].balance << endl;
            return;
        }
    }

    cout << "Account Not Found!\n";
}

void withdraw() {
    int accNo;
    double amount;

    cout << "\nEnter Account Number: ";
    cin >> accNo;

    for(int i = 0; i < totalAccounts; i++) {
        if(accounts[i].accNo == accNo) {

            cout << "Enter Amount: ";
            cin >> amount;

            if(amount > accounts[i].balance) {
                cout << "Insufficient Balance!\n";
            } else {
                accounts[i].balance -= amount;
                cout << "Withdrawal Successful!\n";
                cout << "Remaining Balance: "
                     << accounts[i].balance << endl;
            }

            return;
        }
    }

    cout << "Account Not Found!\n";
}

void checkBalance() {
    int accNo;

    cout << "\nEnter Account Number: ";
    cin >> accNo;

    for(int i = 0; i < totalAccounts; i++) {
        if(accounts[i].accNo == accNo) {
            cout << "Balance: "
                 << accounts[i].balance << endl;
            return;
        }
    }

    cout << "Account Not Found!\n";
}

void viewDetails() {
    int accNo;

    cout << "\nEnter Account Number: ";
    cin >> accNo;

    for(int i = 0; i < totalAccounts; i++) {
        if(accounts[i].accNo == accNo) {

            cout << "\nAccount Number: "
                 << accounts[i].accNo << endl;

            cout << "Name: "
                 << accounts[i].name << endl;

            cout << "Balance: "
                 << accounts[i].balance << endl;

            return;
        }
    }

    cout << "Account Not Found!\n";
}

int main() {

    int choice;

    do {

        cout << "\n===== Bank Management System =====";
        cout << "\n1. Create Account";
        cout << "\n2. Deposit";
        cout << "\n3. Withdraw";
        cout << "\n4. Check Balance";
        cout << "\n5. View Details";
        cout << "\n6. Exit";

        cout << "\nEnter Choice: ";
        cin >> choice;

        switch(choice) {

            case 1:
                createAccount();
                break;

            case 2:
                deposit();
                break;

            case 3:
                withdraw();
                break;

            case 4:
                checkBalance();
                break;

            case 5:
                viewDetails();
                break;

            case 6:
                cout << "Thank You!\n";
                break;

            default:
                cout << "Invalid Choice!\n";
        }

    } while(choice != 6);

    return 0;
}
