
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Currículo - Gabriel de Oliveira Avendano Jara</title>

<style>
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }

    body {
        font-family: Arial, Helvetica, sans-serif;
        background: #f5f5f5;
        color: #222;
        line-height: 1.5;
        padding: 30px 15px;
    }

    .curriculo {
        max-width: 800px;
        margin: auto;
        background: white;
        padding: 45px 50px;
    }

    header {
        margin-bottom: 28px;
    }

    h1 {
        font-size: 26px;
        font-weight: 700;
        letter-spacing: 0.5px;
        margin-bottom: 12px;
    }

    .contato {
        font-size: 13px;
        color: #555;
        line-height: 1.8;
    }

    section {
        margin-top: 25px;
    }

    h2 {
        font-size: 15px;
        text-transform: uppercase;
        letter-spacing: 1px;
        border-bottom: 1px solid #222;
        padding-bottom: 6px;
        margin-bottom: 12px;
    }

    h3 {
        font-size: 15px;
        margin-bottom: 3px;
    }

    p {
        font-size: 14px;
        color: #444;
    }

    .periodo {
        font-size: 13px;
        color: #777;
        margin-bottom: 5px;
    }

    .item {
        margin-bottom: 14px;
    }

    @media print {
        body {
            background: white;
            padding: 0;
        }

        .curriculo {
            max-width: 100%;
            padding: 30px 40px;
        }
    }
</style>
</head>

<body>

<div class="curriculo">

    <header>
        <h1>Gabriel de Oliveira Avendano Jara</h1>

        <div class="contato">
            <p>Rua Marechal Floriano Peixoto, 991 – Padre Martinho, Timbó</p>
            <p>gabrieljara006@gmail.com</p>
            <p>(47) 99216-5585</p>
        </div>
    </header>

    <section>
        <h2>Resumo Profissional</h2>
        <p>
            Estudante do curso de Automação Elétrica Predial,
            atualmente cursando o Ensino Médio na Escola Ruy Barbosa.
            Possui experiência como menor aprendiz na empresa Metisa,
            na área de instalações elétricas, automação e processos
            de apoio industrial.
        </p>
    </section>

    <section>
        <h2>Formação Acadêmica</h2>

        <div class="item">
            <h3>Ensino Médio – Ruy Barbosa</h3>
            <p class="periodo">2025 – 2027 (previsão de conclusão)</p>
        </div>

        <div class="item">
            <h3>Informática Aplicada</h3>
            <p>Curso realizado.</p>
        </div>
    </section>

    <section>
        <h2>Experiência Profissional</h2>

        <div class="item">
            <h3>Metisa – Menor Aprendiz</h3>
            <p class="periodo">2026</p>

            <p>
                <strong>Cargo:</strong> Aprendiz de Auxiliar em
                Instalações Elétricas, Automação e Processos de
                Apoio Industrial.
            </p>

            <p>
                Realização do curso em Auxiliar de Instalações
                Elétricas, Automação e Processos de Apoio.
            </p>
        </div>
    </section>

</div>

</body>
</html>
