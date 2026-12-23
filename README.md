# Sistema bancário em Python

Um caixa eletrônico no terminal: deposita, saca e mostra o extrato. O mesmo problema foi resolvido em etapas, do código em sequência às classes, para mostrar **por que** se organiza um programa conforme ele cresce.

Regras do banco: só valores positivos, saque de até R$ 500,00, no máximo 3 saques por execução e nunca acima do saldo.

## As versões

| Arquivo | O que muda | Situação |
| --- | --- | --- |
| `desafio.py` | tudo em um laço, com variáveis e uma lista para o extrato | funciona |
| `desafio_v2.py` | funções, cadastro de usuários e de contas | funciona (Python 3.12 ou mais novo) |
| `desafio_v3_poo.py` | classes, herança e classe abstrata | para no primeiro depósito, no Windows |
| `__main__.py` e `MyApp/` | as mesmas classes separadas em módulos | incompleta: para ao criar uma conta |

## Como executar

Só é preciso ter o Python instalado. Testado com Python 3.12 no Windows:

```bash
git clone https://github.com/jocile/sistema-bancario.git
cd sistema-bancario
python desafio.py
python desafio_v2.py
```

Em `desafio.py`, digite `d` para depositar, `s` para sacar, `e` para o extrato e `q` para sair. Em `desafio_v2.py`, a saída é `x`.

## Tecnologias e decisões

- Python puro, sem bibliotecas externas.
- Os dados ficam na memória e se perdem ao fechar o programa.
- Na versão com classes, `Deposito` e `Saque` implementam a mesma classe abstrata, `Transacao`. Assim, o cliente realiza qualquer transação do mesmo jeito (**polimorfismo**).
- `ContaCorrente` herda de `Conta` e acrescenta o limite por saque e a quantidade de saques.

![Diagrama de classes do sistema bancário](diagrama-sistema-bancario.png)

## Exercícios sugeridos

1. Em `desafio.py`, digite `abc` como valor de um depósito. O programa para com `ValueError`. Faça com que ele mostre uma mensagem e volte ao menu.
2. Rode `desafio_v3_poo.py`, crie um usuário e uma conta e faça um depósito. Leia a mensagem de erro, ache a linha e corrija.
3. Em `desafio_v2.py`, todas as contas usam o mesmo saldo. Faça cada conta ter o seu.

## Origem e créditos

Desafio da trilha Python da [DIO](https://github.com/digitalinnovationone/trilha-python-dio/). A versão `desafio_v3_poo.py` segue de perto a solução publicada pela DIO nesse repositório.
