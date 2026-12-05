# Index-html-
Pong game 

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Pong</title>
  <style>
    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: #10131a;
      color: #f4f6fb;
      font-family: system-ui, sans-serif;
    }

    main {
      width: min(92vw, 800px);
      text-align: center;
    }

    h1 { margin: 0 0 12px; }

    #scoreboard {
      display: flex;
      justify-content: center;
      gap: 48px;
      margin-bottom: 12px;
      font-size: 1.5rem;
      font-variant-numeric: tabular-nums;
    }

    canvas {
      display: block;
      width: 100%;
      aspect-ratio: 8 / 5;
      border: 2px solid #495268;
      border-radius: 8px;
      background: #080a0f;
      cursor: crosshair;
      touch-action: none;
    }

    #message {
      min-height: 1.5em;
      margin: 12px 0 0;
      color: #b7c0d4;
    }

    button {
      margin-top: 8px;
      padding: 8px 16px;
      border: 0;
      border-radius: 6px;
      background: #70e1c1;
      color: #10131a;
      font: inherit;
      font-weight: 700;
      cursor: pointer;
    }

    button:focus-visible {
      outline: 3px solid #f4f6fb;
      outline-offset: 3px;
    }
  </style>
</head>
<body>
  <main>
    <h1>Pong</h1>
    <div id="scoreboard" aria-label="Score">
      <span>You: <strong id="playerScore">0</strong></span>
      <span>Computer: <strong id="computerScore">0</strong></span>
    </div>

    <canvas id="game" width="800" height="500" aria-label="Pong game">
      Your browser does not support the canvas element.
    </canvas>

    <p id="message">Move your mouse or use ↑ / ↓ to play.</p>
    <button id="restart" type="button">Restart game</button>
  </main>

  <script>
    const canvas = document.querySelector("#game");
    const ctx = canvas.getContext("2d");
    const playerScoreEl = document.querySelector("#playerScore");
    const computerScoreEl = document.querySelector("#computerScore");
    const messageEl = document.querySelector("#message");
    const restartButton = document.querySelector("#restart");

    const WIDTH = canvas.width;
    const HEIGHT = canvas.height;
    const PADDLE_WIDTH = 12;
    const PADDLE_HEIGHT = 90;
    const BALL_RADIUS = 9;
    const WIN_SCORE = 7;
    const MAX_BALL_X_SPEED = 9;

    const player = { x: 24, y: (HEIGHT - PADDLE_HEIGHT) / 2, score: 0 };
    const computer = {
      x: WIDTH - 24 - PADDLE_WIDTH,
      y: (HEIGHT - PADDLE_HEIGHT) / 2,
      score: 0
    };
    const ball = { x: WIDTH / 2, y: HEIGHT / 2, vx: 5, vy: 2 };

    let upPressed = false;
    let downPressed = false;
    let gameOver = false;
    let lastTime = 0;

    function serve(direction) {
      ball.x = WIDTH / 2;
      ball.y = HEIGHT / 2;
      ball.vx = 5 * direction;
      ball.vy = Math.random() * 4 - 2;

      // Avoid a nearly horizontal serve.
      if (Math.abs(ball.vy) < 0.6) {
        ball.vy = ball.vy < 0 ? -0.6 : 0.6;
      }
    }

    function resetGame() {
      player.score = 0;
      computer.score = 0;
      player.y = computer.y = (HEIGHT - PADDLE_HEIGHT) / 2;
      playerScoreEl.textContent = "0";
      computerScoreEl.textContent = "0";
      gameOver = false;
      messageEl.textContent = "Move your mouse or use ↑ / ↓ to play.";
      serve(Math.random() < 0.5 ? -1 : 1);
    }

    function movePlayerTo(clientY) {
      const rect = canvas.getBoundingClientRect();
      if (!rect.height) return;

      const scaleY = HEIGHT / rect.height;
      player.y = Math.max(
        0,
        Math.min(
          HEIGHT - PADDLE_HEIGHT,
          (clientY - rect.top) * scaleY - PADDLE_HEIGHT / 2
        )
      );
    }

    canvas.addEventListener("pointermove", event => {
      movePlayerTo(event.clientY);
    });

    window.addEventListener("keydown", event => {
      if (event.key === "ArrowUp") {
        upPressed = true;
        event.preventDefault();
      } else if (event.key === "ArrowDown") {
        downPressed = true;
        event.preventDefault();
      }
    });

    window.addEventListener("keyup", event => {
      if (event.key === "ArrowUp") upPressed = false;
      if (event.key === "ArrowDown") downPressed = false;
    });

    // Prevent a paddle from continuing to move if the window loses focus.
    window.addEventListener("blur", () => {
      upPressed = false;
      downPressed = false;
    });

    restartButton.addEventListener("click", resetGame);

    function hitPaddle(paddle, movingRight, previousX, previousY) {
      const plane = movingRight
        ? paddle.x
        : paddle.x + PADDLE_WIDTH;

      const crossedPaddle = movingRight
        ? previousX + BALL_RADIUS <= plane &&
          ball.x + BALL_RADIUS >= plane
        : previousX - BALL_RADIUS >= plane &&
          ball.x - BALL_RADIUS <= plane;

      if (!crossedPaddle) return;

      // Find the ball's vertical position at the moment it crossed the paddle.
      const distanceX = ball.x - previousX;
      const fraction = distanceX === 0 ? 1 : (plane - previousX) / distanceX;
      const impactY = previousY + (ball.y - previousY) * fraction;

      const overlapsY =
        impactY + BALL_RADIUS >= paddle.y &&
        impactY - BALL_RADIUS <= paddle.y + PADDLE_HEIGHT;

      if (!overlapsY) return;

      const offset = Math.max(
        -1,
        Math.min(
          1,
          (impactY - (paddle.y + PADDLE_HEIGHT / 2)) / (PADDLE_HEIGHT / 2)
        )
      );

      ball.vx = Math.min(Math.abs(ball.vx) * 1.04, MAX_BALL_X_SPEED) *
        (movingRight ? 1 : -1);
      ball.vy = offset * 5.5;

      // Place the ball just outside the paddle to prevent repeat collisions.
      ball.x = movingRight
        ? paddle.x - BALL_RADIUS
        : paddle.x + PADDLE_WIDTH + BALL_RADIUS;
    }

    function finishPoint(nextDirection) {
      if (player.score >= WIN_SCORE || computer.score >= WIN_SCORE) {
        gameOver = true;
        messageEl.textContent = player.score >= WIN_SCORE
          ? "You win! Press Restart to play again."
          : "Computer wins! Press Restart to play again.";
      } else {
        serve(nextDirection);
      }
    }

    function update(delta) {
      if (gameOver) return;

      const step = delta / 16.67;
      const playerSpeed = 7 * step;

      if (upPressed) player.y -= playerSpeed;
      if (downPressed) player.y += playerSpeed;
      player.y = Math.max(0, Math.min(HEIGHT - PADDLE_HEIGHT, player.y));

      // The computer tracks the ball, but moves at a limited speed.
      const computerCenter = computer.y + PADDLE_HEIGHT / 2;
      const distanceToBall = ball.y - computerCenter;
      const aiSpeed = 4.5 * step;

      if (Math.abs(distanceToBall) > 10) {
        computer.y += Math.sign(distanceToBall) *
          Math.min(aiSpeed, Math.abs(distanceToBall));
      }

      computer.y = Math.max(0, Math.min(HEIGHT - PADDLE_HEIGHT, computer.y));

      const previousX = ball.x;
      const previousY = ball.y;

      ball.x += ball.vx * step;
      ball.y += ball.vy * step;

      // Bounce off the top and bottom walls.
      if (ball.y - BALL_RADIUS <= 0 && ball.vy < 0) {
        ball.y = BALL_RADIUS;
        ball.vy = Math.abs(ball.vy);
      } else if (ball.y + BALL_RADIUS >= HEIGHT && ball.vy > 0) {
        ball.y = HEIGHT - BALL_RADIUS;
        ball.vy = -Math.abs(ball.vy);
      }

      hitPaddle(player, false, previousX, previousY);
      hitPaddle(computer, true, previousX, previousY);

      // Award a point when the ball passes a paddle.
      if (ball.x + BALL_RADIUS < 0) {
        computer.score++;
        computerScoreEl.textContent = computer.score;
        finishPoint(-1);
      } else if (ball.x - BALL_RADIUS > WIDTH) {
        player.score++;
        playerScoreEl.textContent = player.score;
        finishPoint(1);
      }
    }

    function draw() {
      ctx.clearRect(0, 0, WIDTH, HEIGHT);
      ctx.fillStyle = "#f4f6fb";

      // Center divider.
      for (let y = 0; y < HEIGHT; y += 24) {
        ctx.fillRect(WIDTH / 2 - 2, y, 4, 12);
      }

      ctx.fillRect(player.x, player.y, PADDLE_WIDTH, PADDLE_HEIGHT);
      ctx.fillRect(computer.x, computer.y, PADDLE_WIDTH, PADDLE_HEIGHT);

      ctx.beginPath();
      ctx.arc(ball.x, ball.y, BALL_RADIUS, 0, Math.PI * 2);
      ctx.fill();
    }

    function frame(timestamp) {
      // Cap long pauses so the ball doesn't jump across the game after tab switching.
      const delta = lastTime
        ? Math.min(timestamp - lastTime, 40)
        : 16.67;

      lastTime = timestamp;
      update(delta);
      draw();
      requestAnimationFrame(frame);
    }

    serve(1);
    requestAnimationFrame(frame);
  </script>
</body>
</html>
