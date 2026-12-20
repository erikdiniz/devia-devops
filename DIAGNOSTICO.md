# Diagnóstico

<!-- Preencha cada seção abaixo. Não renomeie nem remova os títulos: a correção é automática
     e procura exatamente estes títulos. Comentários como este são ignorados. -->

## Agente e modelo
<!-- Qual agente de código e qual modelo você usou. -->
Claude Code (app desktop), com o modelo Claude Opus 5.5 (`claude-opus-5-5`).

## Trecho do log entregue ao agente
<!-- Cole o trecho do log do GitHub Actions que você passou para o agente. -->
```
=========================== short test summary info ============================
FAILED tests/test_relatorio.py::test_pedido_feito_a_noite_conta_no_dia_da_loja - AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}

  Left contains 1 more item:
  {'2026-03-02': 4990}
  Right contains 1 more item:
  {'2026-03-01': 4990}

  Full diff: (-: missing in left side, +: extra in left side)
    {
  -     '2026-03-01': 4990,
  ?               ^
  +     '2026-03-02': 4990,
  ?               ^
    }
========================= 1 failed, 6 passed in 0.03s ==========================
Error: Process completed with exit code 1.
```

## Causa apontada pelo agente
<!-- Com suas palavras: qual foi a causa que o agente apontou para a falha. -->
O agente disse que o problema estava em `loja/relatorio.py`, na função `data_do_pedido`. Ela
chamava `datetime.fromtimestamp(criado_em)` sem passar fuso horário, então o timestamp era
convertido para o fuso local da máquina que roda o código. O pedido do teste foi feito às
01h30 UTC do dia 2 de março, que é 22h30 do dia 1º no horário da loja (UTC−3). Na minha
máquina, que está em −03:00, a data saía 1º de março e o teste passava. No runner do GitHub,
que usa UTC, a data saía 2 de março e o teste falhava. Ou seja, o bug era do código, que
dependia do ambiente, e não do teste nem do CI.

## A causa estava certa?
<!-- Sim ou não, e como você verificou. -->
Sim. O agente reproduziu a falha localmente rodando o `pytest` com a variável `TZ` em fusos
diferentes, sem mudar nada no código:

- `TZ=America/Sao_Paulo`: 7 passaram (igual à minha máquina)
- `TZ=UTC`: 1 falhou, exatamente o mesmo teste e a mesma diferença do log do Actions
- `TZ=Asia/Tokyo`: 3 falharam

Depois da correção, rodei de novo nos fusos `UTC`, `America/Sao_Paulo`, `Asia/Tokyo`,
`Pacific/Kiritimati` (UTC+14) e `Etc/GMT+12` (UTC−12) e os 7 testes passaram em todos. O run
seguinte na `main` ficou verde nos três jobs.

## Correção aplicada
<!-- O que foi alterado. Se o agente sugeriu alguma correção que você recusou, conte aqui. -->
Em `loja/relatorio.py`, a conversão passou a usar sempre o fuso da loja, independente da
máquina:

```python
from zoneinfo import ZoneInfo

FUSO_DA_LOJA = ZoneInfo("America/Sao_Paulo")
...
return datetime.fromtimestamp(criado_em, tz=FUSO_DA_LOJA).date().isoformat()
```

Nada em `tests/`, no `ci.yml` ou no `Dockerfile` foi alterado para corrigir a falha.

Antes de aceitar, avaliei a proposta junto com o agente:

- O próprio agente descartou definir `TZ: America/Sao_Paulo` no workflow ou `ENV TZ` no
  Dockerfile. Isso faria o teste passar no CI, mas só porque o ambiente mudou: em outra
  máquina continuaria quebrado, e o enunciado diz que isso não conta como correção.
- Ele também apresentou a alternativa de usar um offset fixo, `timezone(timedelta(hours=-3))`,
  que não depende da base de fusos do sistema. Ficamos com `ZoneInfo` porque continua certo e evita uma opção hard-coded.
