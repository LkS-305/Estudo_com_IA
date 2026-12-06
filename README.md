# Estudo_com_IA

Notebooks de estudo que uso para me preparar para as provas da faculdade. Cada notebook é um único
arquivo HTML, interativo e offline, gerado com IA a partir do material da disciplina (slides, listas,
provas antigas): traz resumos dos capítulos, exercícios e provas resolvidas, simuladores e widgets
interativos, busca e acompanhamento de progresso. Para usar, basta baixar o `.html` e abrir no navegador.

> O material original de cada matéria (pasta `Conteudo/`) e os arquivos de build não são versionados —
> o repositório guarda apenas os notebooks finais.

## Matérias e provas

```
Estudo_com_IA/
├── Arquitetura_de_Sistemas/
│   ├── P1/
│   │   └── arquitetura_notebook.html
│   ├── P2/
│   │   └── arquitetura_notebook_p2.html
│   ├── P3/
│   │   ├── arquitetura_notebook_p3.html
│   │   ├── arquitetura_notebook_p3_exercicios.html
│   │   ├── divisao_de_bits.html
│   │   └── entrada_saida_visual.html
│   └── Tarefa_Paralelismo/
│       └── paralelismo_estudo_dirigido.html
├── Automatos/
│   ├── P1/
│   │   └── automatos_notebook.html
│   └── P2/
│       ├── automatos_p2_notebook.html
│       └── automatos_p2_listas.html
└── Redes_de_Computadores/
    ├── P1/
    │   ├── notebook-redes-p1.html
    │   └── Redes P1 · Glossário, conexão e roteamento.html
    ├── P1_pratica/
    │   ├── guia_p1_pratica_redes.html
    │   ├── lab06_ospf.html
    │   └── lab07_guia.html
    ├── P2/
    │   ├── notebook-redes-p2.html
    │   └── notebook-redes-p2-exercicios.html
    └── P2_pratica/
        └── guia_p2_pratica_redes.html
```

A P3 de Arquitetura cobre os caps. 5 e 6 dos slides (hierarquia de memória e E/S) e é guiada pelos exemplos
dos slides, já que a prova segue os slides e não o livro; o que vem só do livro fica marcado como extra.
O caderno tem uma página de referência com todas as fórmulas dos caps. 5 e 6, cada valor explicado e com o
exemplo dos slides. `divisao_de_bits.html` mostra visualmente a memória inteira cortada em blocos e palavras,
como byte, palavra e bloco (linha) se encaixam, o que é associatividade,
como o endereço se divide em tag, índice e offsets (e em VPN, PPN e offset na memória virtual), para que serve
cada campo, como a memória entrelaçada espalha o bloco por 4 bancos (com as três organizações ciclo a ciclo), e um simulador que leva cada endereço pela TLB, pela tabela de páginas e pela cache, dizendo onde dá hit ou miss e por quê e onde o acesso cai na cache, com os exemplos dos slides. `entrada_saida_visual.html` faz o mesmo
para E/S: as peças do sistema, um bloco ciclo a ciclo no barramento, síncrono × assíncrono e o handshake sinal
por sinal, arbitração, o tempo da CPU em polling, interrupção e DMA, e o controlador DMA passo a passo.
`arquitetura_notebook_p3_exercicios.html` traz as listas dos caps. 5 e 6 resolvidas passo a passo (enunciado,
o que a questão testa, cada conta explicada, erros comuns e o simulador com os números da questão), mais os
exemplos dos slides que as listas não repetem. Os quatro arquivos da P3 se ligam por caminhos relativos:
mantenha-os juntos na pasta `P3/`.
O paralelismo (cap. 7) não cai na P3: virou uma tarefa à parte, em `Tarefa_Paralelismo/`. Mantenha `P3/` e
`Tarefa_Paralelismo/` lado a lado para o link entre os dois cadernos funcionar.

A P2 de Redes tem dois arquivos: `notebook-redes-p2.html` traz a teoria e a prova antiga resolvida, e
`notebook-redes-p2-exercicios.html` traz as listas resolvidas e o treino de sequenciamento TCP. Os dois
precisam ficar na mesma pasta, porque um aponta para o outro.

O guia da P2 prática de Redes (`guia_p2_pratica_redes.html`) cobre o HSRP (gabarito da aula e os 5 cenários
resolvidos, com laboratório de failover e corretor de comandos) e resume a P1 prática com links para
`P1_pratica/`. Mantenha as duas pastas lado a lado para os links funcionarem.
