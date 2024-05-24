`<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Engineerize - Neon Logo</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #000000;  /* Dark background for better neon effect */
        }

        svg {
            width: 50px;
            height: 50px;
        }

        .logo {
            fill: #2980b9;
            animation: logo-glow 2s ease-in-out infinite alternate;
        }

        @keyframes logo-glow {
            from { fill: #2980b9; }
            to { fill: #00ffff; }
        }
    </style>
</head>
<body>
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200">
        <g fill="#2980b9">  <path d="M100,70 L100,20 L20,20 L20,70 L50,100 L100,70 Z" />  <path d="M130,20 L130,100 C130,130 150,150 180,150 L180,20 L130,20 Z" />  <path d="M60,130 L60,20 C60,10 40,0 20,0 L20,130 L60,130 Z" />  <circle cx="90" cy="70" r="15" fill="#fff" />  <path d="M83,60 L83,80 M78,65 L88,65" stroke="#fff" stroke-width="2" /> </g>
      </svg>
      
</body>
</html>
`