<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Sistema da Viagem</title>

<style>

body{
font-family:Arial;
background:#f0f2f5;
padding:20px;
}

h1{
text-align:center;
}

h3{
text-align:center;
}

.container{
max-width:1200px;
margin:auto;
}

.card{
background:rgb(255, 255, 255);
padding:20px;
border-radius:10px;
margin-bottom:20px;
box-shadow:0 0 10px rgba(0,0,0,0.1);
}

table{
width:100%;
border-collapse:collapse;
}

th,td{
padding:8px;
border:1px solid #ddd;
text-align:center;
}

th{
background:#042d63;
color:white;
}

button{
padding:6px 10px;
border:none;
background:#042d63;
color:white;
cursor:pointer;
border-radius:5px;
}

button:hover{
background:#021d40;
}

input,select{
padding:6px;
margin:4px;
}

.pendente{
color:rgb(214, 0, 0);
font-weight:bold;
}

.confirmado{
color:green;
font-weight:bold;
}

.login{
max-width:300px;
margin:auto;
text-align:center;
}

#mensagem{
margin-top:10px;
color:green;
font-weight:bold;
}

</style>
</head>

<body>

<h1>VIAGEM 3° ANO 2026</h1>

<div class="container">

<div class="card">
<h2>Registrar Pagamento</h2>

<select id="aluno"></select>

<input type="number" id="valor" placeholder="Valor pago">

<input type="text" id="descricao" placeholder="Ex: parcela março">

<button onclick="registrar()">Registrar</button>

<p id="mensagem"></p>

</div>

<div class="card">

<h3>Painel do Administrador</h3>

<div id="loginAdmin" class="login">

<input type="password" id="senha" placeholder="Senha do administrador">

<button onclick="login()">Entrar</button>

</div>

<div id="painelAdmin" style="display:none;">

<table>

<thead>

<tr>
<th>Aluno</th>
<th>Parcela</th>
<th>Valor</th>
<th>Status</th>
<th>Ação</th>
</tr>

</thead>

<tbody id="listaPagamentos"></tbody>

</table>

</div>

</div>

<div class="card">

<table>

<thead>

<tr>
<th>Alunos</th>
<th>Total Confirmado</th>
</tr>

</thead>

<tbody id="resumo"></tbody>

</table>

</div>

</div>

<script>

const senhaAdmin = "3ano2026"

const alunos = [
"Iandra",
"Raquel",
"Larissa",
"Sophia",
"Angelina",
"João Ricardo",
"Bia",
"Camila",
"Ryan",
"Maurício",
"Cristiano",
"Gabriel",
"Mateus",
"Yasmin",
"Julia",
"Gabrielly",
"Fernanda",
"Kauã",
"Cristóvão",
"Kayron",
"Aida",
"Sammia",
"TESTE"
]

let pagamentos = JSON.parse(localStorage.getItem("pagamentos")) || []

const selectAluno = document.getElementById("aluno")

alunos.forEach(a=>{

let op = document.createElement("option")
op.value=a
op.text=a

selectAluno.appendChild(op)

})

function registrar(){

let aluno = document.getElementById("aluno").value
let valor = document.getElementById("valor").value
let descricao = document.getElementById("descricao").value

if(!valor){

alert("Digite o valor")

return

}

pagamentos.push({

aluno,
valor:parseFloat(valor),
descricao,
status:"pendente"

})

salvar()

mostrar()

document.getElementById("mensagem").innerText = "Pagamento registrado! Aguardando confirmação do administrador."

document.getElementById("valor").value=""
document.getElementById("descricao").value=""

}

function salvar(){

localStorage.setItem("pagamentos",JSON.stringify(pagamentos))

}

function mostrar(){

const lista = document.getElementById("listaPagamentos")

lista.innerHTML=""

pagamentos.forEach((p,i)=>{

let tr=document.createElement("tr")

tr.innerHTML=`

<td>${p.aluno}</td>

<td>${p.descricao}</td>

<td>R$ ${p.valor}</td>

<td class="${p.status}">${p.status}</td>

<td>
${p.status=="pendente" ? `<button onclick="confirmar(${i})">Confirmar</button>` : ""}
</td>

`

lista.appendChild(tr)

})

gerarResumo()

}

function confirmar(i){

pagamentos[i].status="confirmado"

salvar()

mostrar()

}

function gerarResumo(){

const resumo = document.getElementById("resumo")

resumo.innerHTML=""

alunos.forEach(a=>{

let total = pagamentos
.filter(p=>p.aluno==a && p.status=="confirmado")
.reduce((s,p)=>s+p.valor,0)

let tr=document.createElement("tr")

tr.innerHTML=`

<td>${a}</td>
<td>R$ ${total}</td>

`

resumo.appendChild(tr)

})

}

function login(){

let senha=document.getElementById("senha").value

if(senha==senhaAdmin){

document.getElementById("loginAdmin").style.display="none"

document.getElementById("painelAdmin").style.display="block"

mostrar()

}else{

alert("Senha incorreta")

}

}

mostrar()

</script>

</body>
</html>
