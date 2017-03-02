## API Bluebank

# Chamadas e objetos da API

## Correntista
Operações:
/bluebackend/rest/correntista/{cpf}
 Exemplo:  
/bluebackend/rest/correntista/58424255135
 Retorna o objeto Correntista do usuário logado

Resposta exemplo: 
{
  "idCorrentista": 1,
  "nome": "Ana Maria",
  "cpf": "58424255135",
  "banco": 100,
  "agencia": 1400,
  "agenciaDac": 0,
  "conta": 9,
  "contaDac": 0,
  "logado": true
}

## Correntistas autorizados para transferência
Operações:
/bluebackend/rest/correntistas/cadastrados/transferencia/{cpf}
 Exemplo: 
/bluebackend/rest/correntistas/cadastrados/transferencia/58424255135
 Retorna lista de objetos Correntistas cadastrados para transfência do usuário logado

Resposta exemplo: 
[
  {
    "idCorrentista": 2,
    "nome": "Maria Luiza",
    "cpf": "38521876300",
    "banco": 237,
    "agencia": 1500,
    "agenciaDac": 1,
    "conta": 312132,
    "contaDac": 1,
    "logado": false
  },
  {
    "idCorrentista": 3,
    "nome": "Orlando Silva",
    "cpf": "33165275670",
    "banco": 34,
    "agencia": 1100,
    "agenciaDac": 2,
    "conta": 443221,
    "contaDac": 0,
    "logado": false
  },
  {
    "idCorrentista": 4,
    "nome": "Osvaldo Augusto",
    "cpf": "44044173656",
    "banco": 33,
    "agencia": 112,
    "agenciaDac": 5,
    "conta": 14050,
    "contaDac": 2,
    "logado": false
  }
]

## Transferência
Operações:
/bluebackend/rest/transferencia/{idCorrentistaOrigem}/{idCorrentistaDestino}/{valor}
 Exemplo:
/bluebackend/rest/transferencia/2/1/1000 
 Efetua transferência de valores 

Resposta exemplo: 
{
  "mensagem": "Transferência não efetuada por insuficiência de fundos!",
   "sucesso": false 
}



