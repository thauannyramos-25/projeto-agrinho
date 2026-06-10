# projeto-agrinho
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Agrinho - Agronegócio e Meio Ambiente</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: Arial, sans-serif;
}

body{
    background:#f5f5f5;
    color:#333;
}

/* Cabeçalho */
header{
    background:linear-gradient(to right,#2e7d32,#66bb6a);
    color:white;
    text-align:center;
    padding:30px;
}

header h1{
    font-size:2.5rem;
}

header p{
    margin-top:10px;
    font-size:1.2rem;
}

/* Cenário */
.cenario{
    position:relative;
    height:500px;
    overflow:hidden;
}

/* Céu */
.ceu{
    height:60%;
    background:linear-gradient(#87CEEB,#dff5ff);
    position:relative;
}

/* Sol */
.sol{
    width:100px;
    height:100px;
    background:gold;
    border-radius:50%;
    position:absolute;
    top:40px;
    right:80px;
    box-shadow:0 0 30px gold;
}

/* Nuvens */
.nuvem{
    width:120px;
    height:60px;
    background:white;
    border-radius:50px;
    position:absolute;
}

.nuvem::before,
.nuvem::after{
    content:"";
    position:absolute;
    background:white;
    border-radius:50%;
}

.nuvem::before{
    width:60px;
    height:60px;
    top:-20px;
    left:15px;
}

.nuvem::after{
    width:70px;
    height:70px;
    top:-25px;
    right:15px;
}

.n1{
    top:80px;
    left:100px;
}

.n2{
    top:120px;
    left:350px;
}

.n3{
    top:70px;
    left:650px;
}

/* Campo */
.campo{
    height:40%;
    background:#4CAF50;
    position:relative;
}

/* Milharal */
.milho{
    position:absolute;
    bottom:50px;
    width:12px;
    background:#2e7d32;
    border-radius:5px;
}

.espiga{
    width:10px;
    height:35px;
    background:gold;
    position:absolute;
    top:-30px;
    left:1px;
    border-radius:10px;
}

/* Flores rosas */
.flower{
    position:absolute;
    bottom:15px;
    width:8px;
    height:8px;
    background:pink;
    border-radius:50%;
}

.flower::before,
.flower::after{
    content:"";
    position:absolute;
    width:8px;
    height:8px;
    background:pink;
    border-radius:50%;
}

.flower::before{
    left:-5px;
}

.flower::after{
    left:5px;
}

/* Conteúdo */
.conteudo{
    max-width:1000px;
    margin:auto;
    padding:40px;
    background:white;
}

h2{
    color:#2e7d32;
    margin-bottom:15px;
}

p{
    line-height:1.7;
    margin-bottom:15px;
}

footer{
    text-align:center;
    background:#2e7d32;
    color:white;
    padding:15px;
}
</style>
</head>
<body>

<header>
    <h1>AGRINHO</h1>
    <p>Agronegócio e Meio Ambiente: Produzir com Sustentabilidade</p>
</header>

<section class="cenario">

    <div class="ceu">
        <div class="sol"></div>

        <div class="nuvem n1"></div>
        <div class="nuvem n2"></div>
        <div class="nuvem n3"></div>
    </div>

    <div class="campo">

        <!-- Milharal -->
        <div class="milho" style="left:5%; height:90px;"><div class="espiga"></div></div>
        <div class="milho" style="left:10%; height:100px;"><div class="espiga"></div></div>
        <div class="milho" style="left:15%; height:95px;"><div class="espiga"></div></div>
        <div class="milho" style="left:20%; height:110px;"><div class="espiga"></div></div>
        <div class="milho" style="left:25%; height:100px;"><div class="espiga"></div></div>
        <div class="milho" style="left:30%; height:120px;"><div class="espiga"></div></div>
        <div class="milho" style="left:35%; height:95px;"><div class="espiga"></div></div>
        <div class="milho" style="left:40%; height:115px;"><div class="espiga"></div></div>
        <div class="milho" style="left:45%; height:105px;"><div class="espiga"></div></div>
        <div class="milho" style="left:50%; height:110px;"><div class="espiga"></div></div>
        <div class="milho" style="left:55%; height:100px;"><div class="espiga"></div></div>
        <div class="milho" style="left:60%; height:120px;"><div class="espiga"></div></div>
        <div class="milho" style="left:65%; height:95px;"><div class="espiga"></div></div>
        <div class="milho" style="left:70%; height:110px;"><div class="espiga"></div></div>
        <div class="milho" style="left:75%; height:100px;"><div class="espiga"></div></div>
        <div class="milho" style="left:80%; height:115px;"><div class="espiga"></div></div>
        <div class="milho" style="left:85%; height:95px;"><div class="espiga"></div></div>
        <div class="milho" style="left:90%; height:110px;"><div class="espiga"></div></div>

        <!-- Flores rosas -->
        <div class="flower" style="left:8%;"></div>
        <div class="flower" style="left:18%;"></div>
        <div class="flower" style="left:28%;"></div>
        <div class="flower" style="left:38%;"></div>
        <div class="flower" style="left:48%;"></div>
        <div class="flower" style="left:58%;"></div>
        <div class="flower" style="left:68%;"></div>
        <div class="flower" style="left:78%;"></div>
        <div class="flower" style="left:88%;"></div>

    </div>

</section>

<section class="conteudo">

    <h2>O que é o Agrinho?</h2>

    <p>
        O Agrinho é um programa educacional que busca conscientizar os estudantes
        sobre a importância do agronegócio, da cidadania e da preservação do meio ambiente.
        O projeto incentiva práticas sustentáveis e a valorização do campo.
    </p>

    <h2>Agronegócio e Sustentabilidade</h2>

    <p>
        O agronegócio é fundamental para a produção de alimentos e para a economia.
        Quando realizado de forma sustentável, contribui para a preservação dos recursos
        naturais, reduzindo impactos ambientais e garantindo a produção para as futuras gerações.
    </p>

    <h2>Preservação do Meio Ambiente</h2>

    <p>
        Cuidar do solo, da água, das florestas e da biodiversidade é essencial.
        Pequenas ações como reciclagem, economia de água e plantio de árvores ajudam
        a construir um futuro mais equilibrado entre produção e natureza.
    </p>

</section>

<footer>
    Projeto Agrinho 2025 - Agronegócio e Meio Ambiente
</footer>

</body>
</html>
