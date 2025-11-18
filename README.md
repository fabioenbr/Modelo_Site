# Modelo_Site

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Consultoria em Crédito, Risco e Energia</title>
    <style>
        body {
            font-family: Arial, Helvetica, sans-serif;
            margin: 0;
            background: #f4f7fa;
            color: #222;
        }

        header {
            background: linear-gradient(135deg, #003366, #0077cc);
            padding: 80px 20px;
            text-align: center;
            color: white;
        }

        header h1 {
            font-size: 38px;
            margin-bottom: 15px;
        }

        header p {
            font-size: 18px;
            margin-bottom: 30px;
        }

        .btn-primary {
            background: #ffcc00;
            color: #003366;
            padding: 14px 28px;
            font-size: 18px;
            font-weight: bold;
            text-decoration: none;
            border-radius: 6px;
        }

        .container {
            width: 90%;
            max-width: 1100px;
            margin: 40px auto;
        }

        h2 {
            margin-top: 50px;
            color: #003366;
            text-align: center;
        }

        .services {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
            margin-top: 30px;
        }

        .card {
            background: white;
            padding: 25px;
            border-radius: 10px;
            border: 1px solid #dde3ec;
            box-shadow: 0 2px 4px rgba(0,0,0,0.08);
        }

        .card h3 {
            color: #003366;
            margin-bottom: 10px;
        }

        .cta-section {
            background: #003366;
            color: white;
            padding: 60px 20px;
            text-align: center;
            margin-top: 60px;
        }

        .form-container {
            background: white;
            padding: 30px;
            border-radius: 10px;
            width: 100%;
            max-width: 700px;
            margin: 40px auto;
            box-shadow: 0 2px 4px rgba(0,0,0,0.08);
        }

        form input, form textarea, form select {
            width: 100%;
            padding: 12px;
            margin: 12px 0;
            border-radius: 6px;
            border: 1px solid #ccc;
            font-size: 16px;
        }

        form button {
            background: #0077cc;
            color: white;
            padding: 14px 22px;
            border: none;
            border-radius: 6px;
            font-size: 18px;
            cursor: pointer;
        }

        footer {
            background: #002244;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 40px;
        }

    </style>
</head>
<body>

    <!-- HERO SECTION -->
    <header>
        <h1>Consultoria Especializada em Crédito, Risco e Energia</h1>
        <p>Segurança, agilidade e governança para empresas do setor de energia.</p>
        <a href="#contato" class="btn-primary">Quero Falar com um Especialista</a>
    </header>

    <div class="container">

        <!-- SOBRE -->
        <h2>Sobre a Consultoria</h2>
        <p style="text-align:center; max-width:850px; margin:auto;">
            Soluções avançadas em análise de crédito, gestão de riscos, garantias financeiras
            e automação para comercializadoras, geradoras, integradores e investidores.
            Expertise em Geração Distribuída, Biogás, Comercialização de Energia, I-RECs e Mobilidade Elétrica.
        </p>

        <!-- SERVIÇOS -->
        <h2>Serviços Oferecidos</h2>
        <div class="services">

            <div class="card">
                <h3>Análise Financeira Completa</h3>
                <p>Avaliação de balanço, DRE, fluxo de caixa e capacidade de pagamento.</p>
            </div>

            <div class="card">
                <h3>Modelagem de Risco</h3>
                <p>Scorecards, rating interno e integração com bureaus de crédito.</p>
            </div>

            <div class="card">
                <h3>Gestão de Riscos em Renováveis</h3>
                <p>Riscos técnicos e financeiros em energia solar, biogás e mobilidade elétrica.</p>
            </div>

            <div class="card">
                <h3>Políticas e Processos de Crédito</h3>
                <p>Reestruturação completa de fluxos e governança de crédito.</p>
            </div>

            <div class="card">
                <h3>Motor de Crédito Automatizado</h3>
                <p>Parametrização, regras e automação de análises de crédito.</p>
            </div>

            <div class="card">
                <h3>Gestão de Limites e Garantias</h3>
                <p>Estruturação de CDB Caucionado, Seguro Garantia e Fiança Bancária.</p>
            </div>

            <div class="card">
                <h3>Gestão de PDD e Carteira</h3>
                <p>Modelagem, cálculos, relatórios e análises mensais.</p>
            </div>

            <div class="card">
                <h3>Recuperação de Crédito</h3>
                <p>Negociação e recuperação de valores, com foco em reversão de provisões.</p>
            </div>

            <div class="card">
                <h3>Treinamento Especializado</h3>
                <p>Capacitação de times de crédito, risco e comercial.</p>
            </div>

        </div>

        <!-- CTA -->
        <div class="cta-section">
            <h2>Pronto para elevar a eficiência da sua operação?</h2>
            <p style="font-size:18px;">Vamos analisar seus desafios e criar um plano sob medida.</p>
            <a href="#contato" class="btn-primary">Solicitar Diagnóstico Gratuito</a>
        </div>

        <!-- FORMULÁRIO -->
        <h2 id="contato">Fale com um Especialista</h2>
        <div class="form-container">
            <form>
                <input type="text" placeholder="Seu nome" required>
                <input type="text" placeholder="Empresa" required>
                <input type="email" placeholder="E-mail" required>
                <input type="text" placeholder="Telefone" required>

                <select required>
                    <option>Selecione seu segmento</option>
                    <option>Comercializadora</option>
                    <option>Geração Distribuída</option>
                    <option>Integrador / EPC</option>
                    <option>Biogás</option>
                    <option>Mobilidade Elétrica</option>
                    <option>Fundo / Investidor</option>
                    <option>Outro</option>
                </select>

                <textarea rows="5" placeholder="Explique sua necessidade..."></textarea>
                <button type="submit">Enviar Mensagem</button>
            </form>
        </div>

    </div>

    <!-- RODAPÉ -->
    <footer>
        © 2025 – Consultoria em Crédito, Risco e Energia.  
        Confidencialidade e Compliance Garantidos.
    </footer>

</body>
</html>
