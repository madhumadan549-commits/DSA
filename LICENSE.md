
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Book {
    int id;
    char title[30], author[30];
    float price;
    char status[15];
};

struct Book b[100];
int n = 0;

void create() {
    int i;
    printf("Enter number of books: ");
    scanf("%d", &n);

    for(i = 0; i < n; i++) {
        printf("Enter ID, Title, Author, Price:\n");
        scanf("%d", &b[i].id);
        scanf(" %[^\n]", b[i].title);
        scanf(" %[^\n]", b[i].author);
        scanf("%f", &b[i].price);
        strcpy(b[i].status, "Available");
    }
}

void display() {
    int i;
    for(i = 0; i < n; i++) {
        printf("\n%d %s %s %.2f %s",
        b[i].id, b[i].title, b[i].author,
        b[i].price, b[i].status);
    }
}

void search() {
    int id, i;
    printf("Enter Book ID: ");
    scanf("%d", &id);

    for(i = 0; i < n; i++) {
        if(b[i].id == id) {
            printf("Book Found: %s", b[i].title);
            return;
        }
    }
    printf("Book Not Found");
}

void issueBook() {
    int id, i;
    printf("Enter Book ID: ");
    scanf("%d", &id);

    for(i = 0; i < n; i++) {
        if(b[i].id == id) {
            if(strcmp(b[i].status, "Available") == 0) {
                strcpy(b[i].status, "Issued");
                printf("Book Issued");
            } else {
                printf("Already Issued");
            }
            return;
        }
    }
    printf("Book Not Found");
}

void returnBook() {
    int id, i;
    printf("Enter Book ID: ");
    scanf("%d", &id);

    for(i = 0; i < n; i++) {
        if(b[i].id == id) {
            strcpy(b[i].status, "Available");
            printf("Book Returned");
            return;
        }
    }
    printf("Book Not Found");
}

int main() {
    int ch;

    do {
        printf("\n1.Create\n2.Display\n3.Search");
        printf("\n4.Issue\n5.Return\n6.Exit");
        printf("\nEnter choice: ");
        scanf("%d", &ch);

        switch(ch) {
            case 1: create(); break;
            case 2: display(); break;
            case 3: search(); break;
            case 4: issueBook(); break;
            case 5: returnBook(); break;
            case 6: printf("Exit"); break;
            default: printf("Invalid Choice");
        }
    } while(ch != 6);

    return 0;
}
