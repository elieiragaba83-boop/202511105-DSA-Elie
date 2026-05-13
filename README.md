question 1 binary search 
#include <iostream>
using namespace std;

int main() {

    string names[] = {"Alice","Brian","Claire","David","Emma"};
    int ages[] = {20,25,18,30,22};

    int n = 5;
    string key;

    int low = 0;
    int high = n - 1;
    int mid;

    bool found = false;

    cout << "Enter name to search: ";
    cin >> key;

    // Binary Search
    while(low <= high) {

        mid = (low + high) / 2;

        if(names[mid] == key) {

            cout << "Name found" << endl;
            cout << "Age is " << ages[mid];

            found = true;
            break;
        }

        else if(names[mid] < key) {
            low = mid + 1;
        }

        else {
            high = mid - 1;
        }
    }

    if(found == false) {
        cout << "Not found";
    }

    return 0;
}
