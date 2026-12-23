# Banco IFMG: Banco Imobiliário em Java

Versão de terminal do jogo Banco Imobiliário, chamada "Banco IFMG". É o Trabalho Prático 2 da disciplina de Programação Orientada a Objetos I, do Bacharelado em Sistemas de Informação do IFMG - Campus Ouro Branco. O objetivo foi praticar encapsulamento, herança, classes abstratas e polimorfismo.

## O que foi implementado

- Partida para 2 a 6 jogadores. O programa valida a quantidade e pede o nome de cada jogador.
- Cada jogador começa com R$ 1.500. A cada turno, o jogo lança dois dados e soma os valores.
- Tabuleiro com 40 casas: 22 lotes, 6 companhias, casas de Sorte/Revés, Imposto de Renda, Lucros ou Dividendos, Parada Livre, Cadeia e "Vá para a prisão".
- Bônus de R$ 200 ao passar pelo Início.
- Compra de lotes e companhias e pagamento de aluguel ao proprietário. O aluguel de uma companhia é a taxa da companhia multiplicada pela soma dos dados.
- Melhorias em lotes (pousada e depois hotel), que multiplicam o aluguel.
- Sorte/Revés com valor aleatório: ganho de até R$ 150 ou perda de até R$ 80.
- Cadeia: o jogador perde a rodada seguinte.
- Jogador sem saldo para pagar é eliminado e suas propriedades voltam a ficar disponíveis. A partida termina quando resta só um jogador.

## Modelagem orientada a objetos

```
Posicao (abstrata)
├── Fixo          # Início, Lucros ou Dividendos, Imposto de Renda, Parada Livre
├── Cadeia        # Cadeia e "Vá para a prisão"
├── Sortereves    # Sorte ou Revés
└── Propriedade (abstrata)
    ├── Lote       # aluguel fixo + melhorias
    └── Companhia  # aluguel = taxa x dados
```

Cada casa implementa o método polimórfico `acao(Jogador, int dado)`, chamado quando um jogador cai nela.

## Tecnologias

- Java (configurado para Java 22 no NetBeans e no IntelliJ)
- NetBeans / Ant (`build.xml`, `nbproject/`) e IntelliJ IDEA (`.idea/`)

## Estrutura

```
src/bancoimobiliario/
├── BancoImobiliario.java   # classe principal (main)
├── Jogo.java               # laço de rodadas, dados e eliminação
├── Tabuleiro.java          # 40 casas e cadastro/remoção de jogadores
├── Jogador.java            # saldo, posição, propriedades e estado de prisão
├── Posicao.java, Propriedade.java, Lote.java, Companhia.java,
└── Fixo.java, Cadeia.java, Sortereves.java
TP2 (1).pdf                 # enunciado do trabalho
```

## Como executar

Pelo NetBeans ou pelo IntelliJ: abra a pasta do projeto e execute `bancoimobiliario.BancoImobiliario`.

Pelo terminal, na raiz do repositório:

```sh
javac -d out src/bancoimobiliario/*.java
java -cp out bancoimobiliario.BancoImobiliario
```

## Autores

- Aquiles Ascar ([@aquilesascar](https://github.com/aquilesascar))
- Estella Moreira ([@Estella008](https://github.com/Estella008))
- [@arthur-20043](https://github.com/arthur-20043)
