# 1 Requisitos

As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem
um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas
mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.

## 1.1 Catálogo dos Atores

| Ator    | Descrição                          |
|---------|------------------------------------|
| Cliente | Usuário da máquina de vender bilhetes |

## 1.2 Diagrama dos Caso de Uso
![Diagrama de Caso de Uso](https://github.com/PedroHBLB/Ticket-Machine/blob/main/img/Diagram%20dos%20Caso%20de%20Uso.png)

## 1.3 Especificação dos Casos de Uso

### 1.3.1 CSU01 – Inserir dinheiro

|                       |                                                |
|-----------------------|------------------------------------------------|
| **Identificador**     | CSU01                                          |
| **Nome**              | Inserir dinheiro                               |
| **Atores**            | Cliente                                        |
| **Sumário**           | Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda. |
| **Complexidade**      | Médio                                          |
| **Regras de Negócio** | N/D                                           |
| **Pré-condições**     | N/D                                           |
| **Pós-condição**      | O valor inserido é adicionado ao saldo total disponível. |
| **Pontos de Inclusão**| N/D                                           |
| **Pontos de Extensão**| N/D                                           |

#### Fluxo Principal
|    |                                                 |
|-----------------------|-------------------------------------------------|
| **Ações do Ator**     | **Ações do Sistema**                            |
| 1. O Cliente insere uma nota de papel-moeda. | 1. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes. |
|                       | 2. O Sistema valida a nota de papel-moeda inserida. |
|                       | 3. O Sistema adiciona o valor ao saldo disponível. |
|                       | 4. O Sistema informa que a nota de papel-moeda foi aceita. |
|                       | 5. O Sistema informa o saldo atual. Caso de Uso é encerrado. |

#### Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.
|                         |                                                    |
|-------------------------|----------------------------------------------------|
| **Ações do Ator**       | **Ações do Sistema**                               |
|  | 1. O Sistema devolve a nota de papel-moeda. |
|  | 2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema continua informando. |
| 3. O Cliente retira a nota de papel-moeda. |  |
|  | 4. Volta ao passo 6 do Fluxo Principal. |

### 1.3.2 CSU02 – Solicitar bilhete

|                        |                                                |
|------------------------|------------------------------------------------|
| **Identificador**      | CSU02                                          |
| **Nome**               | Solicitar bilhete                             |
| **Atores**             | Cliente                                       |
| **Sumário**            | Um único bilhete de transporte é impresso.   |
| **Complexidade**       | Fácil                                         |
| **Regras de Negócio**  | N/D                                          |
| **Pré-condições**      | N/D                                          |
| **Pós-condição**       | Um bilhete é impresso e seu valor é debitado do saldo disponível. |
| **Pontos de Inclusão** | N/D                                          |
| **Pontos de Extensão** | N/D                                          |

| **Fluxo Principal**    |                                                 |
|------------------------|-------------------------------------------------|
| **Ações do Ator**      | **Ações do Sistema**                           |
| 1. O Cliente solicita devolução do saldo restante como troco. | 1. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda. |
|   | 2. O Sistema zera o valor do saldo.           |
|                        | 3. O Sistema informa o saldo atual. Caso de Uso é encerrado. |

# 2 Projeto Orientado a Objetos

## 2.1 Diagrama de Classes Principal

![Diagrama de Classe Principal](https://github.com/PedroHBLB/Ticket-Machine/blob/main/img/Diagrama%20de%20Classes%20Principal.png)

## 2.2 Diagrama de Classes de interação

![Diagrama de Classes de Interação](https://github.com/PedroHBLB/Ticket-Machine/blob/main/img/Diagrama%20de%20Classes%20de%20intera%C3%A7%C3%A3o.png)

## 2.3 Diagrama de Sequência – Inserir dinheiro

![Diagrama de Sequência - Inserir dinheiro](https://github.com/PedroHBLB/Ticket-Machine/blob/main/img/Diagrama%20de%20Sequ%C3%AAncia%20%E2%80%93%20Inserir%20dinheiro.png)

## 2.4 Diagrama de Sequência – Solicitar bilhete

![Diagrama de Sequência - Solicitar bilhete](https://github.com/PedroHBLB/Ticket-Machine/blob/main/img/Diagrama%20de%20Sequ%C3%AAncia%20%E2%80%93%20Solicitar%20bilhete.png)

## 2.5 Diagrama de Sequência – Solicitar troco

![Diagrama de Sequência - Solicitar troco](https://github.com/PedroHBLB/Ticket-Machine/blob/main/img/Diagrama%20de%20Sequ%C3%AAncia%20%E2%80%93%20Solicitar%20troco.png)
