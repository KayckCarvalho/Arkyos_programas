# Arkyos RPG

Calculadora em Python para montar uma ficha de personagem no terminal. O jogador informa força, destreza, agilidade, constituição e inteligência. O programa aplica as regras do RPG e apresenta um resumo dos atributos calculados.

## Como experimentar

Com Python 3 e Git instalados, execute

```sh
git clone https://github.com/KayckCarvalho/Arkyos_programas.git
cd Arkyos_programas
python arkyos_atributos.py
```

Se o comando do seu sistema for `python3`, use-o no lugar de `python`.

Para comparar duas fichas, anote os valores da primeira, escolha a opção 1 para reiniciar e altere apenas a força. Compare a capacidade de carga nos dois resumos. A opção 2 encerra a sessão.

## Organização do código

Em [arkyos_atributos.py](arkyos_atributos.py), a função `perguntas()` coleta as entradas. Cinco funções aplicam as regras de cada atributo e `mostrar_atributos()` reúne os resultados. A cada rodada, o programa cria uma nova instância da classe `atributos`.
