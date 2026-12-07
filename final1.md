```#include "raylib.h"
#include <math.h>
#include <stdbool.h>
#include <stdio.h>

#define SCREEN_WIDTH 800
#define SCREEN_HEIGHT 600

#define BRICK_ROWS 6
#define BRICK_COLS 10
#define BRICK_GAP 4
#define BRICK_TOP_OFFSET 70
#define BRICK_SIDE_MARGIN 40

typedef struct {
    Rectangle rect;
    Color color;
    int points;
    bool active;
} Brick;

typedef struct {
    Vector2 pos;
    Vector2 vel;
    float radius;
    bool launched;
} Ball;

typedef struct {
    Rectangle rect;
    float speed;
} Paddle;

typedef enum {
    STATE_PLAYING,
    STATE_WON,
    STATE_GAME_OVER
} GameState;

static Color GetRainbowColor(int row) {
    switch (row) {
    case 0: return RED;
    case 1: return ORANGE;
    case 2: return YELLOW;
    case 3: return GREEN;
    case 4: return BLUE;
    default: return PURPLE;
    }
}

static void InitBricks(Brick bricks[BRICK_ROWS][BRICK_COLS]) {
    float usableWidth = SCREEN_WIDTH - (BRICK_SIDE_MARGIN * 2) - (BRICK_GAP * (BRICK_COLS - 1));
    float brickWidth = usableWidth / BRICK_COLS;
    float brickHeight = 24.0f;

    for (int r = 0; r < BRICK_ROWS; r++) {
        Color rowColor = GetRainbowColor(r);
        int rowPoints = (BRICK_ROWS - r) * 10; // Top rainbow rows worth more

        for (int c = 0; c < BRICK_COLS; c++) {
            float x = BRICK_SIDE_MARGIN + c * (brickWidth + BRICK_GAP);
            float y = BRICK_TOP_OFFSET + r * (brickHeight + BRICK_GAP);

            bricks[r][c].rect = (Rectangle){ x, y, brickWidth, brickHeight };
            bricks[r][c].color = rowColor;
            bricks[r][c].points = rowPoints;
            bricks[r][c].active = true;
        }
    }
}

static void ResetBallAndPaddle(Ball* ball, Paddle* paddle) {
    paddle->rect = (Rectangle){
        (SCREEN_WIDTH - 120.0f) * 0.5f,
        SCREEN_HEIGHT - 45.0f,
        120.0f,
        16.0f
    };
    paddle->speed = 540.0f;

    ball->radius = 9.0f;
    ball->launched = false;
    ball->pos = (Vector2){
        paddle->rect.x + paddle->rect.width * 0.5f,
        paddle->rect.y - ball->radius - 2.0f
    };
    ball->vel = (Vector2){ 0.0f, 0.0f };
}

static void LaunchBall(Ball* ball) {
    float speed = 430.0f;
    float angle = -65.0f * DEG2RAD; // Slightly angled upward
    ball->vel.x = speed * cosf(angle);
    ball->vel.y = speed * sinf(angle);
    ball->launched = true;
}

static void ResetGame(Brick bricks[BRICK_ROWS][BRICK_COLS], Ball* ball, Paddle* paddle, int* score, int* lives, GameState* state) {
    InitBricks(bricks);
    ResetBallAndPaddle(ball, paddle);
    *score = 0;
    *lives = 3;
    *state = STATE_PLAYING;
}

int main(void) {
    InitWindow(SCREEN_WIDTH, SCREEN_HEIGHT, "Rainbow Block Breaker - Raylib");
    SetTargetFPS(60);

    Brick bricks[BRICK_ROWS][BRICK_COLS];
    Ball ball;
    Paddle paddle;
    int score = 0;
    int lives = 3;
    GameState state = STATE_PLAYING;

    ResetGame(bricks, &ball, &paddle, &score, &lives, &state);

    while (!WindowShouldClose()) {
        float dt = GetFrameTime();
        if (dt > 0.05f) dt = 0.05f; // Clamp delta time on window stalls

        if (IsKeyPressed(KEY_R)) {
            ResetGame(bricks, &ball, &paddle, &score, &lives, &state);
        }

        if (state == STATE_PLAYING) {
            // Paddle movement
            if (IsKeyDown(KEY_LEFT) || IsKeyDown(KEY_A)) {
                paddle.rect.x -= paddle.speed * dt;
            }
            if (IsKeyDown(KEY_RIGHT) || IsKeyDown(KEY_D)) {
                paddle.rect.x += paddle.speed * dt;
            }

            if (paddle.rect.x < 0) paddle.rect.x = 0;
            if (paddle.rect.x + paddle.rect.width > SCREEN_WIDTH) {
                paddle.rect.x = SCREEN_WIDTH - paddle.rect.width;
            }

            // Launch ball or keep centered on paddle
            if (!ball.launched) {
                ball.pos.x = paddle.rect.x + paddle.rect.width * 0.5f;
                ball.pos.y = paddle.rect.y - ball.radius - 2.0f;

                if (IsKeyPressed(KEY_SPACE) || IsKeyPressed(KEY_UP) || IsKeyPressed(KEY_W)) {
                    LaunchBall(&ball);
                }
            }
            else {
                // Move ball along X and resolve horizontal collisions
                ball.pos.x += ball.vel.x * dt;

                if (ball.pos.x - ball.radius < 0) {
                    ball.pos.x = ball.radius;
                    ball.vel.x = fabsf(ball.vel.x);
                }
                else if (ball.pos.x + ball.radius > SCREEN_WIDTH) {
                    ball.pos.x = SCREEN_WIDTH - ball.radius;
                    ball.vel.x = -fabsf(ball.vel.x);
                }

                for (int r = 0; r < BRICK_ROWS; r++) {
                    for (int c = 0; c < BRICK_COLS; c++) {
                        if (bricks[r][c].active && CheckCollisionCircleRec(ball.pos, ball.radius, bricks[r][c].rect)) {
                            bricks[r][c].active = false;
                            score += bricks[r][c].points;
                            ball.vel.x = -ball.vel.x;
                            goto checked_x;
                        }
                    }
                }
            checked_x:

                // Move ball along Y and resolve vertical collisions
                ball.pos.y += ball.vel.y * dt;

                if (ball.pos.y - ball.radius < 40) {
                    ball.pos.y = 40 + ball.radius;
                    ball.vel.y = fabsf(ball.vel.y);
                }

                for (int r = 0; r < BRICK_ROWS; r++) {
                    for (int c = 0; c < BRICK_COLS; c++) {
                        if (bricks[r][c].active && CheckCollisionCircleRec(ball.pos, ball.radius, bricks[r][c].rect)) {
                            bricks[r][c].active = false;
                            score += bricks[r][c].points;
                            ball.vel.y = -ball.vel.y;
                            goto checked_y;
                        }
                    }
                }
            checked_y:

                // Paddle collision with angle control based on hit position
                if (ball.vel.y > 0 && CheckCollisionCircleRec(ball.pos, ball.radius, paddle.rect)) {
                    float hitPos = (ball.pos.x - (paddle.rect.x + paddle.rect.width * 0.5f)) / (paddle.rect.width * 0.5f);
                    if (hitPos < -1.0f) hitPos = -1.0f;
                    if (hitPos > 1.0f) hitPos = 1.0f;

                    float maxBounceAngle = 60.0f * DEG2RAD;
                    float bounceAngle = hitPos * maxBounceAngle;
                    float currentSpeed = sqrtf(ball.vel.x * ball.vel.x + ball.vel.y * ball.vel.y);
                    currentSpeed = fminf(currentSpeed + 8.0f, 680.0f);

                    ball.vel.x = currentSpeed * sinf(bounceAngle);
                    ball.vel.y = -currentSpeed * cosf(bounceAngle);
                    ball.pos.y = paddle.rect.y - ball.radius - 0.5f;
                }

                // Ball fell past bottom edge
                if (ball.pos.y - ball.radius > SCREEN_HEIGHT) {
                    lives--;
                    if (lives <= 0) {
                        lives = 0;
                        state = STATE_GAME_OVER;
                    }
                    else {
                        ResetBallAndPaddle(&ball, &paddle);
                    }
                }

                // Check if all bricks are cleared
                bool anyLeft = false;
                for (int r = 0; r < BRICK_ROWS && !anyLeft; r++) {
                    for (int c = 0; c < BRICK_COLS; c++) {
                        if (bricks[r][c].active) {
                            anyLeft = true;
                            break;
                        }
                    }
                }
                if (!anyLeft) {
                    state = STATE_WON;
                }
            }
        }

        // Draw
        BeginDrawing();
        ClearBackground((Color) { 18, 18, 26, 255 });

        // Top HUD bar
        DrawRectangle(0, 0, SCREEN_WIDTH, 40, (Color) { 30, 30, 42, 255 });
        DrawText(TextFormat("SCORE: %04d", score), 20, 10, 20, RAYWHITE);
        DrawText(TextFormat("LIVES: %d", lives), SCREEN_WIDTH - 130, 10, 20, RAYWHITE);
        DrawText("[R] Restart", SCREEN_WIDTH / 2 - 55, 11, 18, LIGHTGRAY);

        // Rainbow bricks
        for (int r = 0; r < BRICK_ROWS; r++) {
            for (int c = 0; c < BRICK_COLS; c++) {
                if (bricks[r][c].active) {
                    DrawRectangleRec(bricks[r][c].rect, bricks[r][c].color);
                    DrawRectangleLinesEx(bricks[r][c].rect, 1.5f, (Color) { 255, 255, 255, 90 });
                }
            }
        }

        // Paddle and ball
        DrawRectangleRounded(paddle.rect, 0.35f, 8, RAYWHITE);
        DrawCircleV(ball.pos, ball.radius, GOLD);
        DrawCircleLines((int)ball.pos.x, (int)ball.pos.y, ball.radius, RAYWHITE);

        if (state == STATE_PLAYING && !ball.launched) {
            DrawText("Press SPACE / UP / W to launch", SCREEN_WIDTH / 2 - 150, SCREEN_HEIGHT / 2 + 40, 20, RAYWHITE);
        }
        else if (state == STATE_WON) {
            DrawRectangle(0, 0, SCREEN_WIDTH, SCREEN_HEIGHT, (Color) { 0, 0, 0, 150 });
            DrawText("RAINBOW CLEARED!", SCREEN_WIDTH / 2 - 155, SCREEN_HEIGHT / 2 - 40, 32, GOLD);
            DrawText(TextFormat("Final Score: %d  |  Press [R] to Play Again", score), SCREEN_WIDTH / 2 - 195, SCREEN_HEIGHT / 2 + 10, 20, RAYWHITE);
        }
        else if (state == STATE_GAME_OVER) {
            DrawRectangle(0, 0, SCREEN_WIDTH, SCREEN_HEIGHT, (Color) { 0, 0, 0, 160 });
            DrawText("GAME OVER", SCREEN_WIDTH / 2 - 105, SCREEN_HEIGHT / 2 - 40, 34, RED);
            DrawText(TextFormat("Final Score: %d  |  Press [R] to Retry", score), SCREEN_WIDTH / 2 - 175, SCREEN_HEIGHT / 2 + 10, 20, RAYWHITE);
        }

        EndDrawing();
    }

    CloseWindow();
    return 0;
}
```
