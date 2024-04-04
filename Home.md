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