# Tabela Verdade
Exercícios lógico para praticar

1 - Eu estudei para a prova e fiz todos os exercícios.

P: Eu estudei para a prova.

^: E

Q: Fiz todos os exercícios.

| P | Q | P ^ Q |
| --- | --- |   ---   |
| V | V |   V   |
| F | V |   F   |
| V | F |   F   |
| F | F |   F   |

2 - Eu vou ao cinema ou fico em casa asssistindo séries.

P: Eu vou ao cinema.

v: OU

Q: Fico em casa asssistindo séries.

| P | Q | P v Q |
| --- | --- |   ---   |
| V | V |   V   |
| F | V |   V   |
| V | F |   V   |
| F | F |   F   |

3 - Se eu acordar cedo, então conseguirei pegar o ônibus.

P: Eu acordar cedo.

->: SE ENTÃO

Q: conseguirei pegar o ônibus.

| P | Q | P -> Q |
| --- | --- |   ---   |
| V | V |   V   |
| F | V |   V   |
| V | F |   F   |
| F | F |   V   |

4 - Se eu estudar muito, então passarei na prova e ganharei um presente.

P: Eu estudar muito.

->: SE ENTÃO

Q: Passarei na prova.

^: E

R: Ganharei um presente

| P | Q | R | Q ^ R | P -> (Q ^ R) |
| --- | --- | --- |   ---   | ---   |
| V | V | V |   V   |   V   |
| V | V | F |   F   |   F   |
| V | F | V |   F   |   F   |
| V | F | F |   F   |   F   |
| F | V | V |   V   |   V   |
| F | F | V |   F   |   V   |
| F | V | F |   F   |   V   |
| F | F | F |   F   |   V   |

5 - Eu vou jogar videogame ou estudar lógica de programação.

P: Eu vou jogar videogame.

v: OU

Q: Estudar lógica de programação.

| P | Q | P v Q |
| --- | --- |   ---   |
| V | V |   V   |
| F | V |   V   |
| V | F |   V   |
| F | F |   F   |

6 - Eu comi pizza e tomei refrigerante.

P: Eu comi pizza.

^: E

Q: Tomei refrigerante.

| P | Q | P ^ Q |
| --- | --- |   ---   |
| V | V |   V   |
| F | V |   F   |
| V | F |   F   |
| F | F |   F   |

7 - Se eu tiver dinheiro, então viajarei nas férias.

P: Eu tiver dinheiro.

->: SE ENTÃO

Q: Viajarei nas férias.

| P | Q | P -> Q |
| --- | --- |   ---   |
| V | V |   V   |
| F | V |   V   |
| V | F |   F   |
| F | F |   V   |

8 - Eu lerei um livro se e somente se terminar meu trabalho.

P: Eu lerei um livro.

<->: SE E SOMENTE SE

Q: Terminar meu trabalho.

| P | Q | P <-> Q |
| --- | --- |   ---   |
| V | V |   V   |
| F | V |   F   |
| V | F |   F   |
| F | F |   V   |

9 - Se tiver sol, então irei à praia ou ao parque.

P: Tiver sol.

->: SE ENTÃO

Q: Irei à praia.

v: OU

R: Ao parque

| P | Q | R | Q v R | P -> (Q v R) |
| --- | --- | --- |   ---   | ---   |
| V | V | V |   V   |   V   |
| V | V | F |   V   |   V   |
| V | F | V |   V   |   V   |
| V | F | F |   F   |   F   |
| F | V | V |   V   |   V   |
| F | F | V |   V   |   V   |
| F | V | F |   V   |   V   |
| F | F | F |   F   |   V   |

10 - Eu farei um bolo se e somente se comprar os ingredientes.

P: Eu farei um bolo.

<->: SE E SOMENTE SE

Q: Comprar os ingredientes.

| P | Q | P <-> Q |
| --- | --- |   ---   |
| V | V |   V   |
| F | V |   F   |
| V | F |   F   |
| F | F |   V   |
