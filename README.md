# Desempenho de Aeronaves — MVO

Scripts MATLAB para cálculo de parâmetros atmosféricos e de desempenho de
aeronaves, desenvolvidos para a disciplina de **Mecânica de Voo e Operações
(MVO)** do Instituto Tecnológico de Aeronáutica (ITA).

A base é uma implementação do modelo de **Atmosfera Padrão Internacional (ISA)**,
usada depois para altitude-densidade, conversão entre velocidades e estimativa de
arrasto.

## Conteúdo

```
Lista 1/
├── Q1/   Funções ISA e ISA com desvio de temperatura
├── Q2/   Altitude de pressão e correções atmosféricas
├── Q3/   Altitude de densidade, número de Mach e Reynolds
├── Q4/   Conversão entre velocidades (CAS, EAS, TAS)
└── Q5/   Arrasto (D₀ e Dᵢ) em regime subsônico e supersônico
```

`Lista 1/README.md` detalha cada questão.

## Função principal

`Q1/ISA.m` — dada uma altitude `h` em metros, retorna `[rho, T, P, a, mu]`
(densidade, temperatura, pressão, velocidade do som e viscosidade dinâmica),
cobrindo as camadas atmosféricas até 32 000 m.

`Q1/ISA_DeltaT.m` aceita um desvio `ΔT` em relação à ISA padrão.

## Executando

Requer MATLAB (ou GNU Octave). Entre na pasta da questão e execute o script:

```matlab
cd 'Lista 1/Q1'
[rho, T, P, a, mu] = ISA(11000)
```
