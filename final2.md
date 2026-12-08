```#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <string.h>
#include "sqlite3.h"

int main(void) {
    sqlite3* db = NULL;
    sqlite3_stmt* stmt = NULL;
    int rc = 0;

    /* 1. Open database */
    rc = sqlite3_open("scores.db", &db);
    if (rc != SQLITE_OK) {
        printf("Failed to open DB: %s\n", sqlite3_errmsg(db));
        return 1;
    }

    /* 2. Recreate table */
    sqlite3_exec(db, "DROP TABLE IF EXISTS scores;", NULL, NULL, NULL);

    const char* create_sql =
        "CREATE TABLE scores ("
        "id INTEGER PRIMARY KEY AUTOINCREMENT,"
        "name TEXT NOT NULL,"
        "c_score INTEGER NOT NULL,"
        "eng_score INTEGER NOT NULL"
        ");";

    rc = sqlite3_exec(db, create_sql, NULL, NULL, NULL);
    if (rc != SQLITE_OK) {
        printf("Failed to create table: %s\n", sqlite3_errmsg(db));
        sqlite3_close(db);
        return 1;
    }

    /* 3. Insert 4 students' C and English scores */
    const char* insert_sql =
        "INSERT INTO scores (name, c_score, eng_score) VALUES "
        "('Alice', 95, 88),"
        "('Bob', 84, 90),"
        "('Charlie', 78, 85),"
        "('Diana', 92, 96);";

    rc = sqlite3_exec(db, insert_sql, NULL, NULL, NULL);
    if (rc != SQLITE_OK) {
        printf("Failed to insert data: %s\n", sqlite3_errmsg(db));
        sqlite3_close(db);
        return 1;
    }

    /* 4. Search by name */
    char target_name[100];
    printf("Enter name to search (Alice, Bob, Charlie, Diana): ");
    if (scanf("%99s", target_name) != 1) {
        printf("Input error.\n");
        sqlite3_close(db);
        return 1;
    }

    const char* select_sql =
        "SELECT name, c_score, eng_score FROM scores WHERE name = ?;";

    rc = sqlite3_prepare_v2(db, select_sql, -1, &stmt, NULL);
    if (rc != SQLITE_OK) {
        printf("Failed to prepare query: %s\n", sqlite3_errmsg(db));
        sqlite3_close(db);
        return 1;
    }

    sqlite3_bind_text(stmt, 1, target_name, -1, SQLITE_STATIC);

    int found = 0;
    while ((rc = sqlite3_step(stmt)) == SQLITE_ROW) {
        const unsigned char* name = sqlite3_column_text(stmt, 0);
        int c_score = sqlite3_column_int(stmt, 1);
        int eng_score = sqlite3_column_int(stmt, 2);

        printf("\n[Result]\n");
        printf("Name: %s\n", name);
        printf("C Score: %d\n", c_score);
        printf("English Score: %d\n", eng_score);
        found = 1;
    }

    if (!found) {
        printf("\nNo record found for '%s'.\n", target_name);
    }

    /* 5. Clean up */
    sqlite3_finalize(stmt);
    sqlite3_close(db);
    return 0;
}
```
<img width="1890" height="1015" alt="image" src="https://github.com/user-attachments/assets/545eb5bb-e411-4703-93ff-ee3ef740aa31" />

