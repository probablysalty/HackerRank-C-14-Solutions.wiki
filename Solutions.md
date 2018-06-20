## Diagonal Difference
`#include <bits/stdc++.h>
#include <stdlib.h> 

using namespace std;

// Complete the diagonalDifference function below.
int diagonalDifference(vector<vector<int>> arr)
{
    int suml = 0;
    int sumc = 0;
    int n = arr.size();
    int sum = 0;
    int m = 3;
     for (int i = 0; i < n; i++) {
     

        for (int j = 0; j < n; j++) {
            if (i==j) {
                sumc = sumc + arr[i][j];
            }
            else if (j=m){
                suml = suml + arr[i][j];
                m = m - 1;
            }
     
            
        }
    

     }
    sum = abs(suml - sumc);
    return sum;
}

int main()
{
    ofstream fout(getenv("OUTPUT_PATH"));

    int n;
    cin >> n;
    cin.ignore(numeric_limits<streamsize>::max(), '\n');

    vector<vector<int>> arr(n);
    for (int i = 0; i < n; i++) {
        arr[i].resize(n);

        for (int j = 0; j < n; j++) {
            cin >> arr[i][j];
        }

        cin.ignore(numeric_limits<streamsize>::max(), '\n');
    }

    int result = diagonalDifference(arr);

    fout << result << "\n";

    fout.close();

    return 0;
}
`
