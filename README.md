#include <iostream>
using namespace std;

int main() {
    int n;
    cin 
>> n;
    
    int sum = 0;
    for (int i = 37; i < n; i += 37) {
        sum 
+= i;
    }
    
    cout 
<< sum << endl;
    return 0;
}# -3
