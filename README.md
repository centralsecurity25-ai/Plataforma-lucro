# Plataforma-lucro
        
  <!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Painel de Controle - Renda Ativa</title>
    <style>
        /* Reset básico para tirar espaços em branco */
        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        body { 
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; 
            background-color: #0d1117; 
            color: white; 
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .container { 
            background-color: #161b22; 
            border: 1px solid #30363d; 
            padding: 40px 25px; 
            border-radius: 15px; 
            width: 100%;
            max-width: 400px; /* Largura perfeita para celular */
            text-align: center;
            box-shadow: 0 15px 35px rgba(0,0,0,0.6); 
        }

        .status-badge { 
            display: inline-block;
            color: #f1c40f; 
            font-weight: bold; 
            border: 1px solid #f1c40f; 
            padding: 6px 15px; 
            border-radius: 50px; 
            font-size: 0.75em; 
            text-transform: uppercase;
            margin-bottom: 20px;
            letter-spacing: 1px;
        }

        h1 { font-size: 1.8em; margin-bottom: 10px; color: #f0f6fc; }
        
        p { color: #8b949e; font-size: 0.95em; margin-bottom: 5px; }
        
        .server-info { color: #58a6ff; font-weight: 500; margin-bottom: 20px; }

        .saldo-box {
            background: rgba(35, 134, 54, 0.05);
            border-radius: 10px;
            padding: 20px 0;
            margin: 20px 0;
            border: 1px dashed #238636;
        }

        .saldo-valor { 
            font-size: 3.5em; 
            color: #3fb950; 
            font-weight: 800; 
        }

        .ganhos-texto { font-size: 1.1em; margin-bottom: 30px; }
        .ganhos-texto strong { color: #ffffff; }

        .btn-ativar { 
            background-color: #238636; 
            color: white; 
            padding: 20px; 
            text-decoration: none; 
            border-radius: 10px; 
            font-weight: bold; 
            display: block; 
            font-size: 1.2em;
            transition: 0.2s ease;
            box-shadow: 0 4px 15px rgba(35, 134, 54, 0.3);
        }

        .btn-ativar:active { transform: scale(0.96); background-color: #2ea043; }

        .user-id { 
            display: block; 
            margin-top: 25px; 
            color: #58a6ff; 
            font-size: 0.85em; 
            text-decoration: none;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="status-badge">Aguardando Chave de Ativação</div>
        
        <h1>Painel de Mineração</h1>
        <p class="server-info">Sincronizado: <strong>Nuvem-BR-04</strong></p>
        
        <div class="saldo-box">
            <div class="saldo-valor">R$ 0,00</div>
        </div>
        
        <p class="ganhos-texto">Ganhos Estimados: <strong>R$ 15,00/hora</strong></p>
        
        <a href="https://wa.me/5563992112184?text=Olá,%20quero%20ativar%20minha%20licença" class="btn-ativar">SOLICITAR ATIVAÇÃO</a>
        
        <span class="user-id">ID do Usuário: #77421-BR</span>
    </div>
</body>
</html>
      
