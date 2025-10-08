#include <iostream>
using namespace std;

int main() {
    int n;
    cin 
>> n;
    
    int sum = 0;
    // 找出所有小于n且能被37整除的自然数并求和
    for (int i = 37; i < n; i += 37) {
        sum 
+= i;
    }
    
    cout 
<< sum << endl;
    return 0;
}# -3
