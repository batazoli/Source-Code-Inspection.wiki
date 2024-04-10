# 1 Engenharia de Requisitos

As estações de trem frequentemente fornecem máquinas de vender bilhetes que imprimem
um bilhete quando um cliente insere a quantia correta para pagar a passagem. As
máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda
sua operação.

## 1.1 Catálogo dos Atores

| Ator  | Descrição |
| ------------- | ------------- |
| Cliente  | Usuário da máquina de vender bilhetes.  |

## 1.2 Diagrama dos Casos de Uso
![Diagrama dos casos de uso](https://github.com/batazoli/Source-Code-Inspection/assets/44410426/07b493ac-4b76-49eb-b036-6604c9646cf3)
## 1.3 Especificação dos Casos de Uso
### 1.3.1 CSU01 – Inserir dinheiro
| Identificador| CSU01|
| ------------- | ------------- |
| **Nome** | Inserir dinheiro  |
| **Atores** | Cliente  |
| **Sumário** | Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é presentada por uma única nota de papel-moeda.|
| **Complexidade** | Médio|
| **Regras de Negócio** | N/D|
| **Pré-condições** | N/D|
| **Pós-condição** | O valor inserido é adicionado ao saldo total disponível.|
| **Pontos de Inclusão** | N/D|
| **Pontos de Extensão** | N/D|


| Fluxo Principal |                                        |
|------------------|----------------------------------------|
| **Ações do Ator**   | **Ações do Sistema**                       |
| 1. O Cliente insere uma nota de papel-moeda. |                                       |
|                  | 2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes. |
|                  | 3. O Sistema valida a nota de papel-moeda inserida.               |
|                  | 4. O Sistema adiciona o valor ao saldo disponível.               |
|                  | 5. O Sistema informa que a nota de papel-moeda foi aceita              |
|                  | 6. O sistema informa o saldo atual. Caso de Uso é encerrado.               |

| Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda. |                                        |
|------------------|----------------------------------------|
| **Ações do Ator**   | **Ações do Sistema**                       |
|  |            1. O Sistema devolve a nota de papel-moeda                           |
|                  | 2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel- moeda é inválida |
|     3. O Cliente retira a nota de papel-moeda.             |              |
|                  | 4. Volta ao passo 6 do Fluxo Principal.               |

### 1.3.2 CSU02 – Solicitar bilhete

| Identificador| CSU02|
| ------------- | ------------- |
| **Nome** | Solicitar bilhete  |
| **Atores** | Cliente  |
| **Sumário** | Um único bilhete de transporte é impresso.|
| **Complexidade** | Fácil|
| **Regras de Negócio** | N/D|
| **Pré-condições** | N/D|
| **Pós-condição** | Um bilhete é impresso e seu valor é debitado do saldo disponível.|
| **Pontos de Inclusão** | N/D|
| **Pontos de Extensão** | N/D|


| Fluxo Principal |                                        |
|------------------|----------------------------------------|
| **Ações do Ator**   | **Ações do Sistema**                       |
| 1. O Cliente solicita impressão do bilhete de transporte. |                                       |
|                  | 2. O Sistema verifica o saldo e troco depois emite o bilhete |
|                  | 3. O sistema informa o saldo atual. Caso de Uso é encerrado.               |

| Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete. |                                        |
|------------------|----------------------------------------|
| **Ações do Ator**   | **Ações do Sistema**                       |
|  |            1. O Sistema informa que o saldo é insuficiente                          |
|                  | 2. Volta ao passo 3 do Fluxo Principal. |

### 1.3.3 CSU03 – Solicitar troco

| Identificador| CSU03|
| ------------- | ------------- |
| **Nome** | Solicitar troco |
| **Atores** | Cliente  |
| **Sumário** | O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda.|
| **Complexidade** | Fácil|
| **Regras de Negócio** | N/D|
| **Pré-condições** | N/D|
| **Pós-condição** | O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado.|
| **Pontos de Inclusão** | N/D|
| **Pontos de Extensão** | N/D|

| Fluxo Principal |                                        |
|------------------|----------------------------------------|
| **Ações do Ator**   | **Ações do Sistema**                       |
| 1. O Cliente solicita devolução do saldo restante como troco. |                                       |
|                  | 2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda |
|                  | 3. O Sistema zera o valor do saldo |
|                  | 4. O sistema informa o saldo atual. Caso de Uso é encerrado. |

| Fluxo de Exceção 1: 1a. Máquina não tem troco. |                                        |
|------------------|----------------------------------------|
| **Ações do Ator**   | **Ações do Sistema**                       |
|  1. O Cliente solicita devolução do saldo restante como troco.|            |
|                  | 2. O Sistema informa que o saldo para troco é insuficiente |
|                  | 3. O Sistema devolve o valor inserido. |
|                  | 4. O Sistema se auto bloqueia com tela de sem troco. |
|                  | 5. Caso de Uso é encerrado. |

## 1.4 Protótipos
### 1.4.1 Tela principal
![141_Tela Principal](https://github.com/batazoli/Source-Code-Inspection/assets/44410426/f3c752bb-62d6-44cd-a525-7e695d5c601a)

# 2 Projeto Orientado a Objetos
## 2.1 Diagrama de Classes Principal
![21_ Diagrama de Classes Principal](https://github.com/batazoli/Source-Code-Inspection/assets/44410426/cceb95eb-3959-4871-a4e7-327735251429)
## 2.2 Diagrama de Classes de interação
![22_Diagrama de Classes de interação](https://github.com/batazoli/Source-Code-Inspection/assets/44410426/df15ba9f-8037-4c67-a990-e99ac22acc17)
## 2.3 Diagrama de sequência – Inserir dinheiro
![23_Diagrama de Seqüência – Inserir dinheiro](https://github.com/batazoli/Source-Code-Inspection/assets/44410426/7405f69e-b756-4a60-98f4-b9e0022d264a)
## 2.4 Diagrama de Seqüência – Solicitar bilhete
![24_Diagrama de Seqüência – Solicitar bilhete](https://github.com/batazoli/Source-Code-Inspection/assets/44410426/bb2ac54b-da97-43f1-ab5f-b4cbaf8826d1)
## 2.5 Diagrama de Seqüência – Solicitar troco
![25_Diagrama de Seqüência – Solicitar troco](https://github.com/batazoli/Source-Code-Inspection/assets/44410426/3c3ae2f6-7449-4958-9b7e-53a1103667e2)
É importante salientar que estes diagramas representam apenas o fluxo principal dos casos de uso.
