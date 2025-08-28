#include <iostream>
#include <string>
using namespace std;

int main() {
    const int SIZE = 50;           // Maximum number of orders
    const float PRICE = 5.25;      // Price per Magwinya

    // Arrays to store order details
    string orderID[SIZE];
    string customerName[SIZE];
    int numberOrdered[SIZE];
    float totalCost[SIZE];

    // Initialize all arrays with default values
    for (int i = 0; i < SIZE; i++) {
        orderID[i] = "0";
        customerName[i] = "";
        numberOrdered[i] = 0;
        totalCost[i] = 0.0;
    }

    // Add 10 sample orders manually
    orderID[0] = "101"; customerName[0] = "Thabo";    numberOrdered[0] = 3; totalCost[0] = numberOrdered[0] * PRICE;
    orderID[1] = "102"; customerName[1] = "Lerato";   numberOrdered[1] = 5; totalCost[1] = numberOrdered[1] * PRICE;
    orderID[2] = "103"; customerName[2] = "Nomvula";  numberOrdered[2] = 2; totalCost[2] = numberOrdered[2] * PRICE;
    orderID[3] = "104"; customerName[3] = "Sipho";    numberOrdered[3] = 4; totalCost[3] = numberOrdered[3] * PRICE;
    orderID[4] = "105"; customerName[4] = "Bongani";  numberOrdered[4] = 6; totalCost[4] = numberOrdered[4] * PRICE;
    orderID[5] = "106"; customerName[5] = "Lindiwe";  numberOrdered[5] = 1; totalCost[5] = numberOrdered[5] * PRICE;
    orderID[6] = "107"; customerName[6] = "Jabulani"; numberOrdered[6] = 3; totalCost[6] = numberOrdered[6] * PRICE;
    orderID[7] = "108"; customerName[7] = "Ayanda";   numberOrdered[7] = 2; totalCost[7] = numberOrdered[7] * PRICE;
    orderID[8] = "109"; customerName[8] = "Kgosi";    numberOrdered[8] = 6; totalCost[8] = numberOrdered[8] * PRICE;
    orderID[9] = "110"; customerName[9] = "Refilwe";  numberOrdered[9] = 4; totalCost[9] = numberOrdered[9] * PRICE;

    int choice;             // Menu choice
    int orderCount = 10;    // Current number of orders

    // Main menu loop
    do {
        // Display menu options
        cout << "\n==== Magwinya Orders Menu ====\n";
        cout << "1. Add new order\n";
        cout << "2. Show all orders\n";
        cout << "3. Find order by ID\n";
        cout << "4. Show total money made\n";
        cout << "5. Exit\n";
        cout << "Pick a number: ";
        cin >> choice;

        // Option 1: Add new order
        if (choice == 1) {
            if (orderCount >= SIZE) {
                cout << "Sorry, cannot take more than 50 orders!\n";
            } else {
                string name;
                int qty;

                // Get customer name and quantity
                cout << "Enter customer name: ";
                cin >> name;
                cout << "Enter number of Magwinyas: ";
                cin >> qty;

                // Generate new order ID by incrementing last one
                int lastID = stoi(orderID[orderCount - 1]);
                orderID[orderCount] = to_string(lastID + 1);

                // Store order details
                customerName[orderCount] = name;
                numberOrdered[orderCount] = qty;
                totalCost[orderCount] = qty * PRICE;

                orderCount++; // Increase order count

                cout << "Order added! Cost calculated as R" << qty * PRICE << endl;
            }
        } 
        // Option 2: Show all orders
        else if (choice == 2) {
            cout << "\n--- All Orders ---\n";
            for (int i = 0; i < orderCount; i++) {
                cout << orderID[i] << " | " 
                     << customerName[i] << " | " 
                     << numberOrdered[i] << " | R" 
                     << totalCost[i] << endl;
            }
        } 
        // Option 3: Find order by ID
        else if (choice == 3) {
            string searchID;
            cout << "Enter Order ID: ";
            cin >> searchID;

            bool found = false;

            // Search for matching order ID
            for (int i = 0; i < orderCount; i++) {
                if (orderID[i] == searchID) {
                    cout << "Order Found: " << customerName[i] 
                         << " ordered " << numberOrdered[i] 
                         << " costing R" << totalCost[i] << endl;
                    found = true;
                    break;
                }
            }
            if (!found) {
                cout << "Order not found!\n";
            }
        } 
        // Option 4: Show total money made
        else if (choice == 4) {
            float total = 0;

            // Sum up all total costs
            for (int i = 0; i < orderCount; i++) {
                total += totalCost[i];
            }
            cout << "Total money made: R" << total << endl;
        } 
        // Option 5: Exit program
        else if (choice == 5) {
            cout << "Goodbye!\n";
        } 
        // Invalid choice
        else {
            cout << "Wrong choice, try again!\n";
        }

    } while (choice != 5); // Repeat until user chooses to exit

    return 0;
}

