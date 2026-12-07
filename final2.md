```#include "raylib.h"
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define BOARD_COLS 10
#define BOARD_ROWS 20
#define CELL_SIZE 30
#define BOARD_OFFSET_X 220
#define BOARD_OFFSET_Y 50
#define SCREEN_WIDTH 760
#define SCREEN_HEIGHT 700

typedef enum {
    PIECE_NONE = 0,
    PIECE_I,
    PIECE_O,
    PIECE_T,
    PIECE_S,
    PIECE_Z,
    PIECE_J,
    PIECE_L
} PieceType;

typedef struct {
    PieceType type;
    int rot; // 0..3
    int row;
    int col;
} ActivePiece;

// 4 rotation states for each of the 7 tetrominoes in a 4x4 grid
static const int SHAPES[8][4][4][4] = {
    // 0: NONE
    {{{0}}},

    // 1: I (Cyan)
    {
        {
            {0,0,0,0},
            {1,1,1,1},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,0,1,0},
            {0,0,1,0},
            {0,0,1,0},
            {0,0,1,0}
        },
        {
            {0,0,0,0},
            {0,0,0,0},
            {1,1,1,1},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {0,1,0,0},
            {0,1,0,0},
            {0,1,0,0}
        }
    },

    // 2: O (Yellow)
    {
        {
            {0,1,1,0},
            {0,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,1,0},
            {0,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,1,0},
            {0,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,1,0},
            {0,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        }
    },

    // 3: T (Purple)
    {
        {
            {0,1,0,0},
            {1,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {0,1,1,0},
            {0,1,0,0},
            {0,0,0,0}
        },
        {
            {0,0,0,0},
            {1,1,1,0},
            {0,1,0,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {1,1,0,0},
            {0,1,0,0},
            {0,0,0,0}
        }
    },

    // 4: S (Green)
    {
        {
            {0,1,1,0},
            {1,1,0,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {0,1,1,0},
            {0,0,1,0},
            {0,0,0,0}
        },
        {
            {0,0,0,0},
            {0,1,1,0},
            {1,1,0,0},
            {0,0,0,0}
        },
        {
            {1,0,0,0},
            {1,1,0,0},
            {0,1,0,0},
            {0,0,0,0}
        }
    },

    // 5: Z (Red)
    {
        {
            {1,1,0,0},
            {0,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,0,1,0},
            {0,1,1,0},
            {0,1,0,0},
            {0,0,0,0}
        },
        {
            {0,0,0,0},
            {1,1,0,0},
            {0,1,1,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {1,1,0,0},
            {1,0,0,0},
            {0,0,0,0}
        }
    },

    // 6: J (Blue)
    {
        {
            {1,0,0,0},
            {1,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,1,0},
            {0,1,0,0},
            {0,1,0,0},
            {0,0,0,0}
        },
        {
            {0,0,0,0},
            {1,1,1,0},
            {0,0,1,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {0,1,0,0},
            {1,1,0,0},
            {0,0,0,0}
        }
    },

    // 7: L (Orange)
    {
        {
            {0,0,1,0},
            {1,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {0,1,0,0},
            {0,1,1,0},
            {0,0,0,0}
        },
        {
            {0,0,0,0},
            {1,1,1,0},
            {1,0,0,0},
            {0,0,0,0}
        },
        {
            {1,1,0,0},
            {0,1,0,0},
            {0,1,0,0},
            {0,0,0,0}
        }
    }
};

static Color GetPieceColor(PieceType type) {
    switch (type) {
    case PIECE_I: return SKYBLUE;
    case PIECE_O: return GOLD;
    case PIECE_T: return PURPLE;
    case PIECE_S: return LIME;
    case PIECE_Z: return RED;
    case PIECE_J: return BLUE;
    case PIECE_L: return ORANGE;
    default:      return (Color) { 32, 34, 46, 255 };
    }
}

static PieceType RandomPieceType(void) {
    return (PieceType)(1 + (rand() % 7));
}

static bool IsValidPosition(int board[BOARD_ROWS][BOARD_COLS], PieceType type, int rot, int row, int col) {
    for (int r = 0; r < 4; r++) {
        for (int c = 0; c < 4; c++) {
            if (SHAPES[type][rot][r][c]) {
                int br = row + r;
                int bc = col + c;
                if (bc < 0 || bc >= BOARD_COLS || br >= BOARD_ROWS) {
                    return false;
                }
                if (br >= 0 && board[br][bc] != PIECE_NONE) {
                    return false;
                }
            }
        }
    }
    return true;
}

static void LockPiece(int board[BOARD_ROWS][BOARD_COLS], const ActivePiece* p) {
    for (int r = 0; r < 4; r++) {
        for (int c = 0; c < 4; c++) {
            if (SHAPES[p->type][p->rot][r][c]) {
                int br = p->row + r;
                int bc = p->col + c;
                if (br >= 0 && br < BOARD_ROWS && bc >= 0 && bc < BOARD_COLS) {
                    board[br][bc] = (int)p->type;
                }
            }
        }
    }
}

static int ClearLines(int board[BOARD_ROWS][BOARD_COLS]) {
    int linesCleared = 0;
    int writeRow = BOARD_ROWS - 1;

    for (int readRow = BOARD_ROWS - 1; readRow >= 0; readRow--) {
        bool full = true;
        for (int c = 0; c < BOARD_COLS; c++) {
            if (board[readRow][c] == PIECE_NONE) {
                full = false;
                break;
            }
        }
        if (full) {
            linesCleared++;
        }
        else {
            if (writeRow != readRow) {
                for (int c = 0; c < BOARD_COLS; c++) {
                    board[writeRow][c] = board[readRow][c];
                }
            }
            writeRow--;
        }
    }

    for (int r = writeRow; r >= 0; r--) {
        for (int c = 0; c < BOARD_COLS; c++) {
            board[r][c] = PIECE_NONE;
        }
    }

    return linesCleared;
}

static float GetFallInterval(int level) {
    float interval = 0.80f - (level - 1) * 0.06f;
    return (interval < 0.09f) ? 0.09f : interval;
}

static void SpawnPiece(ActivePiece* current, PieceType* nextPiece) {
    current->type = *nextPiece;
    current->rot = 0;
    current->row = -1;
    current->col = (BOARD_COLS / 2) - 2;
    *nextPiece = RandomPieceType();
}

static void DrawCell(int x, int y, int size, Color color) {
    DrawRectangle(x, y, size, size, color);
    DrawRectangleLines(x, y, size, size, (Color) { 20, 22, 30, 220 });
    Rectangle highlight = { (float)x + 2, (float)y + 2, (float)size - 4, 4.0f };
    DrawRectangleRec(highlight, (Color) { 255, 255, 255, 65 });
}

static void DrawMiniPiece(PieceType type, int centerX, int centerY, int cellSize) {
    if (type == PIECE_NONE) return;
    Color color = GetPieceColor(type);

    int minR = 4, maxR = -1, minC = 4, maxC = -1;
    for (int r = 0; r < 4; r++) {
        for (int c = 0; c < 4; c++) {
            if (SHAPES[type][0][r][c]) {
                if (r < minR) minR = r;
                if (r > maxR) maxR = r;
                if (c < minC) minC = c;
                if (c > maxC) maxC = c;
            }
        }
    }

    int w = (maxC - minC + 1) * cellSize;
    int h = (maxR - minR + 1) * cellSize;
    int startX = centerX - w / 2;
    int startY = centerY - h / 2;

    for (int r = minR; r <= maxR; r++) {
        for (int c = minC; c <= maxC; c++) {
            if (SHAPES[type][0][r][c]) {
                int px = startX + (c - minC) * cellSize;
                int py = startY + (r - minR) * cellSize;
                DrawCell(px, py, cellSize, color);
            }
        }
    }
}

static void ResetGame(
    int board[BOARD_ROWS][BOARD_COLS],
    ActivePiece* current,
    PieceType* nextPiece,
    PieceType* holdPiece,
    bool* canHold,
    int* score,
    int* lines,
    int* level,
    float* fallTimer,
    bool* gameOver,
    bool* paused
) {
    for (int r = 0; r < BOARD_ROWS; r++) {
        for (int c = 0; c < BOARD_COLS; c++) {
            board[r][c] = PIECE_NONE;
        }
    }
    *nextPiece = RandomPieceType();
    *holdPiece = PIECE_NONE;
    *canHold = true;
    *score = 0;
    *lines = 0;
    *level = 1;
    *fallTimer = 0.0f;
    *gameOver = false;
    *paused = false;

    SpawnPiece(current, nextPiece);
    if (!IsValidPosition(board, current->type, current->rot, current->row, current->col)) {
        *gameOver = true;
    }
}

int main(void) {
    srand((unsigned int)time(NULL));
    InitWindow(SCREEN_WIDTH, SCREEN_HEIGHT, "Tetris - Raylib");
    SetTargetFPS(60);

    int board[BOARD_ROWS][BOARD_COLS];
    ActivePiece current;
    PieceType nextPiece;
    PieceType holdPiece;
    bool canHold;
    int score;
    int lines;
    int level;
    float fallTimer;
    bool gameOver;
    bool paused;

    ResetGame(board, &current, &nextPiece, &holdPiece, &canHold, &score, &lines, &level, &fallTimer, &gameOver, &paused);

    while (!WindowShouldClose()) {
        float dt = GetFrameTime();
        if (dt > 0.05f) dt = 0.05f;

        if (IsKeyPressed(KEY_R)) {
            ResetGame(board, &current, &nextPiece, &holdPiece, &canHold, &score, &lines, &level, &fallTimer, &gameOver, &paused);
        }

        if (!gameOver && IsKeyPressed(KEY_P)) {
            paused = !paused;
        }

        if (!gameOver && !paused) {
            // Move left / right
            if (IsKeyPressed(KEY_LEFT) || IsKeyPressed(KEY_A)) {
                if (IsValidPosition(board, current.type, current.rot, current.row, current.col - 1)) {
                    current.col--;
                }
            }
            if (IsKeyPressed(KEY_RIGHT) || IsKeyPressed(KEY_D)) {
                if (IsValidPosition(board, current.type, current.rot, current.row, current.col + 1)) {
                    current.col++;
                }
            }

            // Rotate clockwise with simple horizontal kicks
            if (IsKeyPressed(KEY_UP) || IsKeyPressed(KEY_W) || IsKeyPressed(KEY_X)) {
                int nextRot = (current.rot + 1) % 4;
                int kicks[5] = { 0, -1, 1, -2, 2 };
                for (int i = 0; i < 5; i++) {
                    int testCol = current.col + kicks[i];
                    if (IsValidPosition(board, current.type, nextRot, current.row, testCol)) {
                        current.rot = nextRot;
                        current.col = testCol;
                        break;
                    }
                }
            }

            // Hold piece
            if ((IsKeyPressed(KEY_C) || IsKeyPressed(KEY_LEFT_SHIFT) || IsKeyPressed(KEY_RIGHT_SHIFT)) && canHold) {
                PieceType temp = current.type;
                if (holdPiece == PIECE_NONE) {
                    holdPiece = temp;
                    SpawnPiece(&current, &nextPiece);
                }
                else {
                    current.type = holdPiece;
                    current.rot = 0;
                    current.row = -1;
                    current.col = (BOARD_COLS / 2) - 2;
                    holdPiece = temp;
                }
                canHold = false;
                if (!IsValidPosition(board, current.type, current.rot, current.row, current.col)) {
                    gameOver = true;
                }
            }

            // Hard drop
            if (IsKeyPressed(KEY_SPACE)) {
                int dropDist = 0;
                while (IsValidPosition(board, current.type, current.rot, current.row + 1, current.col)) {
                    current.row++;
                    dropDist++;
                }
                score += dropDist * 2;
                LockPiece(board, &current);

                int cleared = ClearLines(board);
                if (cleared > 0) {
                    static const int linePoints[5] = { 0, 100, 300, 500, 800 };
                    score += linePoints[cleared] * level;
                    lines += cleared;
                    level = 1 + (lines / 10);
                }

                canHold = true;
                fallTimer = 0.0f;
                SpawnPiece(&current, &nextPiece);
                if (!IsValidPosition(board, current.type, current.rot, current.row, current.col)) {
                    gameOver = true;
                }
            }

            // Soft drop & gravity
            bool softDrop = IsKeyDown(KEY_DOWN) || IsKeyDown(KEY_S);
            float interval = softDrop ? 0.05f : GetFallInterval(level);
            fallTimer += dt;

            if (fallTimer >= interval) {
                fallTimer = 0.0f;
                if (IsValidPosition(board, current.type, current.rot, current.row + 1, current.col)) {
                    current.row++;
                    if (softDrop) score += 1;
                }
                else {
                    LockPiece(board, &current);
                    int cleared = ClearLines(board);
                    if (cleared > 0) {
                        static const int linePoints[5] = { 0, 100, 300, 500, 800 };
                        score += linePoints[cleared] * level;
                        lines += cleared;
                        level = 1 + (lines / 10);
                    }
                    canHold = true;
                    SpawnPiece(&current, &nextPiece);
                    if (!IsValidPosition(board, current.type, current.rot, current.row, current.col)) {
                        gameOver = true;
                    }
                }
            }
        }

        // Compute ghost piece row
        int ghostRow = current.row;
        if (!gameOver) {
            while (IsValidPosition(board, current.type, current.rot, ghostRow + 1, current.col)) {
                ghostRow++;
            }
        }

        // Draw
        BeginDrawing();
        ClearBackground((Color) { 16, 18, 26, 255 });

        int boardWidth = BOARD_COLS * CELL_SIZE;
        int boardHeight = BOARD_ROWS * CELL_SIZE;

        // Board background & grid
        DrawRectangle(BOARD_OFFSET_X, BOARD_OFFSET_Y, boardWidth, boardHeight, (Color) { 24, 26, 36, 255 });
        for (int r = 0; r < BOARD_ROWS; r++) {
            for (int c = 0; c < BOARD_COLS; c++) {
                int x = BOARD_OFFSET_X + c * CELL_SIZE;
                int y = BOARD_OFFSET_Y + r * CELL_SIZE;
                if (board[r][c] != PIECE_NONE) {
                    DrawCell(x, y, CELL_SIZE, GetPieceColor((PieceType)board[r][c]));
                }
                else {
                    DrawRectangleLines(x, y, CELL_SIZE, CELL_SIZE, (Color) { 32, 35, 48, 255 });
                }
            }
        }

        // Ghost piece
        if (!gameOver && ghostRow > current.row) {
            Color ghostColor = GetPieceColor(current.type);
            ghostColor.a = 55;
            for (int r = 0; r < 4; r++) {
                for (int c = 0; c < 4; c++) {
                    if (SHAPES[current.type][current.rot][r][c]) {
                        int br = ghostRow + r;
                        int bc = current.col + c;
                        if (br >= 0 && br < BOARD_ROWS && bc >= 0 && bc < BOARD_COLS) {
                            int x = BOARD_OFFSET_X + bc * CELL_SIZE;
                            int y = BOARD_OFFSET_Y + br * CELL_SIZE;
                            DrawRectangle(x + 2, y + 2, CELL_SIZE - 4, CELL_SIZE - 4, ghostColor);
                        }
                    }
                }
            }
        }

        // Active piece
        if (!gameOver) {
            Color activeColor = GetPieceColor(current.type);
            for (int r = 0; r < 4; r++) {
                for (int c = 0; c < 4; c++) {
                    if (SHAPES[current.type][current.rot][r][c]) {
                        int br = current.row + r;
                        int bc = current.col + c;
                        if (br >= 0 && br < BOARD_ROWS && bc >= 0 && bc < BOARD_COLS) {
                            int x = BOARD_OFFSET_X + bc * CELL_SIZE;
                            int y = BOARD_OFFSET_Y + br * CELL_SIZE;
                            DrawCell(x, y, CELL_SIZE, activeColor);
                        }
                    }
                }
            }
        }

        // Board border
        DrawRectangleLinesEx(
            (Rectangle) {
            (float)BOARD_OFFSET_X - 2, (float)BOARD_OFFSET_Y - 2, (float)boardWidth + 4, (float)boardHeight + 4
        },
            2.0f,
            RAYWHITE
        );

        // Left panel: Hold & Controls
        int leftX = 35;
        DrawText("HOLD [C]", leftX, BOARD_OFFSET_Y, 20, LIGHTGRAY);
        DrawRectangle(leftX, BOARD_OFFSET_Y + 30, 150, 110, (Color) { 24, 26, 36, 255 });
        DrawRectangleLines(leftX, BOARD_OFFSET_Y + 30, 150, 110, DARKGRAY);
        DrawMiniPiece(holdPiece, leftX + 75, BOARD_OFFSET_Y + 85, 24);

        int ctrlY = BOARD_OFFSET_Y + 180;
        DrawText("CONTROLS", leftX, ctrlY, 20, LIGHTGRAY);
        DrawText("A/D or Left/Right", leftX, ctrlY + 32, 16, GRAY);
        DrawText("W/Up/X: Rotate", leftX, ctrlY + 56, 16, GRAY);
        DrawText("S/Down: Soft Drop", leftX, ctrlY + 80, 16, GRAY);
        DrawText("Space: Hard Drop", leftX, ctrlY + 104, 16, GRAY);
        DrawText("C/Shift: Hold", leftX, ctrlY + 128, 16, GRAY);
        DrawText("P: Pause", leftX, ctrlY + 152, 16, GRAY);
        DrawText("R: Restart", leftX, ctrlY + 176, 16, GRAY);

        // Right panel: Next & Stats
        int rightX = BOARD_OFFSET_X + boardWidth + 35;
        DrawText("NEXT", rightX, BOARD_OFFSET_Y, 20, LIGHTGRAY);
        DrawRectangle(rightX, BOARD_OFFSET_Y + 30, 150, 110, (Color) { 24, 26, 36, 255 });
        DrawRectangleLines(rightX, BOARD_OFFSET_Y + 30, 150, 110, DARKGRAY);
        DrawMiniPiece(nextPiece, rightX + 75, BOARD_OFFSET_Y + 85, 24);

        int statsY = BOARD_OFFSET_Y + 180;
        DrawText("SCORE", rightX, statsY, 18, GRAY);
        DrawText(TextFormat("%d", score), rightX, statsY + 24, 26, RAYWHITE);

        DrawText("LINES", rightX, statsY + 75, 18, GRAY);
        DrawText(TextFormat("%d", lines), rightX, statsY + 100, 26, RAYWHITE);

        DrawText("LEVEL", rightX, statsY + 150, 18, GRAY);
        DrawText(TextFormat("%d", level), rightX, statsY + 175, 26, GOLD);

        // Overlays
        if (paused) {
            DrawRectangle(BOARD_OFFSET_X, BOARD_OFFSET_Y, boardWidth, boardHeight, (Color) { 0, 0, 0, 160 });
            DrawText("PAUSED", BOARD_OFFSET_X + boardWidth / 2 - 62, BOARD_OFFSET_Y + boardHeight / 2 - 18, 32, RAYWHITE);
        }
        else if (gameOver) {
            DrawRectangle(BOARD_OFFSET_X, BOARD_OFFSET_Y, boardWidth, boardHeight, (Color) { 0, 0, 0, 175 });
            DrawText("GAME OVER", BOARD_OFFSET_X + boardWidth / 2 - 98, BOARD_OFFSET_Y + boardHeight / 2 - 36, 32, RED);
            DrawText("Press [R] to Restart", BOARD_OFFSET_X + boardWidth / 2 - 92, BOARD_OFFSET_Y + boardHeight / 2 + 10, 20, RAYWHITE);
        }

        EndDrawing();
    }

    CloseWindow();
    return 0;
}
```
