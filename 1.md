```#include "raylib.h"

int main(void) {
    const int screenWidth = 800;
    const int screenHeight = 500;

    InitWindow(screenWidth, screenHeight, "AI Pong - raylib C");
    SetTargetFPS(60);

    const int paddleWidth = 14;
    const int paddleHeight = 90;
    float playerY = screenHeight / 2.0f - paddleHeight / 2.0f;
    float aiY = screenHeight / 2.0f - paddleHeight / 2.0f;
    const float playerSpeed = 420.0f;
    const float aiSpeed = 310.0f;

    float ballX = screenWidth / 2.0f;
    float ballY = screenHeight / 2.0f;
    float ballVX = 320.0f;
    float ballVY = 220.0f;
    const float ballRadius = 9.0f;

    int playerScore = 0;
    int aiScore = 0;

    while (!WindowShouldClose()) {
        float dt = GetFrameTime();

        /* Player movement */
        if (IsKeyDown(KEY_W) || IsKeyDown(KEY_UP)) {
            playerY -= playerSpeed * dt;
        }
        if (IsKeyDown(KEY_S) || IsKeyDown(KEY_DOWN)) {
            playerY += playerSpeed * dt;
        }
        if (playerY < 0.0f) {
            playerY = 0.0f;
        }
        if (playerY > (float)(screenHeight - paddleHeight)) {
            playerY = (float)(screenHeight - paddleHeight);
        }

        /* AI paddle movement */
        float aiCenter = aiY + paddleHeight / 2.0f;
        if (aiCenter < ballY - 8.0f) {
            aiY += aiSpeed * dt;
        }
        else if (aiCenter > ballY + 8.0f) {
            aiY -= aiSpeed * dt;
        }
        if (aiY < 0.0f) {
            aiY = 0.0f;
        }
        if (aiY > (float)(screenHeight - paddleHeight)) {
            aiY = (float)(screenHeight - paddleHeight);
        }

        /* Ball movement and top/bottom wall bounce */
        ballX += ballVX * dt;
        ballY += ballVY * dt;

        if (ballY - ballRadius <= 0.0f) {
            ballY = ballRadius;
            ballVY = -ballVY;
        }
        else if (ballY + ballRadius >= (float)screenHeight) {
            ballY = (float)screenHeight - ballRadius;
            ballVY = -ballVY;
        }

        Rectangle playerPaddle = { 30.0f, playerY, (float)paddleWidth, (float)paddleHeight };
        Rectangle aiPaddle = { (float)(screenWidth - 30 - paddleWidth), aiY, (float)paddleWidth, (float)paddleHeight };
        Vector2 ballCenter = { ballX, ballY };

        /* Paddle collisions */
        if (CheckCollisionCircleRec(ballCenter, ballRadius, playerPaddle) && ballVX < 0.0f) {
            ballX = playerPaddle.x + playerPaddle.width + ballRadius;
            ballVX = -ballVX * 1.05f;
            float hitOffset = (ballY - (playerY + paddleHeight / 2.0f)) / (paddleHeight / 2.0f);
            ballVY = hitOffset * 340.0f;
        }

        if (CheckCollisionCircleRec(ballCenter, ballRadius, aiPaddle) && ballVX > 0.0f) {
            ballX = aiPaddle.x - ballRadius;
            ballVX = -ballVX * 1.05f;
            float hitOffset = (ballY - (aiY + paddleHeight / 2.0f)) / (paddleHeight / 2.0f);
            ballVY = hitOffset * 340.0f;
        }

        /* Scoring */
        if (ballX + ballRadius < 0.0f) {
            aiScore++;
            ballX = screenWidth / 2.0f;
            ballY = screenHeight / 2.0f;
            ballVX = 320.0f;
            ballVY = 220.0f;
        }
        else if (ballX - ballRadius > (float)screenWidth) {
            playerScore++;
            ballX = screenWidth / 2.0f;
            ballY = screenHeight / 2.0f;
            ballVX = -320.0f;
            ballVY = -220.0f;
        }

        /* Rendering */
        BeginDrawing();
        ClearBackground(BLACK);

        for (int y = 10; y < screenHeight; y += 24) {
            DrawRectangle(screenWidth / 2 - 2, y, 4, 12, DARKGRAY);
        }

        DrawRectangleRec(playerPaddle, SKYBLUE);
        DrawRectangleRec(aiPaddle, ORANGE);
        DrawCircleV(ballCenter, ballRadius, WHITE);

        DrawText(TextFormat("Player: %d", playerScore), 160, 20, 24, SKYBLUE);
        DrawText(TextFormat("AI: %d", aiScore), screenWidth - 260, 20, 24, ORANGE);
        DrawText("Move: W/S or Up/Down", 20, screenHeight - 28, 16, GRAY);

        EndDrawing();
    }

    CloseWindow();
    return 0;
}
```
<img width="1917" height="953" alt="image" src="https://github.com/user-attachments/assets/d28f10e3-8ae0-462f-bf01-9f228e6374a3" />

