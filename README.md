#include <iostream>
#include <iomanip>
using namespace std;

int main() {
    int numCourses;
    cout << "Enter the number of courses: ";
    cin >> numCourses;

    double totalCredits = 0, totalGradePoints = 0;

    for (int i = 1; i <= numCourses; i++) {
        double grade;
        int credits;

        cout << "\nCourse " << i << " grade (on 4.0 scale): ";
        cin >> grade;
        cout << "Course " << i << " credit hours: ";
        cin >> credits;

        totalCredits += credits;
        totalGradePoints += grade * credits;

        cout << "Course " << i << ": Grade = " << grade 
             << ", Credits = " << credits << endl;
    }

    double cgpa = (totalCredits != 0) ? (totalGradePoints / totalCredits) : 0;

    cout << "\n=====================================\n";
    cout << "Total Credits: " << totalCredits << endl;
    cout << "Total Grade Points: " << fixed << setprecision(2) << totalGradePoints << endl;
    cout << "Final CGPA: " << fixed << setprecision(2) << cgpa << endl;
    cout << "=====================================\n";

    return 0;
}
