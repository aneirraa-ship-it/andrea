<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<title>Новорічна Ялинка</title>
<style>
  /* --- 1. СТИЛІ (CSS) --- */
  body {
    margin: 0;
    height: 100vh;
    background: #000; /* Чорний фон */
    overflow: hidden; /* Прибираємо смуги прокрутки */
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: sans-serif;
  }

  /* Сцена для 3D */
  .scene {
    perspective: 800px;
    width: 100%;
    height: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
    transform-style: preserve-3d;
  }

  /* Контейнер ялинки */
  #tree {
    position: relative;
    transform-style: preserve-3d;
    transform: rotateX(-10deg); /* Легкий нахил до глядача */
  }

  /* Самі вогники */
  .christmas-tree {
    position: absolute;
    width: 8px;
    height: 8px;
    background: radial-gradient(circle, #fff, gold); /* Колір вогника */
    border-radius: 50%; /* Робимо круглим */
    box-shadow: 0 0 10px gold; /* Світіння */
    
    /* Центрування */
    top: 50%;
    left: 50%;
    margin: -4px;
    
    /* Змінні за замовчуванням (JS їх перезапише) */
    --angle: 0deg;
    --y-start: 0px;
    --y-end: 0px;
    --delay: 0s;

    /* Запуск анімації */
    animation: move 4s linear infinite;
    animation-delay: var(--delay);
  }

  /* Анімація руху */
  @keyframes move {
    0% {
      opacity: 0;
      transform: 
        rotateY(var(--angle)) 
        translate3d(0, var(--y-start), 120px) 
        rotateY(calc(-1 * var(--angle))) 
        scale(0);
    }
    15% { opacity: 1; }
    100% {
      opacity: 0;
      transform: 
        rotateY(calc(var(--angle) + 360deg)) 
        translate3d(0, var(--y-end), 0) 
        rotateY(calc(-1 * (var(--angle) + 360deg))) 
        scale(0.1);
    }
  }
</style>
</head>
<body>

  <div class="scene">
    <div id="tree"></div>
  </div>

  <script>
    /* --- 2. СКРИПТ (JS) --- */
    const tree = document.getElementById('tree');
    const totalLights = 150; // Кількість вогників

    for (let i = 0; i < totalLights; i++) {
      const el = document.createElement('div');
      el.classList.add('christmas-tree');
      
      // Розрахунок спіралі
      const angle = i * 20; 
      const delay = i * -0.05;

      // Передаємо значення в CSS змінні
      el.style.setProperty('--angle', angle + 'deg');
      el.style.setProperty('--delay', delay + 's');
      el.style.setProperty('--y-start', '250px'); // Початок знизу
      el.style.setProperty('--y-end', '-250px');  // Кінець зверху

      tree.appendChild(el);
    }
  </script>

</body>
</html>
