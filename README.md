
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Seletor de Código de Cor</title>

    <style>
        :root {
            --cor-fundo: #f4f4f9;
            --cor-cartao: #ffffff;
            --cor-texto: #333333;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: var(--cor-fundo);
            color: var(--cor-texto);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .cartao {
            background-color: var(--cor-cartao);
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            text-align: center;
            width: 100%;
            max-width: 350px;
        }

        h2 {
            margin-bottom: 10px;
        }

        p {
            color: #777;
            font-size: 14px;
            margin-bottom: 15px;
        }

        input[type="color"] {
            width: 100%;
            height: 80px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            margin: 10px 0 20px;
        }

        .codigos {
            background-color: #f0f0f5;
            padding: 15px;
            border-radius: 8px;
            font-family: monospace;
            font-size: 16px;
            line-height: 2;
            text-align: left;
        }

        .codigos span {
            color: #2563eb;
            font-weight: bold;
        }

        button {
            margin-top: 15px;
            padding: 10px 20px;
            border: none;
            border-radius: 8px;
            background-color: #3498db;
            color: white;
            cursor: pointer;
            font-size: 14px;
        }

        button:hover {
            background-color: #217dbb;
        }
    </style>
</head>

<body>

    <div class="cartao">

        <h2>Escolha uma cor</h2>
        <p>Selecione uma cor e descubra seus códigos.</p>

        <input type="color" id="seletorCor" value="#3498db">

        <div class="codigos">
            <div>
                <strong>HEX:</strong>
                <span id="valorHex">#3498DB</span>
            </div>

            <div>
                <strong>RGB:</strong>
                <span id="valorRgb">rgb(52, 152, 219)</span>
            </div>
        </div>

        <button id="botaoCopiar">Copiar HEX</button>

    </div>

    <script>
        const seletor = document.getElementById("seletorCor");
        const textoHex = document.getElementById("valorHex");
        const textoRgb = document.getElementById("valorRgb");
        const botaoCopiar = document.getElementById("botaoCopiar");

        seletor.addEventListener("input", (evento) => {

            const hex = evento.target.value;

            textoHex.textContent = hex.toUpperCase();

            // Conversão de HEX para RGB
            const r = parseInt(hex.slice(1, 3), 16);
            const g = parseInt(hex.slice(3, 5), 16);
            const b = parseInt(hex.slice(5, 7), 16);

            textoRgb.textContent = `rgb(${r}, ${g}, ${b})`;

            // Atualiza a cor do cartão
            document.querySelector(".cartao").style.borderTop =
                `8px solid ${hex}`;
        });

        // Copiar código HEX
        botaoCopiar.addEventListener("click", () => {

            navigator.clipboard.writeText(textoHex.textContent)
                .then(() => {
                    botaoCopiar.textContent = "Copiado!";

                    setTimeout(() => {
                        botaoCopiar.textContent = "Copiar HEX";
                    }, 1500);
                });
        });
    </script>

</body>
</html>
