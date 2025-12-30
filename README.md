# Snake Game

A classic Snake game built with HTML5 Canvas, featuring modern design and responsive controls.

## Features

- Smooth gameplay with HTML5 Canvas
- Keyboard controls (Arrow keys or WASD)
- Mobile-friendly touch controls
- Score tracking with local storage high scores
- Pause/resume functionality (Space bar)
- Progressive difficulty (speed increases as you score)
- Modern dark theme with neon accents

## Quick Start

### Option 1: Open Directly
Simply open `snake-game.html` in your web browser.

### Option 2: Local Server
```bash
# Using Python
python3 -m http.server 8000
# Visit: http://localhost:8000

# Using Node.js
npx http-server -p 8000
# Visit: http://localhost:8000
```

## Deployment

### GitHub Pages
1. Push to GitHub
2. Go to repository Settings > Pages
3. Select source branch (main/master)
4. Your game will be live at `https://yourusername.github.io/repository-name`

The included GitHub Actions workflow (`.github/workflows/deploy.yml`) will automatically deploy on push.

### Netlify
1. Drag and drop this folder at [netlify.com/drop](https://app.netlify.com/drop)
2. Or connect your GitHub repo at Netlify

### Vercel
```bash
npx vercel
```

### Docker
```bash
# Build and run
docker build -t snake-game .
docker run -p 8080:80 snake-game
# Visit: http://localhost:8080

# Or using docker-compose
docker-compose up
# Visit: http://localhost:8080
```

## Controls

| Platform | Controls |
|----------|----------|
| Desktop | Arrow keys or WASD to move, Space to pause |
| Mobile | Touch buttons (appear automatically) |

## License

MIT License - Feel free to use and modify!
