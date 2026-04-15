Módulo 2 — Circuitos Lógicos

 Objetivo

Projetar e analisar circuitos combinacionais e sequenciais, compreendendo seu funcionamento e aplicação em sistemas digitais.



 1. Lógica Combinacional

Circuitos combinacionais são aqueles em que a saída depende exclusivamente das entradas atuais.

 Comparadores

Os comparadores são utilizados para verificar a relação entre dois valores binários.

Exemplo:
Um comparador de 1 bit pode indicar:
	•	A > B
	•	A = B
	•	A < B

Aplicação: Sistemas de decisão, controle digital e processadores.

⸻

 Codificadores e Decodificadores
	•	Codificador: transforma várias entradas em uma saída binária codificada
	•	Decodificador: realiza o processo inverso

Exemplo: Decodificador 2→4
2 entradas geram 4 saídas possíveis.

Aplicação: Displays digitais, memória e sistemas embarcados.

⸻

Multiplexadores e Demultiplexadores
	•	Multiplexador (MUX): seleciona uma entre várias entradas
	•	Demultiplexador (DEMUX): direciona uma entrada para várias saídas

Exemplo: MUX 4→1

Entradas: I0, I1, I2, I3
Seleção: S0, S1
Saída: Y

Aplicação: Comunicação de dados e otimização de circuitos.



Somadores

Realizam operações aritméticas básicas.

Exemplo: Somador Completo

Entradas: A, B, Cin
Saídas: S (soma), Cout (vai-um)

Equações:
	•	S = A ⊕ B ⊕ Cin
	•	Cout = AB + Cin(A ⊕ B)

Aplicação: Processadores e calculadoras digitais.


2. Lógica Sequencial

Circuitos sequenciais dependem das entradas atuais e do estado anterior (memória).

⸻

Flip-Flops

São elementos básicos de memória digital.

Tipos estudados:
	•	SR
	•	JK
	•	D
	•	T

Exemplo: Flip-Flop D

Q(next) = D



 Registradores

Conjunto de flip-flops usados para armazenar múltiplos bits.

Aplicação: Armazenamento temporário em sistemas digitais.


Contadores

Circuitos que contam pulsos de clock.

Exemplo: Contador binário de 3 bits

000 → 001 → 010 → 011 → 100 → 101 → 110 → 111



Máquinas de Estado

Modelam sistemas com comportamento baseado em estados.

Tipos:
	•	Moore
	•	Mealy

Exemplo simples:

Estado A → Estado B → Estado C → Estado A



Temporizadores

Responsáveis por gerar atrasos e controlar intervalos de tempo em circuitos digitais.



3. Atividades Práticas

Projeto de Circuito Combinacional

Foi desenvolvido um circuito de votação simples com 3 entradas (A, B, C), onde a saída é 1 quando há maioria de sinais ativos.

Y = AB + AC + BC



Simulação de Flip-Flops

Os flip-flops foram simulados para observar:
	•	Comportamento das entradas
	•	Mudança de estado com o clock


Construção de Contador

Foi implementado um contador binário, permitindo visualizar a contagem a cada pulso de clock.


Análise de Máquina de Estados

Etapas realizadas:
	1.	Definição dos estados
	2.	Tabela de transição
	3.	Diagrama de estados

As simulações foram realizadas utilizando o Logisim, permitindo validar o funcionamento dos circuitos desenvolvidos.

Ferramentas Utilizadas
	•	Logisim
	•	Proteus


Conclusão

Neste módulo, foi possível compreender o funcionamento dos circuitos combinacionais e sequenciais, além de aplicar esses conceitos na prática.

👨‍💻 Autor

Vinicius Rogerio Andrade de Abreu
