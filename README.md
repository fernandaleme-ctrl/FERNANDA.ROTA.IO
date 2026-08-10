# FERNANDA.ROTA.IO
FERNANDA.ROTAS.IO
‹!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0"> <title>Sistema de Rotas de Transporte</title> <style>
*{
margin: 0; padding:0;
box-sizing border-box: tont-family: Anal:
body!
background:#eef3f7:
header!
background:#1565C0;
color: white; padding:20px; text-align.center;
.containerf width: 95%;
max-width: 1200px; margin: auto;
margin-top:20px;
•card‹
background: white; padding:20px; border-radius: 10px;
box-shadow:Opx 2px 10px gba(0,0,0, 2);
. griak
display: grid;
grid-template-columns:repeat(auto-fit, minmax(250px, 1 fr));
дар: 15px;
labek
font-weight:bold;
display: block; margin-top: 10px;
input(
width: 100%;
padding: 10px;
border: 1px solid #ccc; border-radius:5px;
}
button padding: 12px; border:none; border-radius:5px;
cursor: pointer; font-size: 15px;
}
.salvari
background:#2E7D32;
color: white;
editart background #FB8C00;
color:white;
}
excluir{
background:#C62828; color:white;
table
width: 100%;
margin-top:20px;
border-collapse: collapse,
thị background:#1565C0;
color white;
padding: 10px;
ta{
padding: 10px;
border-bottom: 1px solid #ddd;
}
tr.hover{
background:#f5f5f5;
#pesquisai margin-bottom:20px;
</style>
</head>
<body>
<header
<h1>Sistema de Rotas de Transporte</h1>
</header>
<div class="container">
<div class="card">
< div class="grid">
<div>
‹label>Rota </label>
<input id="rota">
</div>
< div>
<label>Motorista</label>
<input id="motorista">
</div>
< div>
<label>Veículo</label> sinput id="veiculo">
</div>
< div>
< label> Saída</label>
‹input type="time" id="hora">
</div>
<div>
<label>Parada 1</label>
<input id="p1">
</div>
<div>
<label>Parada 2</label>
<input id="p2">
</div>
<div>
<label>Parada 3</label>
<input id="p3">
</div>
<div>
<|abel>Destino</label>
‹input id="destino">
</div>
</div>
<br>
<button class="salvar" onclick="salvar()">Salvar Rota</button>
</div>
<br>
‹div class="card">
sinput id="pesquisa" placeholder="Pesquisar..' onkeyup="'istar)">
<table>
<thead>
<tr>
<th>Rota</th>
<th>Motorista</th>
<th> Veículo</th>
<th>Horário</th>
<th>Percurso</th>
<th>Ações</th>
</tr>
</thead>
<tbody id="tabela">
</tbody>
</table>
</div>
</div>
<script>
let rotas = JSON. parse(localStorage. getltem("rotas")) || [];
let editarlndice = - 1;
function salvar(){
let rota=document.getElementByld("rota"). value;
let motorista=document.getElementByld("motorista"). value;
let veiculo=document.getElementByld('veiculo"). value;
„t nora=document. getelementyld("hora") value; et p1=document getElementByld("p1") value: iet p2=document.getElementByld('p2") value; let p3=document.getElementByld("p3"), value:
let destino=document.getElementByld "destino) value;
let dados={
rota, motorista, veiculo,hora,p1 ,p2,p3,destino
};
if(editarlndice==-1X
rotas.push(dados);
Jelse{
rotas[editarIndicel=dados;
editarlndice=-1;
}
localStorage.setltem('rotas", ,JSON.stringify(rotas));
limpar();
listar();
function listar()
let texto=document.getElementByld("pesquisa"). value.toLowerCase();
let tabela=document.getElementByld("tabela);
tabela.innerHTML=™'';
rotas. forEach ((r,i)=>{
let busca=(r.rota+r.motorista+r.veiculo+r.destino). toLowerCase();
if(busca.includes(texto)x tabela.innerHTML+=*
<tr>
<td>${r.rota}</td>
<td>${r.motorista}</td>
<td>${r. veiculo)</td>
<td>$(r.hora}</td>
<td>
S(r.p1) → S(r.p2) → $(r.p3) → s(r.destino)
</td>
<td>
button class="editar" onclick="editar($(1)"> Editar</button> ‹button class="excluir" onclick="excluir($(i)">Excluir</button>
</td>
</tr>
aterAll("inpu
});
function editar(i){
let r=rotas[];
document.getElementByld("rota"). value=r.rota;
document.getElementByld("motorista"). value=r.motorista; document.getElementByld ("veiculo"). value=r. veiculo; document.getElementByld ("hora"). value=r.hora; document. getElementByld("p1"). value=r.p1; document. getElementByld("p2"). value=r.p2; document.getElementByld("p3"). value=r.p3; document. getElementByld("destino"). value=r.destino; editarlndice=i;
}
function excluir(i)
if(confirm("Excluir rota?")!
rotas.splice (i,1);
localStorage.setltem("rotas", JSON. stringify(rotas));
listar();
function limpark
document. query SelectorAll ("input"). forEach(c=>{
if(c.type!="search")
c. value'';
});
listar);
</script>
</body>
</html>
