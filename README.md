#include <iostream>
#include <fstream>
using namespace std;

// Base class
class Smoothie {
protected:
    string name;
    double pricePerIngredient;

public:
    Smoothie(string n, double price) {
        name = n;
        pricePerIngredient = price;
    }

    virtual double calculateCost(int ingredients) {
        return ingredients * pricePerIngredient;
    }

    virtual void display(int ingredients) {
        cout << "Smoothie: " << name << endl;
        cout << "Ingredients: " << ingredients << endl;
        cout << "Total Cost: ₹" << calculateCost(ingredients) << endl;
    }

    void saveToFile(int ingredients) {
        ofstream file("orders.txt", ios::app);
        file << name << " | Ingredients: " << ingredients
             << " | Cost: ₹" << calculateCost(ingredients) << endl;
        file.close();
    }
};

// Derived classes
class FruitSmoothie : public Smoothie {
public:
    FruitSmoothie() : Smoothie("Fruit Smoothie", 20) {}
};

class ProteinSmoothie : public Smoothie {
public:
    ProteinSmoothie() : Smoothie("Protein Smoothie", 25) {}
};

class GreenSmoothie : public Smoothie {
public:
    GreenSmoothie() : Smoothie("Green Smoothie", 18) {}
};

// Main function
int main() {
    cout << "Choose Smoothie:\n";
    cout << "1. Fruit Smoothie (₹20/ingredient)\n";
    cout << "2. Protein Smoothie (₹25/ingredient)\n";
    cout << "3. Green Smoothie (₹18/ingredient)\n";
    cout << "Enter choice: ";

    int choice, ingredients;
    cin >> choice;

    Smoothie *s = nullptr;

    if (choice == 1) s = new FruitSmoothie();
    else if (choice == 2) s = new ProteinSmoothie();
    else if (choice == 3) s = new GreenSmoothie();
    else {
        cout << "Invalid choice!";
        return 0;
    }

    cout << "Enter number of ingredients: ";
    cin >> ingredients;

    s->display(ingredients);
    s->saveToFile(ingredients);

    cout << "Order saved to orders.txt\n";

    delete s;
    return 0;
}
