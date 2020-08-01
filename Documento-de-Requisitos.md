# Projeto Biblioteca de Games

**Criado por Deborah Condé.**

**Documento de Requisitos               **versão. 0.5 (Outubro 2017)**

                                        **versão 1.0 (Janeiro 2019)**

                                        **versão 2.0 (Março 2020)**

Projeto Biblioteca de Games

# **1. Introdução**

## **1.1 Escopo**

Esse projeto tem como meio um trabalho pessoal referente aos diferentes tópicos do curso de ciência da computação da Universidade Federal de Juiz de Fora.
sendo estes:

Programação + Orientação a Objetos
Engenharia de Software
Banco de Dados
UI (User Interface)
IA (Machine Learning)
Crawlers (Robôs)


**1.2 Motivação**

Essa ideia surgiu a alguns anos atrás, quando comecei a colecionar jogos de videogame originais, desejava que existisse um programa que me ajudasse a manter catalogado os jogos que eu já possuía e suas versões específicas, assim como consultar uma lista de desejo quando quisesse adquirir um jogo novo. Achei uma ou outra versão do projeto online, mas nenhuma tinha todos os requisitos que eu esperava e os aplicativos off-line nem sempre funcionavam em computadores da Apple. Logo após entrar na faculdade e aprender mais programação vi que poderia fazer um aplicativo desse para uso pessoal, e quem sabe futuramente colocá-lo para venda. Finalmente coloquei a ideia em prática, começando por este documento de requisitos.

**2. Descrição Geral**

Este documento tem como objetivo especificar os requisitos necessários para a criação e execução do projeto catálogo de jogos de videogame.

**2.1 Funções do Produto**

- Cadastrar Consoles

- Cadastrar Jogos

- Cadastrar listas

- Adicionar jogo a uma lista

- Exibir listas existentes

- Pesquisar um jogo

- Transferir jogos entre listas

- Emitir número total de jogos

- Visualização pelas capas dos jogos

- Visualização pelas listas criadas

- Busca Online de informações

- Repassar jogos da lista de desejo para a lista dos Sistemas

- Sugerir Jogos para o usuário

**3. Requisitos Específicos**

**3.1 Requisitos Funcionais** 

Os requisitos funcionais são aqueles que são obrigatoriamente necessários para o funcionamento do aplicativo

**1. Requisito Funcional:** O sistema deverá permitir ao usuário incluir, alterar, excluir e consultar um sistema a sua coleção contendo: Nome do Sistema, Produtora, Geração, Data de Lançamento (dia, mês, ano), Data da Compra (dia, mês, ano), Valor da Compra, Código Serial, descrição, own(not own) e versão.

**2. Requisito Funcional:** O sistema deverá permitir ao usuário incluir, alterar, excluir e consultar um jogo a sua coleção contendo Nome do Jogo, Sistema, Gênero, subgenero, Franquia, Produtora, Diretor, Desenvolvedor, Data de Lançamento (dia, mês, ano), Data da Compra (dia, mês, ano), Valor da Compra, Nota para o jogo, Capa, ESRB, Status (Não Jogado, Jogando, Incompleto, Zerado, Completo), versão (comum, especial, digital, Expansão), Outras Plataformas, Código de Barra e Estado do jogo (completo, com caixa/sem manual, sem caixa/com manual, somente jogo) e descrição

**3. Requisito Funcional:** O sistema deverá permitir ao usuário incluir, alterar, excluir e consultar jogos em uma lista nomeada wishlist contendo nome do jogo, sistema, gênero, franquia, produtora, Data de Lançamento (dia, mês, ano), valor a gastar, ESRB, Outras Plataformas, e Descrição

**4. Requisito Funcional**: O sistema deverá permitir ao usuário incluir, alterar, excluir e consultar Listas, contendo nome da lista

**5. Requisito Funcional**: O sistema deverá permitir ao usuário adicionar um jogo a uma lista pré-existente exceto a lista de desejos que deverá ser utilizada como outro tipo de lista.

**6. Requisito Funcional**: O sistema deverá permitir ao usuário pesquisar pelos itens cadastrados no sistema

**7. Requisito Funcional:** O sistema deverá emitir relatórios dos totais dos itens cadastrados, como total de sistemas, total de jogos por sistema, total de jogos geral, total de jogos desejados.

**8. Requisito Funcional:** O sistema deverá emitir relatórios monetários dos itens cadastrados como, valor total dos sistemas, valor total dos jogos por sistema, valor total dos jogos totais, valor dos jogos desejados

**3.2 Requisitos não funcionais**

Requisitos não funcionais são aqueles que fazem parte do funcionamento do aplicativo em meios técnicos

**1. Requisito Não Funcional:** O programa será desenvolvido em .Net C#.

**2. Requisito Não Funcional:** O programa utilizará banco de dados SQL para armazenamento das informações.

**3**. **Requisito Não Funcional**: O programa deverá buscar informações via internet baseado no nome do jogo e auto preencher as informações, sendo possível que o usuário as mude se julgar necessário.

4. **Requisito Não Funcional:** As fotos dos jogos deverão ser adicionadas automaticamente via internet quando o usuário adicionar um jogo a sua coleção para que não haja necessidade do próprio usuário dar upload em cada uma das capas dos jogos que adicionar.

5. **Requisito Não Funcional:** O programa deverá funcionar OFFLINE, o acesso à internet deve ser limitado para as buscas.

**6. Requisito Não Funcional:** O sistema deverá exibir os sistemas pré cadastrados, as listas pré criadas e a lista de desejo por meio de listas selecionáveis do lado esquerdo do programa.

**7. Requisito Não Funcional:** O sistema deverá permitir ao usuário dois modos de visualização da sua coleção: Um por meio de uma listagem – visão geral, outro por meio das capas do jogo.

[https://lh4.googleusercontent.com/4_5P8tRBUhhx6TkA_hjh6QPGMF0M9x5XTT2kshnC3OeAKLnz4l-HVUb9AdwwG3zO7Syw-tO1r1GviW6yHnNDsu_naxMptTj0H3vqWo86OjMhjEGB5Aigr1vpd72FYBZZVhiIE34j](https://lh4.googleusercontent.com/4_5P8tRBUhhx6TkA_hjh6QPGMF0M9x5XTT2kshnC3OeAKLnz4l-HVUb9AdwwG3zO7Syw-tO1r1GviW6yHnNDsu_naxMptTj0H3vqWo86OjMhjEGB5Aigr1vpd72FYBZZVhiIE34j)

[https://lh4.googleusercontent.com/GPnVhFMKeu2pEEa-DvmVLN7XRPmmJRVZC7nffrf3gd4qee-tJzoQ9Z9P4TzXIbwtI-g55KRRs55j25VEkAVSqmC1EUyfDygXfaMVNZcuJD-H-wLvHmTm3y1E3C9QXbNYD24HCW5d](https://lh4.googleusercontent.com/GPnVhFMKeu2pEEa-DvmVLN7XRPmmJRVZC7nffrf3gd4qee-tJzoQ9Z9P4TzXIbwtI-g55KRRs55j25VEkAVSqmC1EUyfDygXfaMVNZcuJD-H-wLvHmTm3y1E3C9QXbNYD24HCW5d)

**4. Caso de Uso**

**4.1 Especificação de Caso de Uso**

**Caso de uso 01: Cadastrar Sistema**

**Ator Principal:** Usuário

**Sumário:** Este caso de uso é iniciado pelo usuário quando ele requisita ao sistema um cadastro de sistema de jogos, selecionado a partir de uma interface de cadastro. O objetivo deste caso de uso é possibilitar que ocorra o cadastro de sistemas de jogos, a consulta, a alteração ou a exclusão daqueles já existentes.

**Pré-Condições:**

Não aplicável.

**Fluxo Principal:**

1. O usuário acessa o sistema;
2. O usuário solicita um novo cadastro selecionando o botão novo sistema na interface;
3. O usuário preenche as informações obrigatórias: Nome do Sistema, Produtora e Geração;
4. O usuário clica em criar;
5. O sistema fecha a interface;

**Fluxo Alternativo:**

1. O usuário seleciona o botão pesquisar ao invés de digitar as informações;
2. O sistema exibe a interface de pesquisa;
3. O usuário digita o nome do sistema que deseja pesquisar;
4. O sistema auto-completa as informações baseadas na pesquisa;
5. O usuário clica em criar;
6. O sistema fecha a interface;

**Subfluxo: Operação Alterar:**

1. O usuário dá um clique duplo no sistema previamente criado
2. O sistema reabre a interface de novo cadastro mas com as informações já completas
3. O usuário altera as informações que julgar necessário
4. O usuário clica em criar;
5. O sistema fecha a interface

**Subfluxo: Operação Excluir:**

1. O usuário clica com o botão direito no sistema previamente cadastrado pela lista de sistemas a esquerda do programa;
2. O sistema exibe uma pequena interface de menu;
3. O usuário seleciona a opção excluir;
4. o sistema fecha a interface de menu e exclui o sistema (e todos os jogos associados a ele são realocados para a lista chamada loose);

**Subfluxo: Operação Consultar:**

1. O usuário seleciona o sistema pré cadastrado pela listas de sistemas a esquerdo do programa
2. a interface do lado direito exibe as informações previamente cadastradas

**Fluxos de Exceção:**

1. O campo nome do sistema não foi preenchido. Sistema exibe uma mensagem e retorna a entrada ao nome do sistema;
2. O campo produtora não foi completamente preenchido. Sistema exibe uma mensagem e retorna a entrada ao campo produtora;
3. O campo Geração não foi preenchido. Sistema exibe uma mensagem e retorna a entrada ao campo geração;

Requisito de Interface

[https://lh5.googleusercontent.com/-1ZLzqiMLfnZ9sEWLyKvDSIMeRKUnJJ5C5dHQKe4ANXZoTQcCRmb7d9qbFZ_hk7Uq8zBUD7-_02vgeDWfJvfqxS79XG7vLLioFQK-03qr3sdiblsE3cBpbDadP8C8PAQx5YNPoSj](https://lh5.googleusercontent.com/-1ZLzqiMLfnZ9sEWLyKvDSIMeRKUnJJ5C5dHQKe4ANXZoTQcCRmb7d9qbFZ_hk7Uq8zBUD7-_02vgeDWfJvfqxS79XG7vLLioFQK-03qr3sdiblsE3cBpbDadP8C8PAQx5YNPoSj)

**Pós-condições:**

**Requisitos não funcionais:**

Não aplicável.

**Regras de Negócio:**

RN1: Os campos obrigatórios para criação são Título, Produtora e Geração

**Caso de uso 02: Cadastrar Jogo**

**Ator Principal:** Usuário

**Sumário:** Este caso de uso é iniciado pelo usuário quando ele requisita ao sistema um cadastro de um jogo, selecionado a partir de uma interface de cadastro. O objetivo deste caso de uso é possibilitar que ocorra o cadastro de de jogos, a consulta, a alteração ou a exclusão daqueles já existentes.

**Pré-Condições:**

Não aplicável.

**Fluxo Principal:**

1. O usuário acessa o sistema;
2. O usuário solicita um novo cadastro selecionando o botão novo jogo na interface;
3. O usuário preenche as informações obrigatórias: Nome do Jogo, Sistema, Produtora, ;
4. O usuário clica em criar;
5. O sistema fecha a interface;

**Fluxo Alternativo :**

1. O usuário seleciona o botão pesquisar ao invés de digitar as informações;
2. O sistema exibe a interface de pesquisa;
3. O usuário digita o nome do sistema que deseja pesquisar;
4. O sistema auto-completa as informações baseadas na pesquisa;
5. O usuário clica em criar;
6. O sistema fecha a interface;

**Fluxo Alternativo 2:**

1. O usuário adiciona um jogo no qual não tem o sistema
2. O sistema adiciona o jogo a uma lista alternativa chamada "sem sistema"

**Subfluxo: Operação Alterar:**

1. O usuário dá um clique duplo no jogo previamente criado
2. O sistema reabre a interface de novo cadastro mas com as informações já completas
3. O usuário altera as informações que julgar necessário
4. O usuário clica em criar;
5. O sistema fecha a interface

**Subfluxo: Operação Excluir:**

1. O usuário clica com o botão direito no jogo previamente cadastrado pela lista de sistemas a esquerda do programa;
2. O sistema exibe uma pequena interface de menu;
3. O usuário seleciona a opção excluir;
4. o sistema fecha a interface de menu e exclui o sistema (e todos os jogos associados a ele são realocados para a lista chamada loose);

**Subfluxo: Operação Consultar:**

1. O usuário seleciona o jogo pré cadastrado pela listas de sistemas a esquerdo do programa
2. a interface do lado direito exibe as informações previamente cadastradas

**Fluxos de Exceção:**

1. O campo nome do jogo não foi preenchido. Sistema exibe uma mensagem e retorna a entrada ao nome do jogo;
2. O campo produtora não foi completamente preenchido. Sistema exibe uma mensagem e retorna a entrada ao campo produtora;
3. O campo sistema não foi preenchido. Sistema exibe uma mensagem e retorna a entrada ao campo geração;

**Requisito de Interface**

[https://lh6.googleusercontent.com/7ski1DK2gFeFcaw6nfr1lTtuPhrpnTZ5oX3p7fb7zliw7P8jOoYCAlnFxluu3VioKjZ6GJOVkrUy-jZYMxOZNQehKAxoXCnOJvA2hUqGR8bum8qi_p3Q-n44to_qSGLAcSGiAIlk](https://lh6.googleusercontent.com/7ski1DK2gFeFcaw6nfr1lTtuPhrpnTZ5oX3p7fb7zliw7P8jOoYCAlnFxluu3VioKjZ6GJOVkrUy-jZYMxOZNQehKAxoXCnOJvA2hUqGR8bum8qi_p3Q-n44to_qSGLAcSGiAIlk)

[https://lh3.googleusercontent.com/pvqetRJ2kbiBxHTjfQabDGTMnMefIeZz9g2ysM9UvCZ_RgzxxH0kfNT9hso6tPCdICY1tBrNlcgRC0_TO3J13cHDQWMITDeIYkGvQCUXJmXEMp0mMW7GoCPsqXcH6Bzp__1mNCTg](https://lh3.googleusercontent.com/pvqetRJ2kbiBxHTjfQabDGTMnMefIeZz9g2ysM9UvCZ_RgzxxH0kfNT9hso6tPCdICY1tBrNlcgRC0_TO3J13cHDQWMITDeIYkGvQCUXJmXEMp0mMW7GoCPsqXcH6Bzp__1mNCTg)

[https://lh3.googleusercontent.com/RfacXN-Jo57QWVJJYwCNuZ6wKlB5EP41Ctwlm-7uvXeTjeFT9RRk_LnXnLFytzB9EhQ-894a6epkMruq-bmX7FtnMKrMRTDD3CkvBecI7NV1sDT66gvuG1-1H1WR9hyNEW1eeXkP](https://lh3.googleusercontent.com/RfacXN-Jo57QWVJJYwCNuZ6wKlB5EP41Ctwlm-7uvXeTjeFT9RRk_LnXnLFytzB9EhQ-894a6epkMruq-bmX7FtnMKrMRTDD3CkvBecI7NV1sDT66gvuG1-1H1WR9hyNEW1eeXkP)

**Pós-condições:**

**Requisitos não funcionais:**

Não aplicável.

**Regras de Negócio:**

RN1: Os campos obrigatórios para criação são Nome do Jogo e Produtora

**Caso de Uso 03: Criar Lista**

**Ator Principal:** Usuário

**Sumário:** Este caso de uso é iniciado pelo usuário quando ele requisita ao sistema uma nova lista, selecionado a partir do menu a esquerda pelo botão +. O objetivo deste caso de uso é possibilitar a criação de uma nova lista para o usuário adicionar os itens que desejar.

**Pré-Condições:**

Não aplicável.

**Fluxo Principal:**

1. O usuário acessa o sistema;
2. O usuário solicita um novo cadastro selecionando o botão + nova lista na interface;
3. O usuário preenche a única informação necessária: Nome da lista;
4. O usuário clica enter;
5. O sistema cria a lista no menu a esquerda;

**Subfluxo: Operação excluir:**

1. O usuário seleciona a lista pré cadastrada no menu à esquerda com o botão direito
2. o usuário seleciona a opção excluir
3. o sistema exibirá uma mensagem de aviso confirmando a exclusão

**Fluxos de Exceção:**

1. O campo nome da lista não foi preenchido. Sistema cria uma lista com nome "nova lista"

**Pós-condições:**

**Requisitos não funcionais:**

Não aplicável.

**Regras de Negócio:**

****não há.

**Requisito de Interface**

[https://lh3.googleusercontent.com/_3AKfZ9GpVNObW-Qx_4q6jWjLDGyeDlzSKQwWbqplNSCD-cBRGKiIBrpON-fkoHIjTFEAk8BvxPMTMH1K_OPBbOFB9uwwMwkYqwS3vWyVddIAJQ6ljvXc2z46mRQhUpk5C05pgwy](https://lh3.googleusercontent.com/_3AKfZ9GpVNObW-Qx_4q6jWjLDGyeDlzSKQwWbqplNSCD-cBRGKiIBrpON-fkoHIjTFEAk8BvxPMTMH1K_OPBbOFB9uwwMwkYqwS3vWyVddIAJQ6ljvXc2z46mRQhUpk5C05pgwy)

**Caso de uso 04: Adicionar Jogo a uma Lista**

**Ator Principal:** Usuário

**Sumário:** Este caso de uso é iniciado pelo usuário para adicionar um jogo a uma lista

**Pré-Condições:**

Não aplicável.

**Fluxo Principal:**

1. O usuário acessa o sistema;
2. O usuário seleciona um (ou vários) jogos na interface a direita (pelas capas dos jogos, ou a lista com todos);
3. O usuário arrasta o(s) jogo(s) para a lista desejada
4. O sistema adiciona os jogos a lista desejada sem deletar o jogo da lista anterior;

**Pós-condições:**

Os jogos continuaram na lista dos seus respectivos sistemas e continuaram contando 1 para o valor total, não duplicando o número de jogos

**Requisitos não funcionais:**

**Regras de Negócio:**

****não há.

**Caso de Uso 05: Adicionar jogo Lista de Desejo**

**Ator Principal:** Usuário

**Sumário:** Este caso de uso é iniciado pelo usuário quando ele requisita ao sistema um jogo para sua lista de desejo, selecionado a partir do menu a esquerda pelo item wishlist. O objetivo deste caso de uso é possibilitar a criação de uma lista de desejos que seja separada da contagem total de jogo

**Pré-Condições:**

Lista de Desejo deve estar disponível desde o primeiro momento do sistema, pré programada.

**Fluxo Principal:**

1. O usuário acessa o sistema;
2. O usuário seleciona a lista de desejos
3. O sistema exibe a lista de desejos
4. O usuário clica no botão + para adicionar um jogo;
5. O sistema exibe uma interface de cadastro de jogo desejado
6. o usuário preenche o cadastro
7. o sistema adiciona o jogo a lista de desejo

**Subfluxo: Operação :**

1. O usuário seleciona a lista de desejo no menu à esquerda
2. O usuário seleciona o jogo da lista que deseja excluir da lista de desejo e passar para a lista do sistema correto
3. O usuário clica no botão "comprei!"
4. o sistema automaticamente adiciona o jogo selecionado para seu devido sistema

**Pós-condições:**

O jogo selecionado é excluído da lista de desejo e adicionado na lista do sistema para o qual foi cadastrado

**Requisitos não funcionais:**

Não aplicável.

**Regras de Negócio:**

****não há.

[https://lh5.googleusercontent.com/WQq98frL73K29Wz7tRnqSu_-WdMYGQhAt0ZHQJZk6jOk7i5CcyRof4c-8T2FN12iOLfuVZ13znMOvDBu8TTcVDGRcDlGrjtjlibM7W4KkWRZyx3Lc2RfzrksBsPkxvVBEhCKV1df](https://lh5.googleusercontent.com/WQq98frL73K29Wz7tRnqSu_-WdMYGQhAt0ZHQJZk6jOk7i5CcyRof4c-8T2FN12iOLfuVZ13znMOvDBu8TTcVDGRcDlGrjtjlibM7W4KkWRZyx3Lc2RfzrksBsPkxvVBEhCKV1df)

**Caso de uso 06: Pesquisar Jogo**

**Ator Principal:** Usuário

**Sumário:** Este caso de uso é iniciado pelo usuário para encontrar um jogo cadastrado no sistema

**Pré-Condições:**

Não aplicável.

**Fluxo Principal:**

1. O usuário acessa o sistema;
2. O usuário seleciona o campo lupa e digita o nome do jogo pesquisado
3. o sistema retorna os resultados da busca

**Pós-condições:**

**Requisitos não funcionais:**

**Regras de Negócio:**

**RN1:** A pesquisa deverá ser feita de modo literal, com palavras chaves, e encontrar resultados sem acento e com acento

**RN2**: A pesquisa deverá retornar todos os resultados, sejam eles nomes de jogos, listas, sistemas e atributos.

**RN3**: A pesquisa não deverá encontrar resultados em caixas-texto usadas nas descrições dos jogos e sistemas, somente em atributos

[https://lh6.googleusercontent.com/b_uL88XJDdv12EYuDPp2XS95rchUfO0aAphVesb8FCHOX-6lWvz_o-Spkb6M9p37Gr8JmOcRuuxTcct7uJwZiQMRHdX3h1EzF3G6hUS1n-JGBS-X6hAjdD4kiRAVC7j404eMXDXk](https://lh6.googleusercontent.com/b_uL88XJDdv12EYuDPp2XS95rchUfO0aAphVesb8FCHOX-6lWvz_o-Spkb6M9p37Gr8JmOcRuuxTcct7uJwZiQMRHdX3h1EzF3G6hUS1n-JGBS-X6hAjdD4kiRAVC7j404eMXDXk)

**Caso de uso 07: Relatório jogos total**

**Ator Principal:** Usuário

**Sumário:** Este caso de uso é iniciado pelo usuário para receber os totais dos jogos cadastrados no sistema

**Pré-Condições:**

Não aplicável.

**Fluxo Principal:**

1. O usuário acessa o sistema;
2. O usuário seleciona o campo gráfico
3. o usuário seleciona o tipo de relatório que quer baseado nos atributos dos objetos (jogo e sistema)
4. o sistema retorna os resultados de relatório baseado

**Pós-condições:**

**Requisitos não funcionais:**

**Regras de Negócio:**

**RN1:** o relatório deverá ser gerado a partir dos atributos discriminados na criação do jogo ou sistema, os objetos que não tiverem atributos não deverão participar da contabilização dos resultados

**Caso de uso 08: Relatório monetário total**

**Ator Principal:** Usuário

**Sumário:** Este caso de uso é iniciado pelo usuário afim de receber os totais dos gastos totais com a sua coleção

**Pré-Condições:**

Não aplicável.

**Fluxo Principal:**

1. O usuário acessa o sistema;
2. O usuário seleciona o campo gráfico
3. o usuário seleciona o tipo de relatório que quer, neste caso pelo símbolo $
4. o sistema retorna os resultados em gastos com: sistemas, jogos, jogos desejados, e total

**Pós-condições:**

**Requisitos não funcionais:**

**Regras de Negócio:**

**RN1:** O relatório deverá somar R$0,00 aos itens que não tiverem seu valor discriminado pelo usuário