#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define FILE_NAME "expenses.txt"
#define N 20

struct Expense
{
    char date[11];
    int category;
    float amount;
    char description[100];
};

char *categories[N] = {
    "Food", "Transport", "Education", "Shopping",
    "Rent", "Bills", "Health", "Entertainment",
    "Travel", "Groceries", "Mobile", "Internet",
    "Clothing", "Fuel", "Savings", "Insurance",
    "Gifts", "Personal Care", "Miscellaneous", "Other"
};

void addExpense()
{
    struct Expense e;
    int i;

    printf("\nExpense Categories:\n");
    for(i = 0; i < N; i++)
        printf("%d. %s\n", i+1, categories[i]);

    printf("Enter date (YYYY-MM-DD): ");
    scanf("%10s", e.date);

    printf("Enter category number: ");
    scanf("%d", &e.category);

    if(e.category < 1 || e.category > N)
    {
        printf("Invalid category!\n");
        return;
    }

    printf("Enter amount: ");
    scanf("%f", &e.amount);

    printf("Enter description: ");
    scanf(" %99[^\n]", e.description);

    FILE *fp = fopen(FILE_NAME, "a");

    if(fp == NULL)
    {
        printf("File cannot be opened!\n");
        return;
    }

    fprintf(fp, "%s|%d|%.2f|%s\n",
            e.date, e.category, e.amount, e.description);

    fclose(fp);

    printf("Expense added successfully!\n");
}

void monthlyReport()
{
    struct Expense e;
    char month[8];
    char date[11], description[100];
    int category;
    float amount, total = 0, catTotal[N] = {0};
    int found = 0;

    printf("Enter month (YYYY-MM): ");
    scanf("%7s", month);

    FILE *fp = fopen(FILE_NAME, "r");

    if(fp == NULL)
    {
        printf("No expense records found!\n");
        return;
    }

    printf("\n--- Monthly Expense Report ---\n");

    while(fscanf(fp, "%10[^|]|%d|%f|%99[^\n]\n",
          date, &category, &amount, description) == 4)
    {
        if(strncmp(date, month, 7) == 0)
        {
            printf("%s | %-15s | %.2f | %s\n",
                   date, categories[category-1],
                   amount, description);

            total += amount;
            catTotal[category-1] += amount;
            found = 1;
        }
    }

    fclose(fp);

    if(!found)
    {
        printf("No expenses for this month.\n");
        return;
    }

    printf("\nCategory-wise Total:\n");

    for(int i = 0; i < N; i++)
    {
        if(catTotal[i] > 0)
            printf("%-15s : %.2f\n",
                   categories[i], catTotal[i]);
    }

    printf("\nTotal Monthly Expense = %.2f\n", total);
}

int main()
{
    int choice;

    do
    {
        printf("\n===== EXPENSE TRACKER =====\n");
        printf("1. Add Expense\n");
        printf("2. Monthly Report\n");
        printf("3. Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        switch(choice)
        {
            case 1:
                addExpense();
                break;

            case 2:
                monthlyReport();
                break;

            case 3:
                printf("Exiting program...\n");
                break;

            default:
                printf("Invalid choice!\n");
        }

    } while(choice != 3);

    return 0;
}
