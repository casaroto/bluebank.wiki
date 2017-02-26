## API Bluebank

# Chamadas e objetos da API

## Usuario
Operações:
- /bluebackend/rest/usuario
 Retorna o objeto Correntista do usuário logado

Resposta exemplo: 
{
  "nome": "Marcia",
  "cpf": "191",
  "agencia": 1000,
  "conta": 43501,
  "dac": 4,
  "logado": true
}

## Contas
Operações:
- /bluebackend/rest/contas/transferencias/323
 Retorna lista de objetos Correntistas cadastrados para transfência do usuário logado

Resposta exemplo: 
[
  {
    "nome": "Adriana",
    "cpf": null,
    "agencia": 0,
    "conta": 0,
    "dac": 0,
    "logado": false
  },
  {
    "nome": "Carolina",
    "cpf": null,
    "agencia": 0,
    "conta": 0,
    "dac": 0,
    "logado": false
  }
]

