# Library-management-system
#include <iostream>
#include <vector>
#include <string>
#include <algorithm>

using namespace std;

class Book {
public:
    string title;
    string author;
    bool isIssued;

    Book(string t, string a) {
        title = t;
        author = a;
        isIssued = false;
    }

    void display() const {
        cout << "'" << title << "' by " << author 
             << " [" << (isIssued ? "Checked Out" : "Available") << "]" << endl;
    }
};

class Member {
public:
    string memberId;
    string name;
    vector<string> borrowedBooks;

    Member(string id, string n) {
        memberId = id;
        name = n;
    }
};

class Library {
private:
    vector<Book> books;
    vector<Member> members;

    // Helper function to convert string to lowercase for case-insensitive search
    string toLower(string str) const {
        transform(str.begin(), str.end(), str.begin(), ::tolower);
        return str;
    }

public:
    void addBook(string title, string author) {
        books.push_back(Book(title, author));
        cout << "Success: Added book successfully!\n";
    }

    void registerMember(string id, string name) {
        for (const auto& m : members) {
            if (m.memberId == id) {
                cout << "Error: Member ID already exists.\n";
                return;
            }
        }
        members.push_back(Member(id, name));
        cout << "Success: Registered member '" << name << "'\n";
    }

    void issueBook(string id, string title) {
        Member* member = nullptr;
        for (auto& m : members) {
            if (m.memberId == id) {
                member = &m;
                break;
            }
        }

        if (!member) {
            cout << "Error: Member not found.\n";
            return;
        }

        for (auto& book : books) {
            if (toLower(book.title) == toLower(title)) {
                if (book.isIssued) {
                    cout << "Error: Book is already issued.\n";
                    return;
                }
                book.isIssued = true;
                member->borrowedBooks.push_back(book.title);
                cout << "Success: '" << book.title << "' issued to " << member->name << ".\n";
                return;
            }
        }
        cout << "Error: Book not found in library.\n";
    }

    void returnBook(string id, string title) {
        Member* member = nullptr;
        for (auto& m : members) {
            if (m.memberId == id) {
                member = &m;
                break;
            }
        }

        if (!member) {
            cout << "Error: Member not found.\n";
            return;
        }

        for (auto it = member->borrowedBooks.begin(); it != member->borrowedBooks.end(); ++it) {
            if (toLower(*it) == toLower(title)) {
                // Find the book in main inventory to mark available
                for (auto& book : books) {
                    if (toLower(book.title) == toLower(title)) {
                        book.isIssued = false;
                        break;
                    }
                }
                member->borrowedBooks.erase(it);
                cout << "Success: Book returned successfully.\n";
                return;
            }
        }
        cout << "Error: This member did not borrow this book.\n";
    }

    void searchBook(string query) const {
        cout << "\n--- Search Results for '" << query << "' ---\n";
        bool found = false;
        string lowerQuery = toLower(query);

        for (const auto& book : books) {
            if (toLower(book.title).find(lowerQuery) != string::npos || 
                toLower(book.author).find(lowerQuery) != string::npos) {
                book.display();
                found = true;
            }
        }
        if (!found) {
            cout << "No books found matching criteria.\n";
        }
    }
};

int main() {
    Library library;

    // Prefill some data
    library.addBook("The Great Gatsby", "F. Scott Fitzgerald");
    library.addBook("To Kill a Mockingbird", "Harper Lee");
    library.registerMember("M001", "Alice");

    int choice;
    string title, author, id, query;

    while (true) {
        cout << "\n===== LIBRARY MANAGEMENT SYSTEM =====\n";
        cout << "1. Add a Book\n";
        cout << "2. Register a Member\n";
        cout << "3. Issue a Book\n";
        cout << "4. Return a Book\n";
        cout << "5. Search for a Book\n";
        cout << "6. Exit\n";
        cout << "Enter choice (1-6): ";
        
        if (!(cin >> choice)) {
            cout << "Invalid input. Please enter a number.\n";
            cin.clear();
            cin.ignore(10000, '\n');
            continue;
        }
        cin.ignore(); // clear newline character

        if (choice == 1) {
            cout << "Enter book title: "; getline(cin, title);
            cout << "Enter author name: "; getline(cin, author);
            library.addBook(title, author);
        } else if (choice == 2) {
            cout << "Enter member ID: "; getline(cin, id);
            cout << "Enter member name: "; getline(cin, title); // reusing variable for name
            library.registerMember(id, title);
        } else if (choice == 3) {
            cout << "Enter member ID: "; getline(cin, id);
            cout << "Enter book title to issue: "; getline(cin, title);
            library.issueBook(id, title);
        } else if (choice == 4) {
            cout << "Enter member ID: "; getline(cin, id);
            cout << "Enter book title to return: "; getline(cin, title);
            library.returnBook(id, title);
        } else if (choice == 5) {
            cout << "Search by title or author: "; getline(cin, query);
            library.searchBook(query);
        } else if (choice == 6) {
            cout << "Exiting application. Goodbye!\n";
            break;
        } else {
            cout << "Invalid option. Try again.\n";
        }
    }
    return 0;
}
