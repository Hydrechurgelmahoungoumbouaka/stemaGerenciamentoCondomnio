# 🏢 Gerenciamento de Agenda de Condomínio — EA1

![C](https://shields.io)
![UFES](https://shields.io)

Este repositório contém a resolução do **1º Exercício Avaliativo (EA1)** da disciplina de **Programação II (INF16153)** do Departamento de Informática da **Universidade Federal do Espírito Santo (UFES)**, realizado em dezembro de 2024.

O objetivo do projeto é implementar um sistema em **Linguagem C** que gerencie de forma automatizada a agenda de reservas das áreas comuns de um condomínio (como salões de festa, churrasqueiras e piscinas), simulando o conceito de **Tipos Abstratos de Dados (TADs)** e encapsulamento.

---

## 🧬 Regras de Negócio e Requisitos

O sistema valida estritamente as seguintes regras de negócio impostas pelo cliente antes de confirmar qualquer reserva:

* **Cadastro Prévio:** Apenas moradores previamente cadastrados podem realizar reservas.
* **Ordem de Chegada:** As solicitações são processadas de forma sequencial (fila de prioridade por ordem de leitura).
* **Maioridade:** Uma área comum só pode ser reservada por moradores maiores de idade (≥ 18 anos) considerando a data da reserva como referência.
* **Capacidade Máxima:** A reserva é negada se a quantidade de convidados ultrapassar a capacidade máxima da área solicitada.
* **Limite do Morador:** Um morador só pode ter **uma única reserva por dia** em todo o condomínio.
* **Limite da Área:** Cada área comum só pode ter **uma única reserva por dia**.
* **Limites do Sistema:** O condomínio suporta no máximo 100 moradores, 10 áreas comuns e 100 reservas.

---

## 🏗️ Estrutura e Abstração do Código (TADs)

Para garantir as boas práticas de modularização solicitadas na disciplina, o projeto foi dividido em estruturas bem definidas e isoladas (simulação de encapsulamento através de arquivos `.h` e `.c`):

* `Morador`: Controla os dados cadastrais (Nome, CPF, Data de Nascimento e Residência).
* `AreaComum`: Gerencia o identificador, nome e capacidade do espaço do condomínio.
* `Reserva`: Responsável por associar um morador a uma área em uma data específica, validando o número de convidados e calculando a taxa de ocupação.
* `Condominio`: Estrutura centralizada que armazena os arrays estáticos de controle e executa os loops de processamento das regras.

---

## 📥 Padrão de Entrada e Saída

O programa faz a leitura dos dados via entrada padrão (`stdin`) e exibe apenas as reservas homologadas com sucesso na saída padrão (`stdout`), calculando inclusive a parte inteira da **Taxa de Ocupação** do local.

### Exemplo de Saída Homologada
```text
--------- RESERVA -----------
Morador:
Nome: Renata Glasc
CPF: 126.458.235-32
Data de Nascimento: 15/11/1992
Residência: 302-B
Area reservada:
Nome: Churrasqueira
Id: A1
Capacidade: 30 convidado(s)
Data da reserva: 4/10/2024
Quantidade de convidados: 20
Taxa de ocupação: 66%
------------------------------
```

---

## 🛠️ Como Compilar e Testar

O projeto foi desenvolvido para ser corrigido de forma automatizada pelo script de testes da disciplina através de um `Makefile`.

### 1. Compilar o Projeto
Para gerar o executável binário utilizando o `gcc` (padrão C99 com flags `-Wall -Wextra` ativas):
```bash
make
```

### 2. Executar Manualmente (Com Entrada de Dados)
```bash
./programa
```

### 3. Rodar os Casos de Teste Automatizados
Utilize o script de correção disponibilizado pelo template da UFES para validar a integridade dos TADs e saídas:
```bash
./correcao.sh
```

### 4. Limpar Binários
Antes de realizar commits ou submeter na plataforma de correção, limpe os arquivos objetos temporários:
```bash
make clean
```
